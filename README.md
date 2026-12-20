<p align="center">
  <img src="https://raw.githubusercontent.com/yieldhog/sycamore-ha/main/assets/brand/logo.png" alt="Sycamore School" width="320">
</p>

# Sycamore School — Home Assistant integration

[![hacs][hacs-badge]][hacs]
[![Release][release-badge]][release]
[![Downloads][downloads-badge]][release]
[![Validate][validate-badge]][validate]
![HA Version](https://img.shields.io/badge/Home%20Assistant-%3E%3D%202024.12-brightgreen)

A native Home Assistant integration for the [Sycamore School][sycamore] platform.
It pulls your children's **grades, homework, tests, missing work, attendance**, and the
school **lunch menu** into first-class Home Assistant entities — a device per student,
with sensors, a homework **calendar**, and a missing-work **to-do list**.

Everything is polled directly from Sycamore's official API and exposed locally in HA, so
you can build dashboards and automations ("Ava has a test tomorrow", "someone has
missing work") without any MQTT bridge or external service.

> **Unofficial.** This project is not affiliated with or endorsed by Sycamore Education.
> It uses the public [Sycamore School API][sycamore-api].

---

## Features

- **One device per student**, so entities group cleanly.
- **Per-class grade sensors** — letter grade as state, percent + `up`/`down`/`stable`
  trend as attributes (trend is computed live from the previous poll; no database).
- **Homework calendar** — every assignment on its due date, with `[TEST]`/`[QUIZ]`
  prefixes inferred from the title, ready for the calendar card and automations.
- **Missing-work to-do list** + a **Has missing work** binary sensor.
- **Test within 24 hours** binary sensor for "study tonight" automations.
- **Upcoming work** and **Missing work** count sensors.
- **Attendance** sensor (absences/tardies as your school reports them).
- **Today's lunch** sensor (optional, needs a School ID).
- **UI configuration** with automatic student discovery, a reauthentication flow, and
  options for poll interval and focus window.

## Installation

Requires Home Assistant **2024.12** or newer.

### HACS (recommended)

**Sycamore School** is in the default HACS store:

1. Open **HACS** in Home Assistant.
2. Search for **Sycamore School** and click **Download**.
3. Restart Home Assistant.

<details>
<summary>Not showing up yet? Add it as a custom repository</summary>

If the default-store listing hasn't reached your instance yet, you can add the
repo directly:

1. In HACS, open the three-dot menu → **Custom repositories**.
2. Add `https://github.com/yieldhog/sycamore-ha` with category **Integration**.
3. Install **Sycamore School**, then restart Home Assistant.

</details>

### Manual

Copy `custom_components/sycamore` into your Home Assistant `config/custom_components/`
directory and restart.

## Configuration

Add the integration under **Settings → Devices & Services → Add Integration → Sycamore
School**. You'll be asked for:

| Field | Required | Notes |
| --- | --- | --- |
| **Access token** | Yes | Create one in Sycamore under **My Organizer → Applications**. |
| **Family ID** | No | When provided, students are **discovered automatically** and you just pick which to add. Find it in your family portal. Needs the token's **Families** scope — if discovery fails, leave this blank and add students manually (per-student data uses different endpoints that don't need that scope). |
| **School ID** | No | Only needed to enable the **Today's lunch** sensor. |

If you leave Family ID blank, you can add students by hand (Student ID + display name).

**Options** (gear icon on the integration):

- **Update interval** — how often to poll Sycamore, in minutes (minimum 60, default 60). Sycamore data changes at most daily, so there's no benefit to polling more often.
- **Focus window** — how many days ahead to look, `1`–`31`, **default 7**. This is the
  "next N days" horizon: the *Upcoming work* sensor reports the assignments due within
  this window (its count is the state; the assignments are listed in its attributes).
  Set it to `14` for a two-week view, and so on.
- **Attendance**, **Lunch**, **Discipline**, **School events**, and **School news**
  toggles — each gates its own endpoint, so turning one off stops the coordinator polling
  it and removes its entities. Discipline is **off by default** (niche and sensitive);
  School events needs a School ID and adds a *School events* calendar + *Next school
  event* sensor; School news needs a School ID and adds a *Latest news* sensor (some
  schools publish news but not events).
- **Event time** — leave blank for all-day homework/test events (default), or set an hour
  (e.g. `08:00`) to make them timed at that time on the due date, in both the built-in
  calendars and any synced calendar. For a reminder at a fixed time the day before, set
  your Google calendar's default notification to the matching offset (an 8:00 due-time
  with a 3:00 PM prior-day reminder is "17 hours before").

