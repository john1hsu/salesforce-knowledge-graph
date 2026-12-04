---
id: kt:salesforce-maps
type: Product
title: Salesforce Maps
aliases: [Salesforce Maps Advanced, Maps Live Tracking, Salesforce Maps Territory Planning]
domain: clouds-and-products
summary: >-
  Salesforce's location-intelligence add-on, installed as a managed package, that plots Salesforce records as map
  layers and adds territory planning, route and schedule optimization, and (as an add-on) live tracking of vehicles and assets.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:geolocation-fields, kt:field-service, kt:enterprise-territory-management, kt:queueable-apex, kt:future-methods]
relations:
  - {predicate: dependsOn, object: kt:permission-set-licenses}
  - {predicate: dependsOn, object: kt:geolocation-fields}
  - {predicate: queriedWith, object: kt:apex}
  - {predicate: dependsOn, object: kt:apex-callouts}
  - {predicate: integratesWith, object: kt:lead-conversion}
sources:
  - id: s1
    title: "Get to Know Salesforce Maps — Salesforce Maps Basics"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-maps-basics/get-to-know-salesforce-maps
    type: official-learning
    accessed: 2026-12-04
  - id: s2
    title: "Explore Mapping Solutions for Teams — Salesforce Maps Basics"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-maps-basics/explore-mapping-solutions-for-teams
    type: official-learning
    accessed: 2026-12-04
  - id: s3
    title: "Get Started with Salesforce Maps Permissions"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/configuring-your-salesforce-maps-environment/getting-started-with-salesforce-maps-permissions
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "Explore Salesforce Maps on Desktop"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-maps-user-experience/explore-salesforce-maps-on-desktop
    type: official-learning
    accessed: 2026-12-04
  - id: s5
    title: "Get the Geographical Coordinates of Addresses in Batch — Salesforce Maps Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/sales/maps-dev-guide/guide/maps-apex-batchgeocode.html
    type: official-docs
    accessed: 2026-12-04
  - id: s6
    title: "Overview — Salesforce Maps Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/sales/maps-dev-guide/guide/maps-overview.html
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# Salesforce Maps

**Salesforce Maps** is Salesforce's location-intelligence application. It runs on the Salesforce platform and works across clouds, and it groups its capabilities into four areas: visualizing data on a map, planning territories, tracking live locations, and optimizing routes and schedules.[^s1] Field sales reps use it to decide whom to visit and in what order. Service teams use it to find the closest technician and to reassign calls by GPS position.[^s2]

## How it works

Users open Maps from its tab or the App Launcher, provided they hold a Salesforce Maps license.[^s4] The left panel has four tabs: Layers, Routes, Schedule and List. A **marker layer** plots records that match a saved query, for example open opportunities by stage. From a marker's tooltip, a rep can log a call, add a note or edit fields without leaving the map.[^s1][^s4] Layers are stored in three folder levels. Personal folders are private. User folders follow the role hierarchy, so managers can build layers for their reps. Corporate folders are shared with every Maps user unless folder permissions restrict them.[^s3]

The map toolbar offers ESRI and Google basemaps, weather and real-time traffic overlays, and Google Street View. Users can draw polygons, circles and rectangles to select records, and point-of-interest search covers places, plotted records and Salesforce data.[^s4] For prospecting, reps can search Google or a business-data layer and turn results into leads with **Click2Create** buttons.[^s1][^s2]

**Routes and schedules** are different objects of work:[^s4]

- A schedule syncs to the Salesforce calendar and creates events. A route does not create events.[^s4]
- Schedule appointments need start and end times. Times on route stops are optional.[^s4]
- Schedules optimize up to one week of appointments at a time. Routes optimize up to one day.[^s4]

**Salesforce Maps Advanced** adds constraint-based route optimization. It plans visits up to four months ahead and applies rules such as visit cadence, time windows and priority. It keeps fixed appointments in place and reschedules missed visits.[^s1] **Territory Planning** draws and balances territories by accounts, opportunities or workload per rep. It can be bought standalone or with Maps.[^s1][^s2] **Live Tracking** is a separate add-on. It records the real-time location of vehicles, assets or equipment in Salesforce. It supports geofence alerts, automatic check-in and check-out, and reports on stops and miles driven, with a mobile Live App on iOS and Android.[^s1]

