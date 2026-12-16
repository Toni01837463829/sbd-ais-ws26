# Exercise 9


## What the example does not meet

- **The example:** one table `logs` with the raw records, no index. Both panels are computed from all records at every refresh.
- **Fast: not met.** The crash report takes 2,360 ms alone, the error rate 101 ms (100 ms allowed). With 50 screens the queries piled up and the load stopped after 13 s,
 43 of 44 crash reports and 41 of 44 error rates failed or took over 5 s. Both panels share the 2 cores, so the slow crash report also slows down the error rate.
- **Scales: not met.** Both panels touch every record (about 2 million), so they get slower with every record the log grows by.

| Panel | Values scanned to find the rows | Records read | Its work is |
|---|---|---|---|
| Crash report | 2,033,295 | 6,699 | **finding**: the regex checks every `content` to find a few thousand rows |
| Error rate | 0 | 2,000,000 | **counting**: no `WHERE`, it reads every record to get 3 rows per interval |

- **Met:** fresh (p95 1.7 s), correct (100 % for both panels, late records included) and new questions (17 ms and 1,392 ms). Pinot reads the topic itself, and a late record is just one more row for the next query.

These numbers are from my first run on 03.12. The notebook shows a later run. There, fresh was not met (p95 20.5 s) and one answer time is negative, most likely because the clock of my laptop was about 20 s wrong and the clock in Docker kept jumping. In the later runs the topic had 1 partition instead of 4.


## 1. My design

The two panels have different problems. The crash report has to **find** a few rows, the error rate has to **count** all of them. So I use a different Pinot feature for each panel.

### Crash report

The crash report is computed when a screen asks for it, directly from the raw records in `logs`. Only about 17,500 of the 2.3 million records are severe crashes, and the example searches the text of every record to find them. I added a text index on `content` and an inverted index on `severity`, so Pinot can jump straight to the right rows. Counting in advance would not save much here: the severe crashes are spread over about 1,000 users, so there are almost as many groups as crashes.

### Error rate

The error rate is counted in advance, when the records arrive. An index would not help, because this panel needs every record and there is nothing to find. But the millions of records become only 3 rows per interval on the dashboard, so counting them early saves a lot of work. For this I use a second table, `logs_rollup`, which reads the same topic but stores only the counts instead of the records. A screen then only has to add up about 14,500 rows.

### Alternative I rejected

I could have used indexes for both panels. This works for the crash report, but not for the error rate: its query has no `WHERE`, so it would still read all of the about 2 million records, and only 1 million are allowed.

### What it costs

Pinot has to read the topic twice, once for each table, and it has more work for every record because it also updates the indexes. `logs` stores all raw records plus the indexes, while `logs_rollup` is very small with only about 14,500 rows. The rollup table is also less flexible: it can only answer questions about the columns it stores.

### A new panel next month

Crashes of any severity would be easy: I only remove the `severity` condition from the crash report query. No table has to change, because `logs` still has all the records and the text index. A new count over all records would be more work. For example, records per IP address would need a new rollup table, because `logs_rollup` does not store the IP address.


## 2. Inside Pinot

### How much less work my faster panel does

I looked at the crash report. In the example it touched 2,285,223 records per query, in my design only 17,559. That is about 130 times less. Almost all of the example's work was searching: it checked about 2.27 million values to find the severe crashes. With the indexes this number is 0, and Pinot only reads the rows it needs. One query alone took 64 ms instead of 3,011 ms. The screenshot is from an earlier run with fewer records, so it shows 11,596 records.

![ui-stats](ui-stats.png)

### Which operator of the plan does it

The work is saved by the two operators at the bottom of the plan. `FILTER_TEXT_INDEX` looks up the rows with the word "crash", and `FILTER_INVERTED_INDEX` looks up the rows with severity High or Critical. `FILTER_AND` keeps only the rows that are in both. After that, Pinot groups and counts only these rows.

![ui-plan](ui-plan.png)

### Where Pinot remembers how far it has read the topic

Pinot stores the Kafka offsets together with each segment. The segment in the screenshot holds the offsets from 0 to 100,000, so the next one starts at 100,000. After a restart, Pinot continues after the last sealed segment and reads the unfinished part again. 

![ui-segment](ui-segment.png)

### Late records without a watermark

Pinot does not need to decide when an interval is complete. A late record is just one more row in `logs`, or it adds 1 to the count of its old interval in `logs_rollup`. The next query includes it. In Exercise 8, Spark needed a watermark to know when it could delete the counts of an interval. The cost in Pinot is that it has to keep all the data, and that every refresh of every screen computes the panel again. Also, nobody gets an alert: someone has to look at the dashboard.


## 3. Output of check_all

```
THE CHECK: Pinot read the topic (2,324,800 records before the check) into logs, logs_rollup in 101 s;
           then 87,400 live records in 60 s, 4,435 of them late (by up to 30 s),
           while 50 screens refreshed the dashboard every 5 s (10 refreshes/s, both panels).
THE TRUTH: counted over every live record written, late ones included, in 5 complete 10-second intervals:
           104 problems (crash report) and 12 rows (error rate).

FAST: each panel answers in at most 100 ms (p95), at 10 refreshes/s
  crash report: time per answer, 50 screens refreshing      p50 30 ms · p95 61 ms             MET
    time per answer alone (one query, nothing else running) 64 ms
    answers that failed or took over 5 s                    2 of 387
  error rate: time per answer, 50 screens refreshing        p50 10 ms · p95 28 ms             MET
    time per answer alone (one query, nothing else running) 8 ms

SCALES: each panel touches at most 1,000,000 records per query (scanned to find the rows + read),
        so that it stays fast when the log grows
  crash report: records touched per query                   17,559                            MET
    values scanned to find the rows (filter)                0
    records read (the rows found)                           17,559
    values read to count them (aggregate)                   35,118
  error rate: records touched per query                     12,272                            MET
    values scanned to find the rows (filter)                0
    records read (the rows found)                           12,272
    values read to count them (aggregate)                   36,816

FRESH: a record counts on the dashboard at most 5 s after it was written (p95)
  delay until a live record counts (error rate)             p50 0.0 s · p95 0.1 s             MET

CORRECT: at least 99 % of the rows of each panel right, late records included
  crash report: rows right                                  104 of 104 (100.0 %)              MET
  error rate: rows right                                    12 of 12 (100.0 %)                MET

NEW QUESTIONS: answered from the table `logs` within 5 s, without changing any table
  what happened to one user? (their last 20 failures)       9 ms                              MET
  which IP addresses caused the most vulnerability alerts?  572 ms                            MET

COST: what the tables store
  logs: rows                                                2,412,200
  logs: size of its sealed segments                         264 MB
  logs_rollup: rows                                         14,522
  logs_rollup: size of its sealed segments                  none sealed yet

RESULT: fast · scales · fresh · correct · new questions answered
```
