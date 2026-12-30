# Copilot Passport demo

A tiny repository that tries out the
[Copilot Passport action](https://github.com/fabrice-ls/skills-write-javascript-actions/releases/tag/v1.0.0)
(`fabrice-ls/skills-write-javascript-actions@v1.0.0`).

## What the action does

1. It looks for a "passport": the file `.github/copilot-instructions.md`.
2. It tells a random dad joke (from icanhazdadjoke.com).

It gives back two outputs:

| Output | What it means |
|---|---|
| `has-passport` | `true` if the passport file exists, otherwise `false` |
| `joke` | The dad joke |

## What this demo checks

The workflow in `.github/workflows/passport-demo.yml` runs two jobs side by side:

| Job | Setup | Expected `has-passport` |
|---|---|---|
| **Passport present** | Uses this repo as-is (it includes `.github/copilot-instructions.md`) | `true` |
| **Passport absent** | Deletes the passport file before running the action | `false` |

Each job fails if `has-passport` is not what we expect, or if the joke is empty.

## How to run it

- It runs automatically on every push.
- To run it by hand: open the **Actions** tab, pick **Copilot Passport demo**,
  click **Run workflow**, choose the `main` branch, then click the green
  **Run workflow** button in the menu.

## How to see the results

1. Open the **Actions** tab of this repository.
2. Click the latest **Copilot Passport demo** run.
3. Scroll down to the run **summary**: each job that reached the
   **Show and check the results** step shows its `has-passport` value and its
   joke. If a job is missing from the summary, check its status and logs.
4. For full logs, click a job (for example **Passport present**) and expand the
   **Show and check the results** step.

A green check means both scenarios behaved as expected. A red cross means
something failed: open the failed job and look at the step with the red mark.
It could be our checks (wrong `has-passport` or empty joke), the action itself,
or the joke website being slow (each job gives up after 5 minutes).
