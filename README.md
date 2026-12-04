![Claude window warmup: GitHub Actions waits for the five-hour reset, pings Haiku, and repeats.](docs/warmup-banner.svg)

# Claude usage window warmup

This GitHub Actions workflow sends `hi` to Haiku through Claude Code shortly after each five-hour usage window resets. It reads the reset time from Claude's response, so if you have already started a window yourself, the next ping follows that window's schedule. Each ping uses the Claude account associated with your token.

## Set up your repository

1. Fork this repository into an account you control. Keep the workflow on `main`, which it checks out and dispatches by name. Open the **Actions** tab and enable workflows if prompted.
2. On your computer, sign in to Claude Code with an account that can use Haiku. Run the following command in an interactive terminal, complete authorization in your browser, and copy the token printed in the terminal.

   ```sh
   claude setup-token
   ```

3. In your fork, open **Settings → Secrets and variables → Actions → New repository secret**. Name it `CLAUDE_CODE_OAUTH_TOKEN` and paste the token as its value. Alternatively, from a clone of your fork, use the authenticated GitHub CLI and paste the token at the prompt.

   ```sh
   gh secret set CLAUDE_CODE_OAUTH_TOKEN
   ```

4. Open **Actions → claude-warmup → Run workflow**, select `main`, and use the default inputs. From the same clone, the equivalent command is:

   ```sh
   gh workflow run warmup.yml --ref main
   ```

## Verify the first ping

Open the run and expand **ping → Say hi**. Look for `Pinged at`, `Next ping:`, and `Started the next waiter.` The commit history for [next_run.txt](next_run.txt) records the next due time in UTC and the reason it was chosen. A new run spending several hours in **wait** is expected. It occupies a GitHub-hosted runner during that time, so account for Actions minutes if running this in a private repository.

For a quick status check from your clone:

```sh
gh run list --workflow warmup.yml --limit 10
```

## Operation and maintenance

The [operations guide](docs/operations.md) explains dispatch inputs, timing, retries, token rotation, and how to pause or restart the chain. The [workflow definition](.github/workflows/warmup.yml) contains the jobs and timing settings.
