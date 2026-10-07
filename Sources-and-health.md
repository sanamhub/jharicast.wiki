Every source returns a value, the snapshot it came from, and a `SourceHealth`. A failure is a
health, not an exception, so one missing source never hides the others.

## Health

| Status | Means | What the rules do |
| --- | --- | --- |
| `Fresh` | Fetched, parsed, and changed within its expected cadence | use it |
| `Stale` | Unchanged for more than twice its cadence, or its own issue time is that old | use it; show the age |
| `Drifting` | Parsed, but with names or values the parser did not know: the source changed shape | depends on the source; DHM's maps give no value |
| `Failing` | Unreachable, refused, or not parseable | `Unknown` |
| `Disabled` | Turned off by configuration, or robots.txt disallows it | `Unknown` |

Show `result.Health` next to the verdict.

## Sources

| Source id | Class | What | Cadence |
| --- | --- | --- | --- |
| `dhm.warnings` | `DhmWarningMapSource` | DHM district warning levels, three dates per bulletin, read from its maps. See [[DHM warning maps]]. | 12 h |
| `dor.closures` | `DorClosureSource` | DoR road closures with start, estimated end and actual end | |
| `open-meteo.forecast.*` | `OpenMeteoClient` | ECMWF, GFS and ICON day maxima | per model run |
| `open-meteo.ensemble.*` | `OpenMeteoClient` | ECMWF ENS and GEFS members | per model run |
| `routing` | `OsrmRouteProvider` | road geometry | |

`DhmWarningsSource`, DHM's old JSON feed, is retired: it stopped updating on 2026-09-24 while DHM
kept issuing warnings. It sends no request and reports `Disabled`.

## Being polite

All live requests go through `PoliteHttpHandler`:

- a User-Agent with the project URL and a contact mailbox, or nothing is sent;
- robots.txt, read per host (a 404 means allowed; a 5xx or no answer means do not fetch);
- a minimum interval per host; set `HostOverrides["dhm.gov.np"]` and
  `HostOverrides["navigate.dor.gov.np"]` to 5 seconds;
- bounded retries, `Retry-After`, and a circuit breaker;
- `DisabledHosts` as a kill switch.

Jharicast never works around a block. If a site refuses, the fix is to ask its owner.

## Snapshots

Each source stores a snapshot when its content changes (`ISnapshotStore`; `FileSnapshotStore` for
local use). The latest snapshot's fetch time is when the content last changed, which is what
`Stale` is measured from. Personal data is removed before anything is hashed or stored.
