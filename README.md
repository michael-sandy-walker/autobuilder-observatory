# Autobuilder Observatory (local)

How to use it -- reviewing Autobuilder's own decisions, asking, following development and runs -- is described in
the Autobuilder repository's `docs/observatory.md`. This README covers starting it and how it works.

## Access outside Codex

Open [http://127.0.0.1:8090](http://127.0.0.1:8090) in any browser on this machine
while the Observatory server is running. Codex is not required.

To start the server independently, run in a terminal:

```bash
cd /home/anugeshtu/IdeaProjects/autobuilder
python3 observatory/server.py
```

Keep the terminal open while using the Observatory. Press Ctrl+C to stop it.
Requires Python 3.10 or later, with no additional packages.

The server accepts connections only from this machine. Access from another device
requires additional setup.

## Server and data sources

The server serves `dist/` and proxies a fixed set of read-only JSON endpoints
from the run on port 8081 and home context on port 8080. Override with
`--port`, `--run-port`, and `--home-port`. It binds only to loopback.

The dashboard refreshes every five seconds. Each source reports errors separately;
an unavailable backend never substitutes example data. Roadmap and Tickets read Autobuilder’s own `.claude-memory/roadmap.md` through
the existing `scripts/next_work.py` parser. The local `/api/snapshot` includes
the development queue, and `/api/tickets/<ID>` provides each ticket’s source
text and line number. These views work without the evolution backend. Ticket
status follows the authoritative marker, preserving distinct closure kinds. Recent run events provide changes, agent activity, decisions,
evaluations, and signal evidence. These views cover the backend's recent event
window, not its full persisted history. Import conflicts show receiving and imported
values. Decisions and model consultations use existing Autobuilder controls.
Providers lists the live run's capability providers (`/autobuilder/capabilities`) and is the one view of a run that changes its
project: propose, test again, promote, withdraw and put back in use are posted to `/api/capabilities`, which hands exactly
these to the run; the run's kernel accepts or refuses them, and the page shows which.
The other views of a run never change a project. The remaining writes are three, all in Own decisions: a review appended beside a
decision (then carried out by Autobuilder, below), a finding handed to Autobuilder (which investigates it with its
model), and a nudge asking a Claude session for a recommendation.

Own decisions lists the decisions Autobuilder took on its own: the drafts it checked after each run (each
project's `meta/decisions.ndjson`) and what it did to its roadmap (`.claude-memory/decisions.ndjson`: tickets
created, changed, retracted). Open topics are walked one at a time, oldest first, each with a Claude session's
recommendation when one exists; the reviewed ones form the history, each opening to the decision in full (about,
decided, why, what it read, the recommendation) and, for an entry that carries out a review, the decision it carried
out. A decision is named by what Autobuilder did and its reference, its id and local time (`T1-GX#14,
2026-11-25_12-49-58`). A review only APPENDS (AGREE / DISAGREE / QUESTION with a reason) beside the entry, in
`decision-reviews.ndjson`.
Autobuilder follows a review appended here at once (T6-X): the server starts `ProposeCommand <project> --follow-reviews`
from the built jar (`-` for its own roadmap decisions), one at a time, never while a run is live or a finding is being
looked into; a waiting one starts by itself once the way is clear, and the panel "Your reviews carried out on the roadmap"
shows each pass -- click one to see the review it carried out, the decision it was about and the roadmap lines it wrote. DISAGREE on a ticket it created retracts it, QUESTION and AGREE are appended to the
ticket; what it wrote is shown under each review. A review of an archived copy is not followed. The same review is
written from a terminal with `scripts/review_decisions.py` (followed then at the next proposal or by hand).

A topic with no recommendation can be handed to a Claude session (M-H part 2): "Ask a Claude session to recommend"
appends the decision's id, its record and an optional note in your words to `process/reviews/nudges.ndjson`. A running
session watches that file (`scripts/nudges.py --wait`, started at each session's start by the project's SessionStart
hook); with none running, the next session reads what is waiting at its start. Beside the buttons the page says whether
a session is watching right now (the watcher's heartbeat, `~/.autobuilder/nudge-watch.json`). The session only writes a recommendation, which then appears beside the topic for you to confirm.

Export downloads the latest live snapshot. The original example implementation
is preserved in `dist/app.js` but is no longer loaded. Browser records from the
hosted site are not copied to this origin. Local changes are not published.

## Development workspace

Overview, Agent roles, Changes, Merge workbench, Decision history, Evaluations,
and Signals now describe Autobuilder itself. `meta.py` reads the parent repository's
Git history and working tree, agent/protocol source paths, an allowlist of design
and process review documents, and saved Surefire XML reports. Document reads use
`/api/documents/<encoded-path>` and reject paths outside the allowlist.

Changes include other sessions' uncommitted work. Commit-to-ticket links are extracted
from commit titles, not inferred provenance. Role-to-ticket suggestions match title
text. The merge view reports Git index conflicts and existing port review packets;
it does not generate or apply resolutions. Test reports can span invocations and
are not proof of the current checkout. Development signals are queue/working-tree
observations, not the loop's runtime signal strengths.

The separate Target run tab retains runtime monitoring. Development tabs work
without the Spring backend. No development changes are committed or published by
the Observatory, and reading evidence does not execute tests or call an LLM.

Validation: `python3 -m unittest discover -s observatory -p 'test_*.py'` and
`node --check observatory/dist/live.js`.
