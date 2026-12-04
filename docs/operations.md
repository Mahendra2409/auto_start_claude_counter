# Operating the Claude warmup workflow

## Follow a ping from one window to the next

The [workflow](../.github/workflows/warmup.yml) has two jobs. **wait** reads [next_run.txt](../next_run.txt) from `main`. The file contains a Unix timestamp in seconds. The trigger determines what the job does with it.

| Trigger | When the ping runs |
| --- | --- |
| Manual dispatch with default inputs (`force=true`, `chain=false`) | Immediately. Use this for setup or to resync. |
| Dispatch from the previous ping (`force=false`, `chain=true`) | At the stored time, or immediately if it has passed. If the time is more than 5½ hours away, the waiter exits and leaves recovery to the schedule. |
| Scheduled backup, or manual dispatch with both inputs false | Once the stored time is at least five minutes overdue. Otherwise the ping job is skipped. |

**ping** installs Claude Code on an Ubuntu runner and sends `hi` using `--model haiku`. It checks for a successful result and reads the five-hour reset from the streamed `rate_limit_event`. The outcome sets the next timestamp.

| Outcome | Next due time |
| --- | --- |
| Successful ping with a future reset time | Reported reset plus 30 seconds |
| Successful ping without a usable reset time | 5 hours 5 minutes after the ping |
| Rejected OAuth token | 6 hours after the rejection |
| Other ping failure | 10 minutes after the last attempt |

The job commits the timestamp if it changed, pushes to `main`, and dispatches another waiter. Starting a chained waiter replaces an older chained wait job. A scheduled backup checks at minutes 07, 17, 27, 37, 47, and 57 each hour. GitHub can delay scheduled runs, so recovery can happen later than the due time.

## Diagnose a run

From a clone of your repository, find the run ID and read its completed job logs:

```sh
gh run list --workflow warmup.yml --limit 10
gh run view RUN_ID --log
```

| What you see | What to check or do |
| --- | --- |
| **wait** has been running for hours | Open **Wait for reset** and compare its UTC target with the latest timestamp commit. A sleeping waiter is expected until that time. |
| **Backup check: nothing to do.** | The stored time has not reached the five-minute overdue threshold. The skipped ping is expected. |
| **Claude token rejected** | Run `claude setup-token` again and replace the repository secret using the [setup instructions](../README.md#set-up-your-repository). Dispatch a default manual run to retry immediately. The six-hour retry exceeds the waiter's cap, so automatic recovery relies on the scheduled backup. |
| **Ping failed** | Inspect the warnings in **Say hi**. Each attempt has a 120-second timeout. Ordinary failures get up to three attempts, one minute apart. After the last failure the job schedules a retry, then marks the run failed. |
| The state commit or next dispatch failed | Inspect the end of **Say hi**. The built-in GitHub token needs `contents: write` to push and `actions: write` to dispatch. Check repository policies and branch rules on `main`. After resolving the error, dispatch a default manual run. |
| The due time passed and there is no active waiter | Check that the workflow is enabled. To recover immediately, dispatch a default manual run and confirm the new waiter appeared. |

## Pause and resume

To pause, open **Actions → claude-warmup**, choose **Disable workflow** from the workflow menu, then cancel any queued or in-progress runs for this workflow. Canceling only the waiter leaves the scheduled backup able to restart the chain.

To resume, enable the workflow and dispatch it once with its default inputs. The ping reads the current Claude window and writes a fresh due time. You do not need to edit `next_run.txt` by hand.
