---
description: All REANNZ HPC services, including Mahuika, will be offline from 7 to 14 January 2027 while they migrate to a new Auckland-based data centre.
created_at: '2026-12-09'
status: new
tags:
    - announcement
title: HPC Migration 7-14 January 2027
search:
  boost: 2
---

We are planning to migrate all of REANNZ's High Performance Computing (HPC) infrastructure and services to a new Auckland-based data centre between 7 and 14 January 2027.
There will be a service outage during this time.

## Important dates

| Date | Activity |
| - | - |
| 6 January | Complete any critical jobs or workflows on Mahuika |
| 7 January 08:00 NZDT | Platform shutdown and migration commences |
| 8–13 January | Infrastructure relocation, installation and validation |
| Up to 14 January | Service restoration completed |

## Offline for about one week

During the migration window (7–14 January), the following services will be unavailable:

- all SSH/terminal and OnDemand sessions will end
- no jobs can be submitted nor will jobs continue to run
- all activity on the cluster will cease
- access to data, including Freezer, will be unavailable

Some services may become available sooner as they complete testing and validation.

We understand the impact that downtime can have on research activities and we are working hard to minimise disruption as much as possible.

## What you need to do

_Before 7 January:_

- Complete any critical jobs or workflows.
- Ensure important data is saved and synchronised.
- Plan around the migration window when scheduling research activities.
- Monitor REANNZ user communications (email and our [System Status page](../Getting_Started/Getting_Help/System_Status.md))
  for service-specific updates, including any changes to the migration plan.

!!! note "Jobs that would run into the outage will not start"
    Jobs will only start if their `--time` lets them finish before the start of the reservation, at 08:00 on 7 January.
    Longer jobs will wait to begin until after the outage.
    If your job will not run before the reservation begins, its reason will show as `(ReqNodeNotAvail, Reserved for maintenance)`.

_During migration:_

- [Subscribe to System Status updates](../Getting_Started/Getting_Help/System_Status.md) for the latest information on service availability.
- Expect services to return progressively rather than all at once.

_After migration:_

- Validate any critical workflows as normal.
- If you experience any unexpected issues, {% include "partials/support_request.html" %}.

## Questions

If you have any questions or need help to prepare for the outage, {% include "partials/support_request.html" %}
or come along to one of our [Weekly Online Office Hours](../Getting_Started/Getting_Help/Weekly_Online_Office_Hours.md) to chat with a member of our Support Team.

Please note, our offices will be closed from 24 December to 4 January, business resuming from 5 January 2027.
