# PBS Exit Status
**NOTE:** This is unofficial. This is based on my experience with submitting
jobs and digging around other semi-derelict PBS TORQUE and Adaptive Computing
documentation pages and email lists.

This document describes the `exit_status` field of the job completion emails
that you get. Briefly, there are three ranges of exit codes:

- **Negative exit status codes** mean that there was an error with the job
  scheduler. Most of these are problems that should be reported to the support
  desk: help [at] msi.umn.edu.
- **Exit status codes 0-126** are the exit codes of the shell process. The exact
  meaning of these depends on the program that you were running. UNIX convention
  is that 0 is success, and greater than 0 is an error, but not all programs
  follow this convention.
- **Exit status codes >=127** mean the job was killed by a `signal` - the system
  killed the job for some reason. See `man signal` for all the signals that are
  possible. The exit code is 126 + the signal value.

Here are the tables you care about:

## Negative Exit Status

| Code  | Name                      | Meaning                                         | Resolution                                                         |
|-------|---------------------------|-------------------------------------------------|--------------------------------------------------------------------|
| `-1`  | `JOB_EXEC_FAIL1`          | Job failed before files could be created        | Check read/write/execute permissions of directories                |
| `-2`  | `JOB_EXEC_FAIL2`          | Job failed after files could be created         | Check read/write/execute permissions of directories                |
| `-3`  | `JOB_EXEC_RETRY`          | Job failed, server will automatically re-queue  | Ask support                                                        |
| `-4`  | `JOB_EXEC_INITABT`        | Job failed on MOM (node manager) initialization | Ask support                                                        |
| `-5`  | `JOB_EXEC_INITRST`        | Job failed on MOM initialization                | Ask support                                                        |
| `-6`  | `JOB_EXEC_INITRMG`        | Job failed on MOM initialization                | Ask support                                                        |
| `-7`  | `JOB_EXEC_BADRESRT`       | Job failed restart                              | Ask support                                                        |
| `-8`  | `JOB_EXEC_CMDFAIL`        | Scheduler could not execute script              | Ask support                                                        |
| `-9`  | `JOB_EXEC_STDOUTFAIL`     | Scheduler could not create stdout/stderr files  | Make sure no illegal characters in filenames, check permissions    |
| `-10` | `JOB_EXEC_OVERLIMIT_MEM`  | Job exceeded a memory limit                     | Increase memory allocation                                         |
| `-11` | `JOB_EXEC_OVERLIMIT_WT`   | Job exceeded a walltime limit                   | Increase walltime allocation, or try to shorten tasks              |
| `-12` | `JOB_EXEC_OVERLIMIT_CPUT` | Job exceeded a CPU time limit                   | Increase time allocation, or try to decrease the size of the tasks |

## Exit Status >=127

There are a lot of these. See `man signal` for the full list. I'm going to just
list the few I've gotten frequently here. I've mostly gotten them when trying
to run Java programs or many tasks with `parallel`. The best way to resolve
these types of errors is to check the `stdout` and `stderr` files that were
written for your job. In the case of GATK, I find it is usually a Java virtual
machine memory problem.

| Code   | Name      | Meaning                                 |
|--------|-----------|-----------------------------------------|
| `127`  | `SIGHUP`  | Hangup. Terminal disconnected.          |
| `134`  | `SIGKILL` | Kill. A very bad way to stop a process. |

## Parallel Exit Status
GNU parallel has a strange way of reporting exit status - it sums the exit codes
of the processes that you run. Assuming that the program returns `0` on success
and `1` on failure, you can use the `parallel` exit status to count how many
of your processes failed.
