# Classroom Attendance

**English** | [繁體中文](README.zh-TW.md)

Self-hosted attendance for in-person classes. The projector shows a QR code that changes every ten seconds, each student ID is bound to one phone, and the teacher spot-checks a few random names. One FastAPI file, one SQLite database, one Docker container.

It is built against two things: a classmate signing in for someone who is absent, and signing in from outside the room.

<p>
  <img src="docs/img/projector.png" width="66%" alt="Projector page: a large QR code, the six-digit fallback code, seconds until the next rotation, and the signed-in count">
  <img src="docs/img/student-receipt.png" width="25%" alt="Student receipt on a phone: a red seal reading 'present', the student's name, ID and time">
</p>

*Left: the projector page. Right: what a student sees after signing in. All names and IDs in the screenshots are invented.*

> The interface is in Traditional Chinese (Taiwan) only. Code comments and the teacher's handbook are in Chinese too. This README is the English entry point.

## How it works

Five layers, from cheapest to most human:

| Layer | What it does | What gets past it |
|---|---|---|
| Rotating QR | HMAC-signed time slice, new code every 10 s, still accepted for 30 s after it rotates out. A six-digit code under the QR rotates in step, for phones whose camera cannot read the screen (`/c`). | A photo relayed to someone outside, for at most 40 s |
| One ID, one phone | On first sign-in the phone gets a server-issued `HttpOnly` cookie (400 days, `__Host-` prefixed over https) and the student ID is bound to it. From another phone or browser the student is asked for their PIN; the right PIN moves the binding there and the row is flagged *rebound from another browser*. If a second ID signs in from a phone that is already bound, it is not bound to that phone, and both students are held as *pending* until the teacher has looked at them. A first binding or rebind whose server-side fingerprint (IP, browser, language) matches another successful sign-in in the same session is also held as pending. The teacher can unbind or reset. | Handing over your unlocked phone, or handing over your PIN |
| PIN | 4 to 6 digits, chosen at binding, stored as PBKDF2-SHA256. Needed only when binding or moving to a new phone or browser, never on the bound phone. Wrong attempts are counted per phone per session (default 3) and per student ID across all phones (20); the same wrong PIN resent within a minute counts once, a correct PIN clears the count, and a teacher reset unlocks. | — |
| Random spot check | The session page draws N names and shows them in large type. The teacher calls each name and looks up. "Not here" turns that student absent, and anyone who signed in from the same phone goes absent with them. In a binding session it also revokes the binding, and that ID cannot bind again that day. | — |
| IP comparison | Student's public IP against the projector page's, recorded with each sign-in for later inspection. It is not shown anywhere in the interface: when teacher and students are each on their own mobile network, the addresses never match and the flag means nothing. | Anyone on mobile data |

The honest summary: layers 1 to 3 make cheating inconvenient, and layer 4 is what actually catches it. If you never spot-check, a student holding a friend's unlocked phone, or a friend's PIN, can sign in for them.

## What a class looks like

**First meeting of a course**: run a *binding session*. Students scan, enter student ID, full name and a PIN twice. It stays open ten minutes, records no absences and never shows up in reports. Names that match the roster in length and first character are accepted and flagged for the teacher to glance at, so variant characters do not lock anyone out.