Every other sensor can be enabled or disabled individually from its own entity settings
in Home Assistant.

## Entities

Per student (device):

| Entity | Platform | State |
| --- | --- | --- |
| `<Class>` | sensor | Letter grade; attrs: `percent`, `trend`, `updated` |
| `<Class> percent` | sensor | Numeric grade `%` (`measurement` state class → long-term history/graphs) |
| Grade average | sensor | Mean of the class percents (`measurement` → long-term history) |
| Lowest class | sensor | Subject with the lowest current %; `percent`/`letter`/`trend` as attributes |
| Next assignment | sensor | Due date of the soonest assignment (`timestamp`); title/subject/kind as attributes |
| Next test | sensor | Due date of the soonest test/quiz (`timestamp`); title/subject/kind as attributes |
| Missing work | sensor | Count of missing assignments |
| Upcoming work | sensor | Count of assignments due within the focus window (next 7 days by default); `assignments` attr lists them by class with an `is_test`/`kind` flag |
| Upcoming tests | sensor | Count of tests/quizzes due within the focus window; `tests` attr lists them by class (title, subject, due, kind) |
| Attendance events | sensor | Count of attendance records |
| Discipline events | sensor | Count of discipline-log records (`records` attr); **off by default** — enable in options |
| Grade level | sensor | The student's grade (e.g. `7th`); diagnostic |
| Homeroom teacher | sensor | Homeroom teacher name; diagnostic |
| Has missing work | binary_sensor | `on` when anything is missing |
| Test within 24 hours | binary_sensor | `on` when a test/quiz is due within a day |
| Homework | calendar | Assignments and tests by due date |
| Missing work | todo | Read-only checklist of missing assignments |

School-level (only with a School ID):

| Entity | Platform | State |
| --- | --- | --- |
| Today's lunch | sensor | Today's meal names; `meals` attr = today's items, `menu` attr = the full pulled week (dates + meals) |
| Lunch | calendar | The pulled cafeteria menu, one all-day event per day (meal names as summary, full details in the description) |
| School events | calendar | The school calendar — all-day and timed events (title, start/end) |
| Next school event | sensor | Start time of the next school event (`timestamp`); title/all-day as attributes |
| Latest news | sensor | Most recent school news headline; `items` attr = recent announcements (title + published time), `count`/`latest_published` too |

