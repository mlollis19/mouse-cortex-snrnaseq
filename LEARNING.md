# Learning log

## Dec 30, 2026 — Git basics

- `git status` — what's changed, what's staged
- `git add <file>` — stage a file for the next commit
- `git commit -m "message"` — record staged changes locally
- `git push` — send commits up to GitHub


Also set up: Git config (name/email), cloned first repo,
personal access token stored in Keychain.

## Dec 30, 2026 — Python setup

Set up conda env `sc-python` with scanpy + jupyterlab.
Debugging: installs kept failing to compile numba/llvmlite.
Cause — Mac is Apple Silicon (arm64) but Anaconda was the
Intel build running under Rosetta, so no prebuilt packages
matched. Fixed by installing Miniforge (arm64 native).

Set up Python with conda or mamba and make an environment with scanpy, pandas, 
matplotlib, jupyterlab. Export it to environment.yml.