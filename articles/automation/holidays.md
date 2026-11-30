---
id: kt:holidays
type: StandardObject
title: Holidays
aliases: [Holiday object, Business Hours Holidays, support holidays, company holidays, Operating Hours Holidays]
domain: automation
summary: >-
  Setup records (the Holiday object) that mark dates or time windows when a team is closed; linked to business
  hours they suspend time-based service automation, and linked to operating hours they keep scheduling off closed days.
release: "Winter '27"
status: current
broader: [kt:business-hours]
related: [kt:action-plans, kt:salesforce-scheduler]
relations:
  - {predicate: partOf, object: kt:business-hours}
  - {predicate: integratesWith, object: kt:escalation-rules}
  - {predicate: integratesWith, object: kt:field-service}
  - {predicate: integratesWith, object: kt:operating-hours}
  - {predicate: consumedBy, object: kt:apex}
sources:
  - id: s1
    title: "Holiday (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_holiday.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Add Holidays to Operating Hours"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.fs_oh_holidays.htm&type=5
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "BusinessHours Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_businesshours.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Configure Business Hours, Working Days, and Roles"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/action-plans-in-financial-services-cloud/configure-business-hours-working-days-and-roles
    type: official-learning
    accessed: 2026-11-30
  - id: s5
    title: "Set Up Holidays in Salesforce Scheduler"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.ls_set_up_holiday.htm&type=5
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---

# Holidays

A holiday in Salesforce is a `Holiday` record describing a period when a team is not working, such as a public holiday, a company shutdown or an unplanned closure. On its own a holiday does nothing; it takes effect when it is linked to a calendar. Linked to **business hours**, it suspends those hours and the escalation rules that rely on them for as long as the holiday lasts.[^s1] Linked to **operating hours** in Field Service, it tells scheduling and optimization not to place work on that date.[^s2] The object has been in the API since version 15.0 and supports create, update, upsert, delete and query calls, so holidays can be loaded and maintained as data rather than typed in one by one.[^s1]

## How it works

Admins create holidays in Setup: search Quick Find for "holiday", open **Holidays** and click **New**, giving the holiday a name, a date and either the **All Day** option or a start and end time.[^s4] In the API, an all-day holiday stores its date in `ActivityDate`, a date that is always midnight UTC and should not be shifted for time zones; a partial-day holiday uses `StartTimeInMinutes` and `EndTimeInMinutes` instead.[^s1] Creating holidays needs the Manage Business Hours Holidays permission.[^s2]

Recurring holidays are modelled with calendar-style fields:[^s1]

- `IsRecurrence` switches recurrence on; it can be set on create but is read-only on update.[^s1]
- `RecurrenceType` picks the pattern (for example daily, weekly or every Nth month), refined by `RecurrenceInterval`, `RecurrenceInstance`, `RecurrenceDayOfMonth` and `RecurrenceMonthOfYear`.[^s1]
- `RecurrenceDayOfWeekMask` is a bitmask from Sunday = 1 to Saturday = 64, so Tuesday plus Thursday is 20.[^s1]
- `RecurrenceStartDate` must fall before `RecurrenceEndDateOnly`, which for multiday events is the day the final occurrence starts.[^s1]

A read-only `NextStartDate` (API 53.0+) returns the next date of a recurring holiday, but only where Field Service is enabled and the user has the Field Service Standard permission; it is not sortable.[^s1]

## Where holidays take effect

- **Business hours and escalation**: while an associated holiday is in effect, the business hours and the escalation rules tied to them are suspended, so case age does not accumulate.[^s1]
- **Apex**: `BusinessHours.isWithin` includes holidays when it decides whether a moment falls inside business hours, letting custom SLA code respect the same closures.[^s3]
- **Action Plans**: business hours let action plans skip nonworking hours, weekends and company holidays when they calculate task deadlines.[^s4]
- **Field Service**: holidays are added to an operating hours record through its Operating Hours Holidays related list.[^s2]
- **Salesforce Scheduler**: territory managers link holidays to service territories so customers cannot book appointments on closed days.[^s5]

## Limits and gotchas

- Action Plans ignore recurring holidays when skipping nonwork days, so Trailhead advises clearing **Recurring Holiday** and creating a dated holiday for each year instead.[^s4]
- In Field Service, holidays only affect scheduling when Enhanced Scheduling and Optimization is enabled both in Field Service Settings and on each service territory; otherwise they are just marked on the calendar.[^s2]
- Field Service scheduling and optimization consider only the first date of a recurring holiday; later occurrences show on the Gantt only after the first has passed.[^s2]
- The Operating Hours Holidays related list must be on the operating hours page layout, and a new holiday can take a few minutes to appear in the lookup.[^s2]
- In Scheduler, appointments already booked on a day that later becomes an unplanned holiday are not moved automatically and must be rescheduled.[^s5]
- Customer Portal users cannot access the object, but every internal user can read holidays through the API, even without View Setup and Configuration.[^s1]

## When to use it

Create holidays whenever a support or field team's real availability differs from its weekly pattern and that difference should change service-level clocks or scheduling. Prefer one dated record per occurrence when Action Plans or Field Service optimization depend on the holiday, because both treat recurrence conservatively.[^s2][^s4] Because the object is API-enabled, loading next year's calendar with a data tool and verifying it with `BusinessHours.isWithin` in a test is more reliable than manual entry.[^s1][^s3]

## Connections

Holidays are a part of **business hours**, which supply the weekly schedule while holidays carve exceptions out of it.[^s1] They therefore shape **escalation rules**, which pause during a linked holiday, and **Apex** code that calls the `BusinessHours` class.[^s1][^s3] **Action plans** read the same calendar to push task due dates past closures.[^s4] In **Field Service** they attach to **operating hours** to steer scheduling, and **Salesforce Scheduler** links them to service territories to block appointment booking.[^s2][^s5]

## Sources

[^s1]: Salesforce Developers, "Holiday", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_holiday.htm (accessed 2026-11-30)
[^s2]: Salesforce Help, "Add Holidays to Operating Hours". https://help.salesforce.com/s/articleView?language=en_US&id=service.fs_oh_holidays.htm&type=5 (accessed 2026-11-30)
[^s3]: Salesforce Developers, "BusinessHours Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_businesshours.htm (accessed 2026-11-30)
[^s4]: Trailhead, "Configure Business Hours, Working Days, and Roles". https://trailhead.salesforce.com/content/learn/modules/action-plans-in-financial-services-cloud/configure-business-hours-working-days-and-roles (accessed 2026-11-30)
[^s5]: Salesforce Help, "Set Up Holidays in Salesforce Scheduler". https://help.salesforce.com/s/articleView?language=en_US&id=platform.ls_set_up_holiday.htm&type=5 (accessed 2026-11-30)