## Setup and administration

Licensing has a fixed order: assign the **Salesforce Maps Permission Set License** first, then the **Salesforce Maps** permission set.[^s3] Most remaining configuration lives in the managed package's Configure page under Installed Packages. There, admins create **permission groups** that turn features on or off, such as marker export, inline editing, weather, or letting users change the default basemap. They also define **button sets**, such as Create Routes or Add to Campaign, that appear on markers.[^s3] Each marker layer returns at most 50,000 markers, set by the Max Query Size setting.[^s3]

## Apex API, limits and gotchas

The package exposes global Apex methods in the `maps` namespace through the `API` class. `maps.API.BatchGeocode()` geocodes addresses and returns latitude, longitude and a match score. A score of 100 is an exact match, and lower scores are partial matches.[^s5] The documented allocation is up to 120 geocoding requests per minute, with up to 50 addresses per request.[^s5] The overview page notes that these Apex methods also return travel distances and times and area geometry. It says they don't count against the org's API limits.[^s6]

- The methods make callouts. When they are called from a trigger or a flow that has already done DML, they can fail with uncommitted-work errors. Run them from a future method or a Queueable instead.[^s5]
- Several calls in one transaction can fail if the Maps token hasn't been refreshed in the last 24 hours. Put each callout in its own transaction.[^s5]
- Retry 5xx and throttled (GC-0429) responses with exponential back-off, with a cap on delay and retries. Fix 4xx requests before resending them.[^s5][^s6]

## When to use it (and when not)

Choose Maps when reps or technicians plan their own travel around Salesforce records and need map-based prioritization, multi-day routes or territory balancing.[^s1][^s2] Service organizations that run **Field Service** can add Maps where they need the nearest rep, GPS-based reassignment or live positions of vehicles and assets.[^s1][^s2] Maps is a licensed add-on with its own permission set license, so for a handful of users who only need a static map of a few records, weigh that cost against simpler options.[^s3]

## Connections

Maps extends **Sales Cloud** selling with location context, and service teams also use it next to **Field Service**.[^s1][^s2] It depends on **permission set licenses** for access.[^s3] It reads and writes coordinates on records, so it ties to **geolocation fields**.[^s5] Its **Apex** API makes **callouts**, so heavy geocoding belongs in **Queueable Apex** or **future methods**.[^s5] Click2Create feeds new leads into the **lead conversion** funnel.[^s1] Its Territory Planning draws and balances territory boundaries geographically, which makes it a neighbour of **Enterprise Territory Management**, Sales Cloud's territory model.[^s1]

## Sources
[^s1]: Trailhead, "Get to Know Salesforce Maps — Salesforce Maps Basics". https://trailhead.salesforce.com/content/learn/modules/salesforce-maps-basics/get-to-know-salesforce-maps (accessed 2026-12-04)
[^s2]: Trailhead, "Explore Mapping Solutions for Teams — Salesforce Maps Basics". https://trailhead.salesforce.com/content/learn/modules/salesforce-maps-basics/explore-mapping-solutions-for-teams (accessed 2026-12-04)
[^s3]: Trailhead, "Get Started with Salesforce Maps Permissions". https://trailhead.salesforce.com/content/learn/modules/configuring-your-salesforce-maps-environment/getting-started-with-salesforce-maps-permissions (accessed 2026-12-04)
[^s4]: Trailhead, "Explore Salesforce Maps on Desktop". https://trailhead.salesforce.com/content/learn/modules/salesforce-maps-user-experience/explore-salesforce-maps-on-desktop (accessed 2026-12-04)
[^s5]: Salesforce Developers, "Get the Geographical Coordinates of Addresses in Batch". https://developer.salesforce.com/docs/sales/maps-dev-guide/guide/maps-apex-batchgeocode.html (accessed 2026-12-04)
[^s6]: Salesforce Developers, "Overview — Salesforce Maps Apex Developer Guide". https://developer.salesforce.com/docs/sales/maps-dev-guide/guide/maps-overview.html (accessed 2026-12-04)
