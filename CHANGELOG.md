# Changelog

django-tracepanel installs `tracepanel[django]`, any patch of its own minor
version. What changes in each version is in
[tracepanel's changelog](https://github.com/tracepanel/tracepanel-python/blob/main/CHANGELOG.md).

## 0.18.0 (2026-12-10)

Needs `tracepanel` 0.18.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.18, with `tracepanel-agent` 0.18.0: MCP
  calls the app, checks it against budgets and a baseline, and writes before
  and after reports for a PR.

## 0.17.0 (2026-11-20)

Needs `tracepanel` 0.17.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.17, with `tracepanel-agent` 0.17.0: a
  trace's DB tab shows share bars, totals and N+1 fixes, and an N+1's time
  is its time on the clock everywhere.

## 0.16.0 (2026-11-10)

Needs `tracepanel` 0.16.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.16, with `tracepanel-agent` 0.16.0: a
  call no trace answered has no "not traced" label, and a flame graph keeps
  its zoom while the chain reloads.

## 0.15.0 (2026-11-06)

Needs `tracepanel` 0.15.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.15, with `tracepanel-agent` 0.15.0: the
  panel is one list, the open record's call tree with the row picked and its
  details beside it. Slow is by what a trace is.

## 0.14.0 (2026-11-04)

Needs `tracepanel` 0.14.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.14, with `tracepanel-agent` 0.14.0. A
  trace's time is split one way in the time strip, the Profile tab, the
  panel's card and the MCP server, the shares add up to the total as it is
  written, Database is the time in queries, and a profile's sampler no
  longer hands missed ticks to the wrong function.

## 0.13.1 (2026-11-03)

Needs `tracepanel` 0.13.1 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.13.1, with `tracepanel-agent` 0.13.1.
  The panel's rows, pill and hover card show the same requests and the
  same numbers, never a partial sum or a time that goes down, a call's
  status stays whole in a narrow dock, and a call with no answer keeps
  its row.

## 0.13.0 (2026-11-03)

Needs `tracepanel` 0.13.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.13, with `tracepanel-agent` 0.13.0.
  The call tree shows the apps a view called as soon as their traces
  are stored, a call to a host that sends no traces says "not traced",
  every body copies, and a test that overrides a Django setting no
  longer sees the old value now and then.

## 0.12.0 (2026-11-02)

Needs `tracepanel` 0.12.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.12, with `tracepanel-agent` 0.12.0.
  EXPLAIN takes `WITH … SELECT` and refuses a query that changes data,
  ANALYZE is rolled back and shows its plan again, and the panel says what
  is still loading, what failed and what got no answer.

## 0.11.0 (2026-11-02)

Needs `tracepanel` 0.11.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.11, with `tracepanel-agent` 0.11.0. A
  profile shows only your code with the waits under the function that
  waited, an async task's own code shows in every run, and the call tree's
  time strip counts waiting apart from your code.

## 0.10.0 (2026-10-31)

Needs `tracepanel` 0.10.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.10, with `tracepanel-agent` 0.10.0.
  python-devtools' `debug()` calls are dumps in the call tree, slow-query and
  long-transaction limits can be set per database, `tracepanel.profile()`
  profiles the rest of a trace from code and the Profile tab says why a trace
  was profiled, and secrets are masked by one word-by-word rule.

## 0.9.0 (2026-10-30)

Needs `tracepanel` 0.9.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.9, with `tracepanel-agent` 0.9.0. Apollo
  Router's calls to its subgraphs link their traces over OTLP, a span from
  OpenTelemetry shows what came over OTLP and why, a project's agent takes
  OTLP on its own port (`TRACEPANEL_OTLP`), and queries are named and
  grouped without their comments.

## 0.8.0 (2026-10-29)

Needs `tracepanel` 0.8.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.8, with `tracepanel-agent` 0.8.0. A
  shared snapshot holds the request's whole chain of calls, the chain's
  Profile tab has the memory its traces counted, and the MCP tool
  `get_profile` reads the profiles of the traces down a trace's calls too.

## 0.7.0 (2026-10-29)

Needs `tracepanel` 0.7.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.7, with `tracepanel-agent` 0.7.0. A
  request is shown across the apps it went through: a frontend's call, the
  Django view behind it and its queries are one tree. The DB, HTTP calls,
  Logs, Issues and Profile tabs cover the whole chain. EXPLAIN of a query
  runs in the app that recorded it, from any console, and a Django console
  sends another app's query to the agent instead of running it on its own
  database.

## 0.6.0 (2026-10-28)

Needs `tracepanel` 0.6.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.6, with `tracepanel-agent` 0.6.0. Its MCP
  server reads profiles: `get_profile` gives a profiled request's CPU or
  memory profile as text, `get_trace` says when a trace was profiled, and
  `compare_traces` shows how the profile changed, so an AI coding agent can
  profile a view, fix the code and check the result without the console. A
  query on a schema-qualified table (`FROM "public"."book"`) is named by the
  table alone, `SELECT book`. A long source path in a query's details wraps
  instead of making the details pane scroll sideways.

## 0.5.4 (2026-10-26)

### Changed

- The README opens with the 40-second demo video: Swagger UI's Try it out
  with the panel docked under it.
- The README's panel screenshots show Swagger UI in its light theme, the dark
  panel docked under it.

## 0.5.3 (2026-10-26)

### Changed

- The README's panel screenshots show Swagger UI's endpoints beside the panel:
  the request run with Try it out, its response, and the same request's call
  tree and issues.

## 0.5.2 (2026-10-26)

### Changed

- The README shows the console in its default dark theme.

## 0.5.1 (2026-10-26)

### Changed

- The README lists what django-tracepanel works with near the top, from the
  Python and Django versions to the databases, APIs and task queues, and its
  screenshots show the current panel and console.

## 0.5.0 (2026-10-26)

Needs `tracepanel` 0.5.0 (installed with it).

### Changed

- Installs `tracepanel[django]` 0.5, with `tracepanel-agent` 0.5.0. For a
  Django project it brings a pytest plugin that fails a test on an N+1 or
  duplicate queries, `migrate` with a span per migration and operation and
  the ones that lock a table marked, file storages and `collectstatic`,
  signals with their sender and each receiver's line, and the template line
  of a query a template made. It adds Graphene, Huey, django-q2, Taskiq,
  Channels workers, SQL Server, AWS and the OpenAI and Anthropic SDKs.
  Responses keep their body, template spans their context, and the App tab
  shows the settings, system checks and unapplied migrations.
- A profile counts memory only when asked for. It slowed the whole process
  down while a trace was profiled.

## 0.4.1 (2026-10-21)

### Changed

- Installs `tracepanel[django]` 0.4.1 or a later patch, with
  `tracepanel-agent` 0.4.1: a sync view's profile under an ASGI server shows
  the view, not the event loop waiting; a Celery task's arguments read the
  same while queued and running; a forked worker (RQ, Celery's prefork pool,
  gunicorn's preload) no longer hangs on a lock its parent held; and each
  log record in the console carries its date.

## 0.4.0 (2026-10-21)

### Changed

- Installs `tracepanel[django]` 0.4, with `tracepanel-agent` 0.4.0: the
  panel's Request and Profile tabs, a form's POST that redirected listed
  before the page it led to, the place in the app that made a library's
  query, Celery, RQ, Dramatiq and Django Tasks in flight on the console's
  Tasks page, and logs by level, with their exceptions as frames.

## 0.3.2 (2026-10-17)

### Changed

- Installs any `tracepanel[django]` 0.3 from 0.3.2 on, rather than exactly
  its own version. tracepanel's patches now reach a Django project without a
  django-tracepanel release. 0.3.2 fixes a SQLAlchemy `AUTOCOMMIT`
  connection shown as a transaction.

## 0.3.1 (2026-10-16)

### Changed

- Installs `tracepanel[django]==0.3.1`, with `tracepanel-agent` 0.3.1: the
  console's script is a fifth smaller, and the source around an error's
  frame is highlighted in more languages.

## 0.3.0 (2026-10-15)

### Changed

- Installs `tracepanel[django]==0.3.0`, with `tracepanel-agent` 0.3.0: the
  console finds logs by the spans they were written in, runs EXPLAIN for a
  query, follows calls to another project's app to its trace, and limits
  how much one trace keeps.

## 0.2.0 (2026-10-14)

### Changed

- Installs `tracepanel[django]==0.2.0`, with `tracepanel-agent` 0.2.0: the
  console's Pages section lists what users do in the browser, which an SPA's
  dev server sends through the app's console, and apps in many more
  languages and frameworks are labelled. The console takes such writes from
  this machine only, or from `INTERNAL_IPS`.

## 0.1.1 (2026-10-13)

### Changed

- Installs `tracepanel[django]==0.1.1`, with `tracepanel-agent` 0.1.1: the
  console's Services map fits the width it has, and the Share dialog and the
  Issues page describe what they do now.

## 0.1.0 (2026-10-13)

### Changed

- Installs `tracepanel[django]==0.1.0`, with `tracepanel-agent` 0.1.0:
  MongoDB queries with their N+1 and duplicates, slow datastore and gRPC calls
  with each system's hints, returned rows counted for every database driver,
  blocking calls in async views, and a trace shared as one HTML file. The
  agent starts a new store: traces kept by an earlier one aren't carried over.
- The documentation is at
  [tracepanel.dev/docs/django](https://tracepanel.dev/docs/django), next to
  the rest of Tracepanel's. This repository keeps the README.

## 0.0.1a2 (2026-10-12)

### Changed

- Installs `tracepanel[django]==0.0.1a2`: SQL from database drivers used
  without the ORM, outgoing HTTP calls, Redis commands, and Django's cache with
  its Redis commands inside, each with its issues.

## 0.0.1a1 (2026-10-12)

### Added

- The first release: `pip install django-tracepanel` installs
  `tracepanel[django]==0.0.1a1`.