**Every meeting after that** (about four minutes of the teacher's attention):

1. Open `/t` on the laptop, press *Start*, drag the projector page to the projector.
2. Students scan. Their name is already on the page; one tap and they are done. No PIN.
3. The attendance window (default 3 min) closes on its own; a red hint in its last minute reminds you to extend if people are still filling in. Late arrivals can still sign in as *late* until the late limit (default 15 min). What counts is when the phone *scanned*, not when the form was submitted.
4. Press *Spot check*, call the names, press *here* or *not here*.
5. Press *Close*. Everyone who did not sign in is marked absent. Pressed it by mistake? *Undo close* within 10 minutes removes the automatic absences, keeps everything else and reopens both windows for at least 2 minutes.

The session page shows a live funnel (phones that scanned, scans that arrived expired, submissions, successes) and a list of students who have been rejected twice or more, with the reason. Each stuck student has a *Reset PIN* button next to them, and tapping the name fills their ID into manual sign-in. When the count stops moving, this is where you see which step is losing people.

<p><img src="docs/img/teacher-session.png" width="80%" alt="Teacher's session page: counts by status, spot-check names in large type with here / not here buttons, and the live roster with flags"></p>

*The teacher's session page during a spot check. The red flags are genuine detections: this demo drove nine simulated phones from one machine, which is what the same-device fingerprint check exists to notice.*

Also there: manual sign-in for a dead phone, excused absences, voiding a whole session when the projector or network failed, bulk-correcting automatic absences, per-student unbind and PIN reset, a semester report with every session linked, CSV export, a self-service page where students see their own record (`/me`), and optional posting of the absence list to a Discord channel, with a *do not auto-post* switch for sessions that went wrong. Afterwards, `tools/session_report.py` prints an anonymised timeline of where each student got stuck and what the teacher did.

## Quick start

Local, no Docker. Use Python 3.12, the version the Docker image and the full CI gate run (CI also runs the non-browser tests on 3.14 and 3.15), with the `venv` module. A fresh Ubuntu 24.04 ships neither `python3-venv` nor, on minimal and server images, Python itself:

```bash
sudo apt install python3 python3-venv    # Ubuntu / Debian; skip on macOS
```

Then, from the repository root:

```bash
python3 -m venv .venv && .venv/bin/pip install --require-hashes -r requirements.lock

export ATTEND_SECRET=$(python3 -c "import secrets;print(secrets.token_hex(32))")
export ATTEND_TEACHER_PASSWORD=change-me

mkdir -p data/rosters
printf 'student_id,name,class\nS001,王小明,Demo\nS002,陳大文,Demo\n' > data/rosters/demo.csv
.venv/bin/python manage.py import-roster --code DEMO --name "Demo course" --csv data/rosters/demo.csv
.venv/bin/uvicorn app:app --port 8000
```

Keep roster files under `data/`. That directory is excluded from git and from the Docker build context; a CSV left in the repository root is neither, so `git add .` would commit it and `docker compose build` would copy it into the image.

The two `export` lines only last for the current shell. The server refuses to start without them (`需要環境變數 ATTEND_SECRET 與 ATTEND_TEACHER_PASSWORD`), and a new `ATTEND_SECRET` in a new shell invalidates every phone bound so far, so for anything longer than a quick look put them in a file you `source`.

Open <http://127.0.0.1:8000/t> and log in. The QR encodes `ATTEND_BASE_URL` (default `http://127.0.0.1:8000`), so a real phone can only follow it once that variable points at an address the phone can reach.

Roster CSV columns are `student_id`, `name`, `class` (the Chinese headers `學號`, `姓名`, `班級` also work). Student IDs are normalised on import: full-width characters become ASCII, whitespace and zero-width characters are removed, letters are upper-cased. Importing again is safe: existing students keep their PIN and phone binding; pass `--prune` only when someone has really dropped the course, because it deletes their records.

## Deployment

```bash
cp .env.example .env && chmod 600 .env      # fill in the three required values
mkdir -p data && sudo chown -R 10001:10001 data
docker compose build && docker compose up -d
```

`-R` matters if you ran the quick start in the same directory first. Without it, `data/attend.db` stays owned by your own user, the container (uid 10001) cannot write to it, and the health check still reports *healthy* while *Start* fails with a 500 (`sqlite3.OperationalError: attempt to write a readonly database` in `docker compose logs`).

The image is built from a base image pinned by digest and installs the exact package versions in `requirements.lock`, checked against their hashes, so the same commit builds the same environment. `requirements.txt` lists the direct dependencies; the command that regenerates the lock is at the top of `requirements.lock`.

The container listens on `127.0.0.1:3009`, runs as a non-root user with a read-only filesystem and all capabilities dropped. Put a TLS-terminating reverse proxy in front of it. With Caddy:

```caddyfile
attend.example.edu {
	request_header -CF-Connecting-IP   # remove this line if you ARE behind Cloudflare
	reverse_proxy 127.0.0.1:3009
}
```

Things that will bite you if you skip them:

- **Client IP.** The app takes the client address from `CF-Connecting-IP` first, then from the last hop of `X-Forwarded-For`. Behind Cloudflare that is correct, provided your origin only accepts Cloudflare's address ranges. Without Cloudflare, strip `CF-Connecting-IP` at your proxy as shown above, or any student can forge the address used for the IP record and for rate limiting. Rate limits count IPv6 clients per /64.
- **One worker.** Rate limits live in process memory. Running several workers silently disables them. The Dockerfile already starts a single worker; keep it that way.
- **Never rotate `ATTEND_SECRET` mid-semester.** Device hashes are derived from it, so every phone binding in every course breaks at once. To invalidate the teacher's login, use *Log out*, which revokes all teacher sessions.
- **CDN caching.** Every page and API response carries `Cache-Control: private, no-store`, and the CSV export lives at `/export/csv` with no file extension, because CDNs that cache by extension will otherwise keep a report full of student names at the edge for hours. Static files are cached for a week; the font URL carries a content hash and is cached for a year as `immutable`, so a rebuilt font gets a new URL.
- **Build first, then restart.** `docker compose build` followed by `up -d` keeps the outage to a few seconds. Do not deploy while a session is open.

### Configuration

Environment variables:

| Variable | Required | Meaning |
|---|---|---|
| `ATTEND_SECRET` | yes | Signing key for QR tokens, teacher tokens and device hashes |
| `ATTEND_TEACHER_PASSWORD` | yes | The single teacher password |
| `ATTEND_BASE_URL` | yes in production | Public URL students reach. Drives the QR contents, cookie naming (`__Host-` only over https) and the addresses printed on help pages |
| `ATTEND_DB` | no | SQLite path. Defaults to `/data/attend.db` in the container, `./data/attend.db` otherwise |
| `DISCORD_TOKEN` | no | Bot token, only if you want absence lists posted to Discord |

Per-course settings, editable on the roster page or with `manage.py set`. Values outside the range are clamped by the server; `manage.py set` refuses them and prints the value that would actually apply.

| Key | Default | Range | Meaning |
|---|---|---|---|
| `open_minutes` | 3 | 1 or more | Window in which a scan counts as *present* |
| `late_minutes` | 15 | not less than `open_minutes` | Until when a scan counts as *late*, measured from the start. Give it a few minutes more than `open_minutes`: when the two are equal, someone who scans in the last second and submits after the window has no late window to fall into and is marked absent |
| `bind_minutes` | 10 | 3 to 30 | Length of a binding session |
| `qr_interval` | 10 | 5 or more | Seconds between QR rotations. Do not change it while a session is open; the codes on screen stop working at once |
| `qr_grace` | 30 | 0 to 120 | Seconds a rotated-out QR is still accepted |
| `grant_seconds` | 180 | 30 to 900 | Time allowed to fill in the form after scanning |
| `spot_n` | 3 | 1 or more | Names drawn per spot check |
| `pin_max_fail` | 3 | 1 or more | Wrong PINs from one phone before that phone is locked for the session. A second limit of 20 per student ID across all phones is fixed in code |
| `ip_check` | true | | Record whether the student's public IP differs from the projector page's. Stored only; nothing in the interface shows it |
| `allow_bind` | true | | Allow binding for students who have never set a PIN. Turn off after week one so nobody can claim an unbound ID. Students who already have a PIN, and students reset by the teacher that day, bind regardless |
| `discord_channel` | empty | 17 to 20 digits | Channel ID for the absence list |

Command line:

```bash
python manage.py list
python manage.py import-roster --code DEMO --name "Demo course" --csv data/rosters/demo.csv [--dry-run] [--prune] [--force]
python manage.py set --code DEMO --key qr_grace --value 30
python manage.py delete-course --code DEMO
```

`import-roster` checks the whole file before writing anything; if any check fails, the database is left untouched. `--dry-run` prints what would be added, updated and deleted. Renames are printed line by line, and some of them need `--force`: renaming a student who is already bound or has a PIN, pruning more than a tenth of the roster, a pruned and an added student with the same name (usually a changed ID, whose records would go with the old one), or a course code that looks mistyped (no ID in common with the existing roster, or a different course name). A name that is a shorter prefix of the old one (a truncated export) and an ID that is not alphanumeric after normalisation are refused even with `--force`.

In Docker, prefix with `docker compose exec -T attend`. Paths are then resolved inside the container, where `data/` is mounted at `/data`, so a local `data/rosters/demo.csv` becomes `--csv /data/rosters/demo.csv`. A roster can also be piped in without touching the server's disk: `cat data/rosters/demo.csv | ssh host 'cd /path && docker compose exec -T attend python manage.py import-roster --code DEMO --name "Demo" --csv /dev/stdin'`.

`scripts/parse_rosters.py` is an example of turning registrar exports into that CSV. It handles two formats used in Taiwan (NTHU's Big5 class list and NTUB's HTML-disguised-as-XLS export); expect to adapt it to your own school.

## Student data

The database holds student IDs, names, class labels, salted PIN hashes, device hashes, and for every sign-in the time, public IP and flags. It also keeps an event log (rejections with their reason, teacher actions) keyed by a device-hash prefix and student row, which is what `tools/session_report.py` reads. It is a plain SQLite file. The CSV export contains only IDs, names, class labels and each session's status; flags and IPs stay in the database. Keep backups encrypted or on storage you control, check what your institution requires before hosting it off campus, and delete the database when the semester ends (`manage.py delete-course`, or remove `data/attend.db` for a clean slate).

Nothing in this repository is real student data. Test fixtures use invented IDs (`9994A…`, `999…`) and invented names; every Chinese full name in the test material must appear in `tests/FAKE_NAMES.txt`, and a test enforces this.

## Tests

Besides Python 3.12 and `python3-venv` from the quick start, the test gate needs:

- [uv](https://docs.astral.sh/uv/getting-started/installation/), to install the pinned tool versions.
- `curl`. `tests/gate.sh` polls `/healthz` with it before each server-backed layer. If it is missing, the gate stops before the first layer and says so. Minimal Ubuntu images do not include it: `sudo apt install curl`.
- For `--full` only, the `sqlite3` command-line tool (`sudo apt install sqlite3`), used by the load layer.

```bash
uv venv .venv && uv pip install -p .venv/bin/python -r requirements.txt -r tests/requirements-dev.lock
.venv/bin/python -m playwright install --with-deps chromium webkit
tests/gate.sh --quick     # nine layers, about six minutes on a 4-core cloud VM
tests/gate.sh --full      # adds real-clock timing, load, classroom rehearsal, flakiness
```

- If `.venv` already exists from the quick start, run only the `uv pip install` part. Recent versions of uv refuse to overwrite an existing environment, and because the line is chained with `&&`, nothing would get installed. `uv venv --clear .venv` replaces the environment if that is what you want.
- `--with-deps` installs WebKit's system libraries through `apt` and asks for `sudo`; on a fresh Ubuntu, WebKit does not start without them. On macOS the flag does nothing and can stay.
- Each layer's full output goes to `/tmp/attend-gate/<layer>.log`.

CI runs `tests/gate.sh --quick` on every pull request and every push to `main` (the same nine layers; the four `--full` layers depend on wall-clock timing or machine load and stay local).

The layers are static analysis, unit tests with 97% branch coverage (including the friction regressions, `manage.py` and the diagnostic tools), a Hypothesis state machine holding seven invariants, scenario scripts, Schemathesis fuzzing, and Playwright end-to-end runs with Chromium as the teacher and WebKit as an iPhone. Details are in [`tests/README.md`](tests/README.md) (Chinese).

Coverage is not the metric this project trusts. The first classroom trial ran with every one of those layers green, and six of the nine phones that connected managed to sign in. Server logs showed why: 5 of 17 scans arrived after the QR had already expired, all five on Android phones. Getting from the camera recognizing the code to the browser sending its request took 5 to 20 seconds, and at the time a rotated-out QR stayed valid for only 5. So the suite gained `tests/rehearsal.py`, which drives thirty simulated phones through a real browser with a delay model fitted to those logs, and the pass criterion became classroom outcomes: at least 95% of the class signed in, 90th-percentile time under 60 seconds.

| Rehearsal, 30 students, two seeds | Before | After |
|---|---|---|
| First meeting: students who completed binding | 87–90% | 97–100% |
| Scans arriving already expired | 24–36% | 0% |
| Regular meeting: 90th-percentile time to sign in | 37–42 s | 19–33 s |

These are simulation figures. The first real class on the reworked version was small: six phones scanned, none arrived expired, all six bound successfully.

The rehearsal also models another failure seen in class: students whose phone presents a fresh browser every week (on iPhone, the Control Centre scanner and private tabs) and who may have forgotten their PIN, plus a simulated teacher working the stuck list. It runs two seeds and also checks that the teacher never has to help more students than the model made forget. `--same-network` puts the whole class behind one IP and one browser string, the worst case for the fingerprint check, and prints how many would be held as pending.

## Layout

```
app.py                 the whole server: routes, schema, migrations, rate limits
manage.py              roster import and course settings CLI
templates/  static/    Jinja pages and the subset display font
tests/                 gate.sh, the test layers, rehearsal.py
tools/session_report.py    anonymised timeline of one session from the event log (read-only)
tools/log_funnel.py    rebuild the sign-in funnel from reverse-proxy access logs
tools/subset_font.py   rebuild the font subset when page text or roster names change
scripts/parse_rosters.py   example registrar-export parsers
docs/OPERATIONS.zh-TW.md   the teacher's handbook (Chinese)
```

## Contributing

Bug reports, questions and pull requests are welcome. Run `tests/gate.sh --quick` before opening a pull request; CI runs the same gate. The code is maintained in the author's working copy and published here with each release, so an accepted pull request is applied there and arrives in the next release instead of being merged directly. Details are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Security

Please do not open a public issue for a vulnerability, especially one that would let a student sign in for someone else or read other students' data. Report it privately through *Report a vulnerability* on the repository's Security tab. See [`SECURITY.md`](SECURITY.md).

## License

Code is released under the [MIT License](LICENSE). Third-party notices are in [`NOTICE`](NOTICE).

`static/fonts/ZhuqueFangsong-subset.woff2` is a subset of [Zhuque Fangsong](https://github.com/TrionesType/zhuque), © 2023 JadeFoci, distributed under the SIL Open Font License 1.1; the license text is in [`static/fonts/OFL.txt`](static/fonts/OFL.txt).

## Author

Chenwei Chiang, Department of Creative Technologies and Product Design, National Taipei University of Business. Written for the author's own courses and used in them every week.
