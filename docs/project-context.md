# Project context

## Architecture

Bug Manager is a browser-based static demo. The site files are under `public/` (`index.html`, assets, and `robots.txt`). The repository-root `.htaccess` is staged alongside those files for hosting; `serve.py` serves only `public/` locally and adds security-related response headers.

## Safe local commands

- `python3 serve.py --host 127.0.0.1 --port 8430` starts the local demo. Do not run it as a deployment check.
- `python3 -m py_compile serve.py` syntax-checks the server script (writes bytecode cache locally).
- `git status --short` checks the worktree.

## Dependencies and constraints

The Python server uses the standard library; the project documents no package installation requirement. The browser demo consists of static HTML, CSS, and JavaScript. The deploy workflow stages `public/` and `.htaccess`, then transfers via FTPS when a push occurs on `main`.

## Unknowns

The hosting account's runtime configuration and deployed state are not verified here. No behavior or successful live deployment is implied by this document. A pull-request event is not a deploy trigger in the current workflow.
