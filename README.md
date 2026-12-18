# Ignition Perspective Skills Test

A local Ignition 8.3 gateway (Docker) with a small Perspective project, **SkillsTest**, used to assess a senior developer's Perspective skills. The `Page/Home` view is deliberately broken in several places. The candidate finds and fixes the faults.

> **Draft / interview use only.** Nothing here is production logic. Any view or tool shared with or used by anyone other than its author must use Microsoft Entra ID SSO only, pass the Technology team security check and receive Technology team approval before wider use. All tag paths are placeholders; no customer data is included.

## What is being tested

| Area | Where it shows up |
|------|-------------------|
| Flex container layout (`basis` / `grow` / `shrink`, wrap) | `Page/Home` |
| Embedded views and view parameters | `Page/Embedded/TagCard` used via a Flex Repeater |
| Indirect tag binding | Speed, Setpoint, Mode and Live speed labels |
| Scripting | Alarm script transform; "Write Setpoint" button script |
| Alarm-driven colour | Badge and value colour switch via style classes bound to alarm state |
| Style classes and stylesheet | `Interview/*` style classes, project stylesheet |
| Bindings, transforms, debugging | Property, expression, map and script transforms |

## Repository layout

```
docker-compose.yml          Ignition 8.3 + PostgreSQL
.env.example                Copy to .env and set your own values (.env is git-ignored)
config/                     Gateway resource config (mounted into the container)
projects/SkillsTest/        The Perspective project under test
  com.inductiveautomation.perspective/
    views/Page/Home/                 Main test view (flex layout)
    views/Page/Embedded/TagCard/     Embedded equipment card
    views/Page/Embedded/Title/       Page title bar
    style-classes/Interview/         Style classes for the test views
    stylesheet/stylesheet.css        Hover and pulse animation classes
interview-answer-key.md     INTERVIEWER ONLY: list of planted faults and fixes
```

## Getting started

1. Copy `.env.example` to `.env` and set your own admin and database passwords. Never commit `.env` or paste credentials into chat or tickets.
2. Start the stack:
   ```
   docker compose up -d
   ```
3. Open the gateway at <http://localhost:9088> (container port 8088) and sign in with the admin credentials from `.env`.
4. The project mounts from `./projects`. If it doesn't appear, run a project scan from the gateway Config > Projects page.
5. Create the test tags in the `[default]` provider (memory tags):

   | Tag folder | Tags |
   |------------|------|
   | `Interview/Pump01`, `Pump02`, `Pump03` | `Speed` (Float8), `Setpoint` (Float8), `Mode` (Int4: 0 Off, 1 Auto, 2 Manual) |

   Give each `Speed` tag a HiHi alarm (above value 1600, manual acknowledge), and set Pump02's `Speed` above 1600 so it starts in alarm.
6. Launch the Perspective session for **SkillsTest** and open the **Home** page.

## Running the interview

1. Give the candidate the running session and Designer access to the **SkillsTest** project.
2. Ask them to review the Home page and make it work correctly:
   - All three pump cards show correct, readable values.
   - Alarm state is shown correctly, including after an alarm is acknowledged.
   - Selecting a pump and writing a setpoint works and reports success or failure sensibly.
3. Encourage them to explain their debugging approach (Designer property inspector, binding diagnostics, script console, gateway logs).
4. Use `interview-answer-key.md` to check their findings and for follow-up discussion, such as scaling the alarm polling, write security and change management.

**Do not share `interview-answer-key.md` with the candidate.** Remove it, or give the candidate a copy of the repository without it.

## Notes

- Perspective view and style-class resources are edited as files on disk. If the gateway reports a resource signature mismatch, re-save the resource in Designer.
- Setpoint writes are draft logic. In a real deployment they need review and testing by a qualified Divcon engineer under change management and appropriate security zone restrictions.
- Report suspected credential exposure or lost devices to the Technology team immediately.
