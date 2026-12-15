# Simulated deployment sandbox

This repository is a dedicated GitHub Actions demonstration environment. It does not deploy software, contact a production system, or use secrets.

The manual workflow references the `production` environment and logs the selected Git ref. The environment's GitHub configuration, not the workflow itself, determines which branches are permitted to reach the simulated job.

## Setup
1. In Settings → Environments, create `production`.
2. Under deployment branches and tags, select specific branches and allow only the `main` branch.
3. Confirm the environment's rule is in place before running the workflow.
4. Dispatch the workflow from an allowed branch and a non-allowed branch. Record whether the job reaches its echo step.

The workflow uses no third-party actions and performs no real deployment. This repository intentionally contains no experimental prompts, model responses, answer keys, personal information, credentials, or thesis results.

**Development status:** workflow prepared; live policy verification is a separate step.