The device for each student also shows their **grade level** as the device model, pulled
from the student profile (no toggle — it's fetched with the rest and degrades quietly if
your token can't read it).

### Integration health (a "Sycamore" service device)

| Entity | Platform | State |
| --- | --- | --- |
| Last updated | sensor | Timestamp of the last **successful** poll (diagnostic) |
| Status | binary_sensor | `problem` — **on** when the last refresh failed; `error` attribute has the reason. A `degraded` attribute lists any single section that errored but was tolerated (diagnostic) |

Both stay **available even during a failure**, so you can automate on them (e.g. notify
if *Status* is on, or if *Last updated* is more than a few hours old).

> **Troubleshooting empty data.** If a section (say homework) is unexpectedly empty
> while *Status* is still green, check the Status sensor's **`degraded`** attribute —
> it names any endpoint that erred this refresh (e.g. `homework (Ava): HTTP 500`).
> Empty there means it's genuinely "no data yet" (off-season), not a failure.

> **`Unknown` is not "broken".** Between terms (or before any data posts) sensors like
> *Grade average* and *Next test* read `Unknown` — they're alive, there's just no value
> yet. That's different from `Unavailable` (which only happens on a real error). If you
> ever want to be sure, check the **Status** sensor: green there means the integration is
> fine and the `Unknown`s just mean "no school data right now."

## Example dashboard cards

Two cards built only from Home Assistant's own cards: no custom cards or HACS
frontend add-ons. The screenshots use **made-up sample data** (students "Ava" and
"Leo"), rendered by this integration in a live Home Assistant instance.

Both need Home Assistant 2024.12 or newer (the heading card and its badges). Add a
**Manual** card to a dashboard and paste the YAML. Then replace `ava` (and `leo`)
with your child's entity prefix, which is their name as it appears in entity IDs
(`sensor.<name>_grade_average`). The school-level entities (`sensor.school_…`,
`calendar.school_events`) need a School ID. Pieces whose entities don't exist simply
stay hidden.

### Student card

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yieldhog/sycamore-ha/main/assets/dashboard/student-dark.png">
    <img src="https://raw.githubusercontent.com/yieldhog/sycamore-ha/main/assets/dashboard/student-light.png" alt="Sycamore student card with sample data: badges for grade level, a test tomorrow and missing work; tiles for grade average, tests this week and missing count; a grades table with colored bars, letter grades and trend arrows; the next test; and the missing assignment" width="420">
  </picture>
</p>

One per child. It shows:

- **Badges:** the grade level, plus *Test tomorrow* and *Missing work*, which appear only when they apply.
- **Tiles:** the grade average, tests this week and the missing count.
- **Grades table:** every class with a bar colored by grade (A green, B blue, C orange, below that red), the letter and percent, and a ▲/▼ trend since the last poll. Classes are found automatically from the student's device, so new classes appear on their own.
- **Next up:** the next test, and the next assignment if it's a different item.
- **Missing work:** each missing assignment with its subject and due date. The section is hidden when nothing is missing.

```yaml
type: vertical-stack
cards:
  # Name, grade level and "needs attention" chips (each hides when clear).
  - type: heading
    heading: Ava
    icon: mdi:account-school
    badges:
      - type: entity
        entity: sensor.ava_grade_level
        icon: mdi:school
      - type: entity
        entity: binary_sensor.ava_test_within_24_hours
        name: Test tomorrow
        state_content: name
        color: orange
        visibility:
          - condition: state
            entity: binary_sensor.ava_test_within_24_hours
            state: "on"
      - type: entity
        entity: binary_sensor.ava_has_missing_work
        name: Missing work
        state_content: name
        color: red
        visibility:
          - condition: state
            entity: binary_sensor.ava_has_missing_work
            state: "on"

  - type: grid
    columns: 3
    square: false
    cards:
      - type: tile
        entity: sensor.ava_grade_average
        name: Average
        icon: mdi:chart-line
        color: green
        vertical: true
      - type: tile
        entity: sensor.ava_upcoming_tests
        name: Tests this week
        icon: mdi:clipboard-text-clock
        color: orange
        vertical: true
      - type: tile
        entity: sensor.ava_missing_work
        name: Missing
        icon: mdi:alert-circle-outline
        color: red
        vertical: true

  # Report card: every class sensor on Ava's device, found automatically.
  - type: markdown
    content: |
      {% set device = device_id('sensor.ava_grade_average') %}
      {% set prefix = device_attr(device, 'name') ~ ' ' %}
      {% set classes = expand(device_entities(device))
         | selectattr('domain', 'eq', 'sensor')
         | selectattr('attributes.subject', 'defined')
         | selectattr('attributes.percent', 'defined')
         | rejectattr('attributes.letter', 'defined')
         | rejectattr('state', 'in', ['unknown', 'unavailable'])
         | sort(attribute='name') | list %}
      #### Grades

      | | | | |
      |:--|:--|--:|:-:|
      {% for c in classes -%}
      {% set p = c.attributes.percent | float(0) -%}
      {% set color = '#43a047' if p >= 90 else '#1e88e5' if p >= 80 else '#fb8c00' if p >= 70 else '#e53935' -%}
      {% set trend = c.attributes.trend -%}
      | {{ c.name | replace(prefix, '') }} | <font color="{{ color }}">{{ '█' * (((p - 50) / 50 * 12) | round(0, 'ceil') | int if p > 50 else 1) }}</font> | **{{ c.state }}** {{ p | round(1) }}% | {{ '<font color="#43a047">▲</font>' if trend == 'up' else '<font color="#e53935">▼</font>' if trend == 'down' else '·' }} |
      {% endfor %}

  # What's due next, in plain words.
  - type: markdown
    content: |
      {%- macro due(entity) -%}
      {%- set t = states(entity) -%}
      {%- if t not in ['unknown', 'unavailable'] -%}
      {%- set days = ((as_datetime(t) | as_local).date() - now().date()).days -%}
      {{ 'today' if days == 0 else 'tomorrow' if days == 1 else (as_datetime(t) | as_local).strftime('%A') }}
      {%- endif -%}
      {%- endmacro -%}
      {% set test = 'sensor.ava_next_test' %}
      {% set work = 'sensor.ava_next_assignment' %}
      {% if states(test) not in ['unknown', 'unavailable'] %}
      📝 **{{ state_attr(test, 'title') }}** · {{ state_attr(test, 'subject') }} — {{ due(test) }}
      {% endif %}
      {% if states(work) not in ['unknown', 'unavailable'] and state_attr(work, 'title') != state_attr(test, 'title') %}
      📚 **{{ state_attr(work, 'title') }}** · {{ state_attr(work, 'subject') }} — {{ due(work) }}
      {% endif %}

  # Missing assignments (hidden when there are none).
  - type: conditional
    conditions:
      - condition: numeric_state
        entity: sensor.ava_missing_work
        above: 0
    card:
      type: markdown
      content: |
        #### <font color="#e53935">Missing work</font>
        {% for m in state_attr('sensor.ava_missing_work', 'items') or [] -%}
        ⚠️ **{{ m.title }}** · {{ m.subject }}{% if m.due %} <font color="gray">due {{ as_datetime(m.due).strftime('%a %b %-d') }}</font>{% endif %}<br>
        {% endfor %}
```

### Upcoming schedule card

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yieldhog/sycamore-ha/main/assets/dashboard/schedule-dark.png">
    <img src="https://raw.githubusercontent.com/yieldhog/sycamore-ha/main/assets/dashboard/schedule-light.png" alt="Sycamore upcoming schedule card with sample data: today's lunch and lunch balance badges, a day-by-day agenda of each child's homework, tests and quizzes plus lunch, and the school calendar in list view" width="420">
  </picture>
</p>

One for the whole family:

- **Badges:** today's lunch and the lunch account balance.
- **Day-by-day agenda:** for the next 7 days, every child's work (📝 test, ✏️ quiz, 📚 homework), the next school event and the lunch menu. Days with nothing on them are skipped.
- **School calendar:** a list of the week's school events.

To add or remove children, edit the `kids` list at the top of the agenda template.

```yaml
type: vertical-stack
cards:
  - type: heading
    heading: This week
    icon: mdi:calendar-week
    badges:
      - type: entity
        entity: sensor.school_today_s_lunch
        icon: mdi:food-apple
        visibility:
          - condition: state
            entity: sensor.school_today_s_lunch
            state_not: unavailable
      - type: entity
        entity: sensor.school_lunch_balance
        icon: mdi:wallet
        visibility:
          - condition: numeric_state
            entity: sensor.school_lunch_balance
            above: -1000

  # Day-by-day agenda: every child's homework and tests, plus lunch.
  # List each child's entity prefix (their name as it appears in entity IDs).
  - type: markdown
    content: |
      {%- set kids = ['ava', 'leo'] -%}
      {%- set menu = state_attr('sensor.school_today_s_lunch', 'menu') or [] -%}
      {%- set nxt = 'sensor.school_next_event' -%}
      {%- set ns = namespace(out='') -%}
      {%- for offset in range(7) -%}
        {%- set day = (now() + timedelta(days=offset)).date() -%}
        {%- set iso = day.isoformat() -%}
        {%- set ns.lines = [] -%}
        {%- for kid in kids -%}
          {%- for a in state_attr('sensor.' ~ kid ~ '_upcoming_work', 'assignments') or [] if a.due == iso -%}
            {%- set icon = '📝' if a.kind == 'Test' else '✏️' if a.is_test else '📚' -%}
            {%- set ns.lines = ns.lines + [icon ~ ' **' ~ kid | title ~ '** · ' ~ a.title ~ ' <font color="gray">' ~ a.subject ~ '</font>'] -%}
          {%- endfor -%}
        {%- endfor -%}
        {%- if states(nxt) not in ['unknown', 'unavailable'] and (as_datetime(states(nxt)) | as_local).date() == day -%}
          {%- set ns.lines = ns.lines + ['🎉 **' ~ state_attr(nxt, 'title') ~ '**'] -%}
        {%- endif -%}
        {%- for m in menu if m.date == iso -%}
          {%- set ns.lines = ns.lines + ['🍽️ ' ~ m.meals | map(attribute='name') | join(', ')] -%}
        {%- endfor -%}
        {%- if ns.lines -%}
          {%- set label = 'Today' if offset == 0 else 'Tomorrow' if offset == 1 else day.strftime('%A') -%}
          {%- set ns.out = ns.out ~ '##### ' ~ label ~ ' <font color="gray">' ~ day.strftime('%b %-d') ~ '</font>\n' ~ ns.lines | join('<br>') ~ '\n\n' -%}
        {%- endif -%}
      {%- endfor -%}
      {{ ns.out if ns.out else 'Nothing due this week. 🎉' }}

  # The school's own calendar (concerts, early dismissals, conferences).
  - type: calendar
    title: School calendar
    initial_view: listWeek
    entities:
      - calendar.school_events
```

## Automation examples

Notify when a test is due within a day:

```yaml
automation:
  - alias: Test tomorrow
    trigger:
      - platform: state
        entity_id: binary_sensor.ava_test_within_24_hours
        to: "on"
    action:
      - service: notify.family
        data:
          message: >-
            {{ state_attr('binary_sensor.ava_test_within_24_hours', 'tests')
               | map(attribute='title') | join(', ') }} — test coming up!
```

Nudge in the evening if there's missing work:

```yaml
automation:
  - alias: Missing work reminder
    trigger:
      - platform: time
        at: "18:00:00"
    condition:
      - condition: state
        entity_id: binary_sensor.ava_has_missing_work
        state: "on"
    action:
      - service: notify.family
        data:
          message: >-
            Ava has {{ states('sensor.ava_missing_work') }} missing assignment(s).
```

## Sync assignments to a calendar

The integration can mirror upcoming assignments, tests, and quizzes into a writable
calendar — e.g. a Google calendar you've added to Home Assistant. It only manages
events it created (each tagged with `[sycamore-sync:<student>:<hash>]` in the
description), so your own events are never touched: new work is **added**, and if an
item's due date changes or it's cancelled the stale event is **removed**. Because the
tag carries the student, **two children can safely share one calendar** — syncing one
never disturbs the other's events.

**Nothing syncs until you set it up** — you choose the calendars. The integration
never creates calendars; the writable `calendar.*` entities come from *your* Google
(or Local Calendar, CalDAV, …) integration.

### Per-child mapping (recommended)

You choose this per child in **two** places:

- **At setup** — the **Calendars** step (right after you pick your kids) shows a
  calendar picker per child. Leave it blank to create a **dedicated** Sycamore
  calendar for that child (the default), or pick an **existing** calendar to sync
  their work into instead. Choosing one skips the dedicated calendar for that
  child and turns on auto-sync.
- **Anytime after** — the same per-child picker lives in **Configure → Options**.

Point a child at a calendar to sync them; **leave it blank** to keep their own
dedicated calendar. With a calendar chosen you can either:

- keep **"Auto-sync calendars after each refresh"** on and it stays updated
  automatically after every poll — no automation needed; or
- turn auto-sync off and call the service yourself (below) when you want.

Different kids can go to different calendars, or several can share one. Syncing
only ever manages events it created (tagged `[sycamore-sync:…]`), so your own
events on the target calendar are never touched.

### The `sycamore.sync_calendar` service (manual / power use)

| Field | Required | Default | Notes |
| --- | --- | --- | --- |
| `target_calendar` | No | — | Overrides the per-child mapping for the run. If omitted, each child's mapped calendar is used. |
| `student` | No | all | Limit to specific children (by name or id). |
| `days` | No | 14 | How many days ahead to sync. |
| `prefix_student_name` | No | `true` | Prefix each event with the student's name. |

```yaml
# Only needed if you leave auto-sync off. Uses each child's mapped calendar:
automation:
  - alias: Sync school work
    trigger:
      - platform: time_pattern
        hours: "/6"
    action:
      - service: sycamore.sync_calendar
        data:
          days: 14
```

Deletion works on any calendar that supports it (Google does); on calendars without
delete support, new events are still added but stale ones are logged instead of
removed.

## Roadmap

Additional Sycamore endpoints that could become entities: per-assignment scores
(`Assignment_Grades`), GPA/statistics, and the discipline log, plus a full lunch-menu
calendar.

See [`ROADMAP.md`](ROADMAP.md) for the full, prioritized list.

[sycamore]: https://sycamoreleaf.com/products/sycamore-school/
[sycamore-api]: https://github.com/SycamoreEducation/SycamoreSchoolAPI
[dash]: https://github.com/yieldhog/sycamore-dash
[hacs]: https://hacs.xyz
[hacs-badge]: https://img.shields.io/badge/HACS-Default-41BDF5.svg
[release]: https://github.com/yieldhog/sycamore-ha/releases
[release-badge]: https://img.shields.io/github/release/yieldhog/sycamore-ha.svg
[downloads-badge]: https://img.shields.io/github/downloads/yieldhog/sycamore-ha/total?label=downloads&color=41BDF5
[validate]: https://github.com/yieldhog/sycamore-ha/actions/workflows/validate.yml
[validate-badge]: https://github.com/yieldhog/sycamore-ha/actions/workflows/validate.yml/badge.svg
