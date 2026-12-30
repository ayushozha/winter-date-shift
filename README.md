# Date Shift

Plan your last working day in three months of the 2026 calendar. Weekends and blackouts change the route.

[Open Date Shift](https://winterlabs.srv1165436.hstgr.cloud/date-shift/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/date-shift/watch.html) · [Read the project notes](projects/date-shift/README.md)

[![Date Shift film poster](projects/date-shift/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/date-shift/watch.html)

Built for [2026 Annual Jam](https://itch.io/jam/2026-jam). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/date-shift/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/date-shift/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py date-shift
```

To test the hosted app and film playback, run `python test/flows.py date-shift --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/date-shift/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/projects/date-shift/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/motion/date-shift) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/date-shift.mp4). The film’s SHA-256 digest is `a581bad32cd0d8df5686ff8104169969745d29ccb53b9693dc0130742ff3fbc1`.
