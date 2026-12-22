# V-Taper Coach — install + one-tap Garmin sync

## 1. Put the app online (GitHub Pages)
1. github.com -> New repository -> name it `vtaper` -> Create.
2. Upload ALL files from this zip, keeping the folder structure:
   - index.html, manifest.webmanifest, sw.js, the 3 icon PNGs (repo root)
   - garmin-sync/fetch_garmin.py
   - .github/workflows/garmin-sync.yml  (move it from garmin-sync/.github/workflows/ to the repo's own .github/workflows/ folder)
3. Settings -> Pages -> Deploy from branch -> main / root -> Save.
4. Live in ~1 min at: https://YOUR-USERNAME.github.io/vtaper/

## 2. Install on the phone
Open the URL in Chrome -> menu -> "Add to Home screen" -> Install.
(Samsung Internet: menu -> Add page to -> Home screen.)

## 3. Garmin morning sync
Garmin blocks password logins from GitHub's servers, so the sync signs in with a
saved Garmin session instead of the password.

1. One-time login on your own computer (PowerShell on Windows, Python 3.12+;
   if `python` is not found: `winget install Python.Python.3.12`, then open a
   new PowerShell window):

       curl.exe -sO https://raw.githubusercontent.com/frankholck/vtaper/main/garmin-sync/garmin_login.py
       python -m pip install -U garminconnect
       python garmin_login.py

   Type the Garmin email, password and (if asked) the code Garmin sends. The
   script copies the session to the clipboard.
2. Repo -> Settings -> Secrets and variables -> Actions -> New repository secret:
   - GARMIN_TOKENS = paste the clipboard
3. In the Coach app, tap **Collect Garmin now** (or Actions tab -> "Garmin
   morning sync" -> Run workflow). The Cloudflare relay starts the GitHub
   workflow and Coach waits for the new data automatically.
4. It writes garmin.json to the repo. The app fetches it on launch and
   shows the readiness card: sleep score, hours, HRV vs 7-day baseline,
   resting HR, body battery, plus a GREEN / AMBER / RED verdict. Scale weight
   is auto-logged into the body log.

If the workflow log says the Garmin session is missing or expired, repeat
steps 1-2. Changing the Garmin password also ends the session.

How the session is kept alive: Garmin can replace the refresh token on each
use, so every run stores the newest session in `garmin-sync/session.enc`,
encrypted with a key derived from the GARMIN_TOKENS secret. The file is useless
without that secret. GARMIN_EMAIL / GARMIN_PASSWORD are now only a last-resort
fallback and can be deleted.

## 4. Private Cloudflare relay
The public app never contains a GitHub token. `garmin-relay/` is deployed as the
Cloudflare Worker `vtaper-garmin-relay`. Add one encrypted Worker secret named
`GITHUB_TOKEN`. Use a fine-grained GitHub token limited to the `frankholck/vtaper`
repository with **Actions: Read and write** and no broader repository access.

The relay only accepts the Coach website origin and limits repeat starts for two
minutes. Do not commit the token or paste it into `index.html`.

The relay also starts the Garmin In Focus email (section 5) on time. GitHub's own
timers start hours late or not at all, so three Cloudflare cron triggers start the
email workflow two minutes before each send time, and the workflow sends on the
minute. To put a new version of the relay live from the Cloudflare dashboard:

1. https://dash.cloudflare.com -> Workers & Pages -> `vtaper-garmin-relay` -> Edit code.
2. Replace everything in `index.js` with the contents of
   https://raw.githubusercontent.com/frankholck/vtaper/main/garmin-relay/src/index.js
   and press Deploy.
3. Settings -> Trigger Events -> add three Cron Triggers (times are GMT):
   `28 3 * * *`, `58 9 * * *` and `28 18 * * *`.

(With Wrangler instead: `cd garmin-relay && npx wrangler deploy`; the triggers are in
`wrangler.jsonc`.) Tests: `node --test garmin-relay/test/scheduled.test.mjs`.

## 5. Garmin In Focus email
Three times a day (07:30, 14:00 and 22:30 Dubai time) GitHub pulls the day's Garmin
numbers and emails them with charts: heart rate, Body Battery, HRV, sleep in detail
(score, stages, and heart rate / HRV / Pulse Ox / respiration through the night),
stress, steps and weight. It uses the same saved Garmin session as the morning sync.

1. Create a Gmail app password (needs 2-step verification on the Google account):
   https://myaccount.google.com/apppasswords
2. Repo -> Settings -> Secrets and variables -> Actions -> New repository secret:
   - GMAIL_ADDRESS = the Gmail address (it is both sender and recipient)
   - GMAIL_APP_PASSWORD = the 16-letter app password (spaces do not matter)
3. To send one straight away: Actions tab -> "Garmin In Focus email" -> Run workflow.

If an email does not arrive, open the run in the Actions tab and look at which step
failed:
- "Check the Gmail sign-in": one of the two Gmail secrets is missing or wrong.
- "Pull Garmin data and send the email": Garmin did not answer. If the saved Garmin
  session has ended you get a short email saying so; repeat steps 1-2 of section 3.

Good to know:
- If last night's sleep has not synced by 07:30, the email says so instead of showing
  an older night. With no weigh-in today it shows the last one with its date.
- If nothing at all has synced for today yet (for example the watch is on an earlier
  date while travelling), the email shows the day before and says so at the top.
- The repo is public, so the run log is public. The script only logs which sections
  had data, never a value, and the numbers go nowhere except the email.
- What sends exactly on time is the Cloudflare relay (section 4), once it is set up:
  it starts the workflow two minutes before each send time. Without it the emails
  depend on GitHub's own timers, which start hours late and skip most runs. So there
  is a timer every ten minutes, all day: the first run to start in the hour before a
  send time waits and sends on the minute, one starting up to 90 minutes after still
  sends, and every other run stops within seconds. Either way there is at most one
  email per send time. That is why the Actions tab shows many short "Garmin In Focus
  email" runs each day.
- To change the times, edit `SEND_TIMES_DUBAI` in `garmin-sync/in_focus_slots.py`,
  and the send times and cron triggers of the relay if it is in use (`garmin-relay/`,
  then put it live).
- To look at the email without Garmin or Gmail (made-up numbers):

      cd garmin-sync
      python -m pip install matplotlib
      python sample_garmin_day.py sample.json
      python in_focus_report.py --from-file sample.json --out-dir preview

  then open `preview/email.html`. Tests: `python -m unittest test_in_focus_report`.

## Private visual progress photos
- Open **Progress -> Visual Progress** to take or choose front, side, and back photos.
- Photo copies are compressed and saved only in the phone browser's private IndexedDB storage.
- Photos are never committed to GitHub, written to `garmin.json`, or uploaded by the app.
- Removing site data or uninstalling the PWA can delete the private copies, so keep originals in Samsung Gallery or Secure Folder.

## Training plan
- Three full-body sessions (A, B, C), any day of the week. Each trains back, side delts, chest or
  shoulders, and legs, so a missed session never leaves a muscle untrained. **Hotel** (dumbbells and a
  bench) counts as one of the three. **Bonus** is for weeks when all three are done.
- Every session has a 30-minute version that keeps the main lifts and still counts.
- "Last time" weights follow the exercise, not the workout, so they carry over between sessions and
  from the earlier five-workout split. After two weeks away the app suggests a lighter start.
- **Plan -> Training plan** switches back to the five-workout split. History is kept either way.
- The bars at the top show sessions per week for the last eight weeks against the target.
- Log shoulders and waist under **Weigh-in and measurements** to see the V-taper ratio.
- Targets are set under **Plan -> Settings**.

## Online save
- **Plan -> Online save**: choose a passcode (8+ characters) and tap **Turn on online save**.
  Sessions, weights, habits and weigh-ins are then saved online after every change.
- On a new phone, install the app and turn on online save with the same passcode: the history
  is restored and joined with anything already on that phone.
- The data lives in the Supabase project `vtaper-coach` (not in this repo). It can only be read
  or written with the passcode; five wrong passcodes lock it for 15 minutes. The last saved
  state of each day is kept for 60 days as a safety net.
- Photos are not saved online; they stay on the phone.
- `online-save/setup.sql` is the one-time database setup. `.github/workflows/online-save-keepalive.yml`
  pings the store every two days so the free-tier project is not paused for inactivity.

Readiness logic:
- GREEN: every planned set, one or two reps in reserve
- AMBER: one set less on everything except side delts
- RED: a walk is the better choice; otherwise main lifts only, two easy sets each
- BY FEEL: no reading from last night, so train as planned
One bad reading gives AMBER; it takes two for RED. Body Battery is the charge at wake-up.

## Notes
- PRIVACY: the repo is public (required for free GitHub Pages), so
  garmin.json (daily sleep/HRV numbers, no identity) is publicly
  reachable by anyone with the URL. If you want it private, make the
  repo private and enable Pages via a GitHub Pro plan instead.
- Garmin has no official personal API; the sync uses the community
  `garminconnect` library with your own Garmin session. Garmin can change
  its login at any time, which may require updating the library.
- App data (sets, habits, weigh-ins) lives on the phone. Don't clear
  site data for the app URL.
