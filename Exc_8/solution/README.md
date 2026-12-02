# Exercise 8


## Why is a team not served in the example?

- **The example:** watermark 5 s, output mode `append`. An interval is written once, when the watermark passes its end.
- **On-call engineer: served.** The watermark is about 5 s behind the newest event time, plus the time of a micro-batch, so the alerts come a few seconds after the interval ends (p50 6.7 s, p95 18.8 s in my run).
- **Operations team: not served.** 5 % of the records are up to 30 s late. Everything that is more than about 5 s late is dropped by the watermark, so some problems are missing or have a too small count (92.6 % correct in my run, 99 % needed).
- **Why all rows of an interval come together:** in `append` mode an interval is written only when the watermark passes its end, and that happens in one micro-batch for the whole interval.

## 1. Decision

I chose **architecture B: alert early, correct later.**

- **Why not A:** the alerts arrive too late. An interval is sent only 30 s after its end, the on-call engineer needs 20 s.
- **Why not C:** more to build and maintain (a stream and a batch job), more things that can go wrong, and the alerts and the report can disagree. Both read the same records from `logs`, but the stream throws away records that arrive after the watermark, while the batch report counts every record in the lake. So a late crash can be in the report but not in the alert: the report shows a problem that was never paged, or a different count.
- **Why B:** it is simple (one stream) and there is no disagreement between alerts and report.
- **Cost:** the teams get several alerts for the same interval and user (one for every new count). The readers need to know what they want to keep: the first (pager) or the latest (operations team).

## 2. The query in Spark

```python
# architecture B: alert early, correct later
def start_query():
    records = read_stream().withWatermark("event_time", "30 seconds")
    return write_alerts(crash_report(records), mode="update")
```

Spark runs this query in rounds (micro-batches), one after the other. In each round:

1. **Read:** take the records that came into `logs` since the last round.
2. **Count:** add their crashes to a table in memory with one count per interval and user. This table is the **state**.
3. **Write:** send the rows whose count changed and is more than 2 to `crash_alerts`.
4. **Remember:** save in the **checkpoint** folder how far it read in `logs` and the table. After a restart it continues from there.


### What the watermark of 30 s means

I set the watermark to 30 s. This means:

- **Watermark:** the newest event time Spark has seen, minus 30 s. Spark updates it after every micro-batch.
- **Open:** an interval is opened for a user when the first record of that user with an event time in the interval arrives.
- **Closed:** an interval is closed when the watermark passes its end, so about 30 s after its end. Spark then deletes its state.
- **Dropped:** a record with an event time older than the watermark is dropped. Records are at most 30 s late here, so almost nothing is dropped.

Example for the interval 10:00:00-10:00:10. The event time is the send time. There is one watermark for the whole stream: the newest send time so far minus 30 s.

| Sent | Arrived | Watermark | Interval 10:00:00-10:00:10 |
|---|---|---|---|
| 10:00:01 | 10:00:01 | 09:59:31 | opened, count 1 |
| 10:00:07 | 10:00:07 | 09:59:37 | count 2 |
| 10:00:12 | 10:00:12 | 09:59:42 | belongs to the next interval, but moves the watermark |
| 10:00:25 | 10:00:25 | 09:59:55 | still open |
| 10:00:05 | 10:00:26 | 09:59:55 | late record: counted, count 3; the watermark does not move |
| 10:00:40 | 10:00:40 | 10:00:10 | the watermark reaches the end of the interval |
| 10:00:41 | 10:00:41 | 10:00:11 | closed, state deleted |
| 10:00:08 | 10:00:45 | 10:00:11 | too late: older than the watermark, dropped |

### Which method drops what

| Method | Crash on time | Crash late by up to 5 s | Crash late by 5 to 30 s | Crash late by more than 30 s |
|---|---|---|---|---|
| **Example** (watermark 5 s, `append`) | counted, alert about 7 s after the end | counted | **dropped**: wrong count or missing problem | dropped |
| **A** (watermark 30 s, `append`) | counted, but alert only about 30 s after the end | counted | counted | dropped |
| **B** (watermark 30 s, `update`) | counted, alert at the 3rd crash | counted, new version of the alert | counted, new version of the alert | dropped |
| **C** (fast stream + batch) | alert: counted; report: counted | alert: counted; report: counted | alert: **dropped**; report: counted | alert: dropped; report: counted (the lake has no watermark) |



### Evidence from the Spark UI

- **`ui-runs.png`:** the two upper rows are my query, the two lower rows the example. The two runs of my query have the **same ID** (bd9fb68e...) but a **different Run ID**. The failed run stopped at batch 20, the restarted run went on from there to batch 53. The restart reused the checkpoint: the query ID, the offsets where it stopped and the state (the open counts).

![ui-runs](ui-runs.png)

- **`ui-delay.png`:** a micro-batch takes about 1 to 2.5 s, a few take up to 10 s. The Global Watermark Gap is about 25 to 40 s, so the watermark is about 30 s behind. The alert delay is not 30 s, because `update` does not wait for the watermark: the alert goes out in the next micro-batch after the 3rd crash arrives. The slow alerts are the problems whose 3rd crash came late. In my run: p50 -0.9 s (half of the pages came before the interval was over), p95 10.6 s.

![ui-delay](ui-delay.png)

- **`ui-state.png`:** Spark keeps about 1,700 to 3,200 state rows (one count per interval and user, for about 4 open intervals). Every few batches about 550 to 750 rows are removed: one interval is closed by the watermark. Only 1 row in the whole run was dropped as too late, so almost nothing is lost.

![ui-state](ui-state.png)

- **Compared with Exercise 7:** the checkpoint behaves like **architecture A (state file)**. The output (Kafka) and the position (checkpoint) are saved in two steps. A crash between them writes the micro-batch again, so we get repeats.

## 3. The pager

- **What it ignored:** in my run 899 messages became 673 pages.
  - **Updates (134):** the same key with a new count. `update` writes a new version every time a late or new crash changes the count.
  - **Repeats (92):** the same key with the same count. The simulated crash stopped the query after writing to Kafka but before the checkpoint, so the restarted query wrote that micro-batch again.
- **Without its `if`:** the on-call engineer would get a new page for every update and every repeat, so several pages for the same problem.

## 4. Output of check_all

```
THE CHECK: 260,400 log records in 130 s, 13,019 of them late (by up to 30 s);
           your query was stopped once and restarted from its checkpoint.
THE TRUTH: 674 problems (a user with more than 2 severe crashes in one 10-second interval) in 8 intervals,
           counted over every record written, late ones included.

ON-CALL ENGINEER: a page at most 20 s after the interval ends, for 95 % of the problems
  delay of the page after the interval ends             p50 -0.9 s · p95 10.6 s       MET
    (negative: paged before the interval was over)
  problems paged                                        673 of 674 (99.9 %)
  messages in crash_alerts → pages                      899 → 673
    ignored: repeats (written again after the restart)  92
    ignored: updates (a new count, same problem)        134

OPERATIONS TEAM: a correct report, at least 99 % of the rows right, late records included
  rows correct (right problem, right count)             673 of 674 (99.9 %)           MET
    missing: a problem not in the report                1
    wrong count                                         0
    extra: in the report, but not a problem             0
    for example (interval in UTC):
      user_1423  12:35:10-12:35:20   report: none  truth: 3     1 of its crashes arrived 26 s late
  read from                                             ops_view(messages)

RESULT: on-call engineer served (p95 10.6 s, needs ≤ 20 s) · operations team served (99.9 % correct, needs ≥ 99 %)
```
