# AGENTS.md

Guidance for anyone changing this project, people and AI coding agents alike.
These are defaults, not hard rules. If a task needs a different approach, take
it, explain why, and update this file and the docs to match. When this file and
the code disagree, the code wins, and this file should be fixed.

## The project

plainnotes is a small self-hosted web app for one person, for writing and
finding notes that are stored as plain text files. It runs as a single Docker
container.

- What it does and how to run it: `README.md`
- Every setting, the data folder and running behind HTTPS: `docs/configuration.md`
- How notes are stored, and using the app: `docs/guide.md`
- Security model: `docs/SECURITY.md`
- Local setup, the tests and updating dependencies: `docs/CONTRIBUTING.md`

Python 3.13+ and FastAPI, no database or index (the files on disk are the only
record), no frontend build step. `app/` is the server, `app/static/` the web
page, `tests/` the tests.

## Working on a task

- If a request is unclear or could mean more than one thing, ask before writing
  code. Don't guess at requirements.
- State the assumptions you make.
- Keep changes focused on what was asked. If you notice something else worth
  fixing, mention it rather than quietly changing it.
- For bigger changes, such as new dependencies, a different data or config
  format, or restructuring, describe the plan and get agreement first.
- Ask before anything destructive: deleting data, force-pushing, rewriting
  history.
- Prefer the simplest solution that works. This is a small app; keep it small.

## Code

- Follow the patterns and style already in the codebase.
- One responsibility per module, and no duplicate code: reuse or extend existing
  helpers before writing new ones.
- Comments explain why, not what. Remove dead code instead of commenting it out.
- Settings are `PLAINNOTES_` environment variables, read and checked in
  `app/config.py`. Everything works the same with and without Docker.
- Add a dependency only when it clearly earns its place, and say why. The server
  has two, and the web page has two (`app/static/vendor/`).
- Fail with clear error messages, especially for configuration mistakes.
- The server is one process: the lock on the notes folder and the login limits
  live in its memory.
- The web page has no inline JavaScript or CSS: the Content-Security-Policy
  blocks them. UI changes should work in light and dark mode, on phone-sized
  screens and with the keyboard.

## Tests

- New features and bug fixes come with tests. For a bug, where practical, first
  write a test that fails because of it.
- Run the full test suite before calling a change done. Fix failures; don't
  skip or weaken tests to make them pass.
- If you change how the container is built or run, run the Docker tests too.
- Never claim something works or tests pass without running them. If you
  couldn't run something, say so.

## Documentation

Docs are part of the change, not a follow-up. Explain each thing in one place
and link to it from the others, so that they never contradict each other.

- Added, renamed or removed an environment variable: update the table in
  `docs/configuration.md`, and the README example if it's commonly used.
- Changed behavior users can see: update `README.md` and the relevant docs page.
- Touched the login, attachments, headers or permissions, or updated a vendored
  library: make sure `docs/SECURITY.md` is still true.
- Changed setup, commands or tests: update `docs/CONTRIBUTING.md`.
- Visibly changed the UI: retake the README screenshot.
- Write for someone installing from scratch. Keep it short and concrete.

## Security and privacy

- Treat every request, upload, file name and header as untrusted input, and the
  files in the data folder too.
- Names from requests become paths only through `fsutil.safe_child()`, and
  symlinks are never followed.
- HTML made from a note enters the page only through `markdown.js`, which
  sanitizes it.
- The server never deletes or overwrites a note by itself: a save keeps the
  previous content in `.history/`, and a deleted note goes to the trash.
- Passwords, session cookies, note content and search terms never reach the log.
- Don't weaken existing protections, such as the Content-Security-Policy, the
  CSRF header, the login limits or the non-root container, without discussing it
  first.
- New settings should default to the safe option.
- Never commit secrets, real passwords, personal data or real domains. Use
  example.com and obvious placeholders in docs, tests and screenshots.

## Git

- Don't commit or push directly to `main` unless the user explicitly asks for
  it. Work on a branch and open a pull request instead.
- AI agents: commit or push only when asked.
- Small, focused commits whose message says what changed and why.
- Call out breaking changes (configuration, data layout, file ownership) in the
  commit message.
- Don't commit generated files, local data, virtual environments or build output.
- Keep personal information, internal hostnames and links to private chat
  sessions (such as `Claude-Session:` lines) out of commits, PR descriptions
  and comments.
