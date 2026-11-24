# Exercise 7: From the log to the lake

## Why does the checker fail in the example?

The example job always calls `read_new(None)`, so every run starts at the
beginning of the topic. The second run copies all 2,000,000 records again. The
lake then has 4,000,000 rows but only 2,000,000 different records, so the
checker reports 2,000,000 duplicates.

## 1. Decision

I chose architecture B: the lake is the truth.

In A, writing the data and saving the position are two separate steps. If the
job crashes between them, the next run copies the same records again.

In C, the duplicates stay in the lake, every reader has to use the view, and
removing duplicates costs time on every query.

In B, each record is stored with its Kafka partition and offset, so the data
and the position become visible together, with one rename. They can not
disagree.

The disadvantages of B: finding the position means querying the lake, only one
job may write at a time, and the rename has to be a single step. This is the
case here, because the lake is on a local disk.

## 2. Explanation of the result

```python
# I chose Architecture B: the lake is the truth
def run_once():
    # 1. read: where the last run stopped, read from the lake itself (None if the lake is empty)
    start = lake_position()
    # 2. read what is new the records after start, up to the end of the topic now (new.end)
    new = read_new(start)
    # 3. write them as Parquet into STAGING (readers never look there)
    run = write_files(new, STAGING)
    # 4. publish: move a finished run folder from STAGING into the lake: one rename, a single step
    #    no state file needed: the lake itself remembers where we stopped
    publish(run)
```

`run_once()` does four steps:

1. `lake_position()` finds the next offset per partition in the lake.
2. `read_new(start)` selects only the records from there on.
3. `write_files(new, STAGING)` writes them to staging, where no reader looks.
4. `publish(run)` moves the finished run into the lake with one rename.

What happened in the five situations:

- **First run:** the lake is empty, so all 2,000,000 records are copied.
- **New records:** only the 100,000 new records are copied.
- **Nothing new:** nothing is written, the lake stays the same.
- **Stop while writing:** the partial files are only in staging. The lake is
  unchanged, and the 100,000 records are "not loaded" yet, but not missing.
- **Stop after writing:** the run is complete in staging but not published, so
  the lake is also unchanged.

After both stops, the next run gets the same start position, deletes the
leftovers in staging and copies the 100,000 records again. All checks show
0 duplicates and 0 missing records.

## 3. Output of check_all

```
situation                                 in lake  duplicates  missing  not loaded    run  check
-----------------------------------------------------------------------------------------------
1 first run                             2,000,000           0        0           0  37.6s  PASS
2 new records arrive, run again         2,100,000           0        0           0   6.3s  PASS
3 nothing new, run again                2,100,000           0        0           0   0.4s  PASS
4 run stops WHILE writing: right after  2,100,000           0        0     100,000         PASS
  ... then the next run                 2,200,000           0        0           0   8.5s  PASS
5 run stops AFTER writing: right after  2,200,000           0        0     100,000         PASS
  ... then the next run                 2,300,000           0        0           0   8.6s  PASS
-----------------------------------------------------------------------------------------------
Exactly once after every run: YES
```
