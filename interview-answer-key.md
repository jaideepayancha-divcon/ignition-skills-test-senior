# SkillsTest interview: INTERVIEWER ANSWER KEY (do not share with candidate)

Setup: import `interview-tags.json` into the `[default]` tag provider (Tag Browser > Import > JSON), under the root.
Pump02 starts in HiHi alarm (1750 > 1600). Leave it unacknowledged for the first run, then acknowledge it to expose bug 3.

Views: `Page/Home` (flex layout, flex repeater of `Page/Embedded/TagCard` + control panel). Styling: `Interview/*` style classes and the project stylesheet (`interview-hover`, `interview-pulse`)..

| # | Where | Symptom | Fix |
|---|-------|---------|-----|
| 1 | Home > Body > FlexRepeater instance 3 | Pump 03 card shows blank/bad tag values | Instance key is `basepath`; must be `basePath` (view params are case-sensitive) |
| 2 | TagCard > SetpointRow > SetpointValue | Setpoint shows bad quality on every card | Indirect path `{base}Setpoint` is missing the `/` -> `{base}/Setpoint` |
| 3 | TagCard > custom.alarmCount script transform | After acknowledging the Pump02 alarm the card turns green though still active | `state=['ActiveUnacked']` only; use `['ActiveUnacked','ActiveAcked']` |
| 4 | TagCard > SpeedRow > Speed | Speed text is always bright green; alarm red never shows | Hard-coded `style.color: #00FF00` overrides the bound style class; remove it (use the Interview/ValueAlarm and Interview/ValueNormal style classes instead) |
| 5 | TagCard > Speed / Setpoint | Values show 1450.2345678 | Add numeric format transform (e.g. `0.0`) |
| 6 | Home > ControlPanel > PumpSelect | Changing the dropdown does not change Live speed; writes always go to Pump 01 | `props.value` binding is one-way; make it bidirectional |
| 7 | Home > WriteButton script | Script errors | `writeBlocking` takes lists: `writeBlocking([path],[sp])`; result is a list of QualityCode, so check `.isGood()` rather than concatenating to a string; use `system.perspective.print`/logger for errors |
| 8 | Home (design) | Discussion | Alarm script polls every 2 s per card via `now(2000)`; ask how to scale (tag binding on alarm-related tag properties, one shared query, session/view-level custom prop, gateway timer script) |

Bonus discussion: Entra SSO / security zones for the writes, change management for setpoint writes, style classes vs inline styles, `persistent` params, flex `basis/grow/shrink`.
