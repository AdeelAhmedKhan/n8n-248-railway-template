# Rules for this repo

- **Never commit a real secret.** No real `N8N_ENCRYPTION_KEY`, Postgres
  password, or any other credential in any file, including tests,
  examples and the compose test file. Values in `template.json` are
  `secret()` expressions or references to them; test files use obvious
  placeholder values only. Run a secret scan before every push.
- **Pinned upstream image only.** The n8n service references the official
  image `n8nio/n8n` at the exact digest-pinned image in `N8N_VERSION`
  and `template.json` (2.48.8-pc, digest
  sha256:2746eae7cddc84624f9ae2e042c2b4718b1ca452760983027aed7d4668bb576a).
  Never float to `latest` or any moving tag. This repo ships no n8n
  code; it only references the official public image.
- **No push, publish or deploy from this repo.** Pushing to GitHub,
  publishing or updating the Railway template, and test deployments are
  separate, human-approved steps. Build and validate locally only.
- **Honesty in docs.** State plainly that the pin is stable 2.48.8.
  State regular-mode-only plainly: no queue mode, no workers. Never
  claim a live verification that has not run.
