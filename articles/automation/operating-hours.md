---
id: kt:operating-hours
type: StandardObject
title: Operating Hours
aliases: [OperatingHours object, OperatingHours, Field Service operating hours, Scheduler operating hours]
domain: automation
summary: >-
  The OperatingHours object and its child TimeSlot records define the weekly windows when service territories,
  resources, accounts or work types are available, and are used by Field Service, Salesforce Scheduler and
  Workforce Engagement to decide when work can be scheduled.
release: "Winter '27"
status: current
broader: [kt:field-service, kt:salesforce-scheduler]
related: [kt:business-hours, kt:service-appointments, kt:service-territories]
relations:
  - {predicate: integratesWith, object: kt:holidays}
  - {predicate: consumedBy, object: kt:field-service-scheduling-policies}
  - {predicate: consumedBy, object: kt:enhanced-scheduling-and-optimization}
  - {predicate: consumedBy, object: kt:scheduling-console}
sources:
  - id: s1
    title: "Operating Hours Fields for Field Service"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=fs_oh_fields.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Guidelines for Creating Operating Hours for Field Service"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.fs_oh_considerations.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Set Up Operating Hours in Salesforce Scheduler"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.ls_set_up_oh.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "TimeSlot (Field Service Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/sforce_api_objects_timeslot.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s5
    title: "Work Rule Type: Service Appointment Visiting Hours"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.pfs_optimization_theory_work_rules_visiting_hours.htm&type=5
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Operating Hours

**Operating hours** are the availability calendar of Salesforce's scheduling products. An `OperatingHours` record is a named, time-zoned container, such as "Winter Hours" or "Peak Season Hours", and its child `TimeSlot` records describe the windows on each day of the week when work can happen.[^s1] The same pair of objects is shared by Field Service, Salesforce Scheduler and Workforce Engagement, which all read time slots to decide when an appointment may be booked or a resource dispatched.[^s4] Operating hours are distinct from **business hours**, which drive case escalation and entitlement clocks rather than appointment scheduling.

## How it works

An operating hours record carries a name, a time zone and a description.[^s1] Each time slot belongs to exactly one operating hours record through a required lookup, and stores a day of the week, a start time, an end time and a type.[^s4] The type is either Normal or Extended; Salesforce suggests using Extended to represent overtime shifts.[^s1] A day with a lunch break is modelled as two slots on the same day, for example a morning slot and an afternoon slot.[^s4] Slot names are generated from the day and times but can be edited.[^s1] The `TimeSlot` object has been in the API since version 38.0, and later releases added per-slot fields such as a maximum number of appointments and a work type group for Scheduler.[^s4]

In **Field Service**, operating hours are attached in four places, each answering a different question:[^s2]

- **Accounts** record when the customer can be visited; work orders inherit them in their Visiting Hours field.[^s2][^s5]
- **Service territories** set the default working hours for the resources who belong to them.[^s2]
- **Service territory members** get their own hours only when a resource works a different pattern from the territory; Salesforce advises not duplicating identical hours.[^s2]
- **Appointment booking** uses operating hours in Field Service Settings as default arrival windows, which entitlements can override per work order.[^s2]

In **Salesforce Scheduler**, operating hours describe when appointments can be booked.[^s3] They are required on service territories and optional on service territory members and work types: a member without its own hours inherits the territory's, and a work type without hours is treated as always available.[^s3] Account hours apply only when the scheduling policy enforces the account's visiting hours.[^s3]

## Limits and gotchas

- **Time zones are easy to misread.** For Field Service appointment booking, the operating hours time zone is ignored and slots are interpreted in the service territory's time zone.[^s2]
- **Visiting hours follow a setting.** Without Enhanced Scheduling and Optimization, visiting hours use the territory's time zone, falling back to GMT when the location has none.[^s5]
- **Enhanced scheduling can differ.** With Enhanced Scheduling and Optimization, a Field Service setting decides whether the operating hours record's own time zone is used instead.[^s5]
- **No built-in validation.** Time slots do not enforce rules such as non-overlapping windows, so teams that need them add their own validation logic.[^s4]
- **Visiting hours are a soft constraint for people.** The Service Appointment Visiting Hours work rule enforces customer hours for the scheduling engine, but a dispatcher who schedules outside them only sees a rule violation.[^s5]
- **Multiday work is excluded.** Multiday work does not support visiting hours.[^s5]

## When to use it (and when not)

Use operating hours whenever availability must be computed for appointments: crew shifts, branch opening times, advisor calendars or customer access windows.[^s2][^s3] Define hours at the territory level first and add member-level hours only for genuine exceptions, which keeps maintenance low.[^s2] For SLA clocks on cases, milestones or escalation rules, use business hours instead.

## Connections

Operating hours are a shared building block of **Field Service** and **Salesforce Scheduler** (broader), which both compute availability from them.[^s2][^s3] They **integrate with holidays**: holidays added to an operating hours record take precedence over its slots.[^s5] They are **consumed by Field Service scheduling policies** through work rules such as Service Appointment Visiting Hours, by **Enhanced Scheduling and Optimization**, and by the **scheduling console** dispatchers use.[^s5] They relate to **service appointments**, whose arrival windows and visiting hours come from these records, to **service territories**, which require them in Scheduler, and to **business hours**, the separate calendar used for service-level timing.[^s2][^s3]

## Sources

[^s1]: Salesforce Help, "Operating Hours Fields for Field Service". https://help.salesforce.com/s/articleView?id=fs_oh_fields.htm&language=en_US&type=5 (accessed 2026-12-11)
[^s2]: Salesforce Help, "Guidelines for Creating Operating Hours for Field Service". https://help.salesforce.com/s/articleView?id=sf.fs_oh_considerations.htm&amp=&type=5 (accessed 2026-12-11)
[^s3]: Salesforce Help, "Set Up Operating Hours in Salesforce Scheduler". https://help.salesforce.com/s/articleView?id=platform.ls_set_up_oh.htm&language=en_US&type=5 (accessed 2026-12-11)
[^s4]: Salesforce Developers, "TimeSlot", Field Service Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/sforce_api_objects_timeslot.htm (accessed 2026-12-11)
[^s5]: Salesforce Help, "Work Rule Type: Service Appointment Visiting Hours". https://help.salesforce.com/s/articleView?language=en_US&id=service.pfs_optimization_theory_work_rules_visiting_hours.htm&type=5 (accessed 2026-12-11)
