# USWDS shipping news 2026

> **Community update — September 16, 2026:** For current questions, announcements, and community participation, use [USWDS GitHub Discussions](https://github.com/uswds/uswds/discussions). Entries below are historical updates; references to Slack, office hours, and meeting schedules describe what was available at the time.

## late August / early September 2026

Hello hello! :wave: 

### Completed
- [USWDS 3.14.0](https://github.com/uswds/uswds/discussions/6825) has launched! :rocket:
- [Added a code review skill](https://github.com/uswds/uswds/pull/6837)

### In progress
- [AI readiness audit of USWDS](https://github.com/uswds/uswds/issues/6872), with some interesting results already
- Code review automation
- Communications

### Upcoming
- USWDS office hours have started on third Thursdays, typically at 1:30 ET; announcements about them will be in the [#uswds-public Slack channel](https://designsystem.digital.gov/about/community/#join-the-community-2)
- Ongoing [consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9) and support of other TTS and agency partners

## mid-August 2026

Why hello there! :wave: 

### Completed
- [Accordion's controls now default to the left (start) side](https://github.com/uswds/uswds/pull/6789) for most implementations, which is an [accessibility-focused and research-supported](https://github.com/uswds/uswds/discussions/6483) decision
- [Fixed range slider's hint](https://github.com/uswds/uswds/pull/6811) to match other USWDS components — hint text is now above rather than below the control
- [Dependency updates](https://github.com/uswds/uswds/pull/6791)
- [3.14.0 release notes](https://github.com/uswds/uswds/issues/6809)
- Lots of [consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9), August's DX Council meeting (with Anne in person!), talking to members of the broader community, and [officially adding one](https://github.com/uswds/uswds/issues/6807) (welcome!)

### In progress
- Very close to launching the 3.14.0 release of USWDS — [3.14.0 milestone](https://github.com/uswds/uswds-site/milestone/84?closed=1), [documentation updates](https://github.com/uswds/uswds-site/pull/3282), and [release notes](https://github.com/uswds/uswds/issues/6809)
- [USWDS open office hours](https://meet.google.com/ddo-rhod-xcc) (third Thursday of the month), August 20 at 1:30 pm ET / 12:30 pm CT / 11:30 am MT / 10:30 am PT 

### Upcoming
- Communications to support 3.14.0
- Contribution cleanup after 3.14.0 launch
- Thinking through both upstream and downstream effects of being a design system that you design design systems with (in today's environment)
- Taking a look at where to focus to become more AI- and agentic-coding-friendly 
- Ongoing [consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9)

## early August 2026

Welcome (back?)! :wave: 

Anne's looking forward to the in-person Digital Experience Council meeting (in case any of y'all might be there) — please say hi!

### Completed
- Published [Range slider component accessibility checklist page](https://designsystem.digital.gov/components/range-slider/accessibility-tests/) ([PR](https://github.com/uswds/uswds-site/issues/3129)) — this was the very last accessibility testing page we were intending to launch! :tada:
- Accessibility PR review: [Breadcrumb: wrap by default instead of truncating](https://github.com/uswds/uswds/pull/6722)
- Lots of [consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9) and talking to members of the broader community

### In progress
- Preparing USWDS 3.14.0 release (early stages, though: setting up the checklist, [milestone](https://github.com/uswds/uswds-site/milestone/84?closed=1), etc.)
- Accessibility improvements:
  - [Character count: Improve over-limit screen reader announcements](https://github.com/uswds/uswds/pull/6767)
  - [Memorable date: Adjusting date hint text and format](https://github.com/uswds/uswds/pull/6725)
  - [Date picker: Improve calendar keyboard and VoiceOver behavior](https://github.com/uswds/uswds/pull/6750)
  - [Date picker: Improve touch readout and weekday header announcements](https://github.com/uswds/uswds/pull/6758)
  - [Alert: Introduce meaningful text to convey status](https://github.com/uswds/uswds/issues/6539#issuecomment-5073133725) (after sharing with [#uswds-public](https://designsystem.digital.gov/about/community/#join-the-community-2))

### Risks
- Still shorthanded and therefore depending heavily on community contributions, which creates various bottlenecks

### Upcoming
- Ongoing [consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9)
- Taking a look at where to focus becoming more AI- and agentic-coding-friendly 

## late July 2026

Hi! Glad you're here. :wave: 

### Completed
- Upgrade to Storybook v9 (thank you [@ericsorenson](https://github.com/ericsorenson)!)
- Comprehensive token planning and research
- A bunch of [fixes](https://github.com/uswds/uswds/issues?q=is%3Aissue%20state%3Aclosed) ([here](https://github.com/uswds/uswds/pulls?q=is%3Apr+is%3Aclosed) and [here too](https://github.com/uswds/uswds-site/pulls?q=is%3Apr+is%3Aclosed))
- Updating the [legacy SASS `if()` to the official CSS `if()` syntax](https://sass-lang.com/documentation/breaking-changes/if-function/) 

### In progress
- Research on internal tools and setup that may become external
- Auditing contributions to the develop branch since 3.13.0
- Prep for a brief USWDS office half hour (see [#uswds-public](https://designsystem.digital.gov/about/community/)); more to come
- Continuing PR triage and review
- Gathering feedback on the token planning and research

### On hold
- Sharing proposed new alert component guidance with [#uswds-public](https://designsystem.digital.gov/about/community/#join-the-community-2)
- Publishing [Range slider component accessibility checklist page](https://github.com/uswds/uswds-site/issues/3129) 
- Upgrading to Storybook v10 (blocked due to upstream bug)

### Risks
- Still shorthanded and therefore depending heavily on community contributions, which creates various bottlenecks

### Upcoming
- Wrapping up the [last accessibility test page](https://github.com/uswds/uswds-site/issues/3129)
- Expanding our [workflow](https://github.com/uswds/uswds/wiki/Workflow) to the USWDS Open Source Community
- Updating the [USWDS GitHub roadmap](https://github.com/orgs/uswds/projects/8/views/38): filling out new sprints
- Evaluate character count and date picker
- Ongoing [consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9) 

## early July 2026

Why hello again! :wave: And happy birthday, America! :us: :tada:

### Completed
- GitHub label continuity between /uswds and /uswds-site
- Automating [Past contributor list](https://github.com/uswds/uswds/blob/develop/COMMUNITY.md#past-contributors) (thanks [@DinneK](https://github.com/DinneK)!)
- Public Sans dependency debt work
- [Published the link](https://github.com/uswds/uswds-site/pull/3229) to the [Accessibility test page](https://designsystem.digital.gov/components/language-selector/accessibility-tests/) on the [Language selector component page](https://designsystem.digital.gov/components/language-selector/)
- Accessibility fix: [Modal component reading content twice for screen readers](https://github.com/uswds/uswds/pull/6703)
- Added a [workflow to identify unexpected changes](https://github.com/uswds/uswds/pull/6708), which will speed up PR review

### In progress
- Updating Storybook versions
- Continued triage
- Rebooting processes, including updating the [USWDS roadmap](https://github.com/orgs/uswds/projects/8/views/59)
- Token framework planning

### On hold
- Sharing proposed new alert component guidance with [#uswds-public](https://designsystem.digital.gov/about/community/#join-the-community-2)
- Publishing [Range slider component accessibility checklist page](https://github.com/uswds/uswds-site/issues/3129) 

### Risks
- Still shorthanded and therefore depending heavily on community contributions, which creates various bottlenecks

### Upcoming
- Wrapping up the [last accessibility test page](https://github.com/uswds/uswds-site/issues/3129)
- Expanding our [workflow](https://github.com/uswds/uswds/wiki/Workflow) to the USWDS Open Source Community
- Updating the [USWDS GitHub roadmap](https://github.com/orgs/uswds/projects/8/views/38): filling out new sprints
- Evaluate character count and date picker
- Ongoing [consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9) 

## late June 2026 updates

Hello again! :wave:

### Completed

- Maintenance-ing
- [Security updates](https://github.com/uswds/uswds/pulls?q=is%3Apr+author%3Aapp%2Fdependabot+is%3Aclosed) — dependabot updates in the main repo are done :white_check_mark:
- [Date picker component accessibility improvement PR review](https://github.com/uswds/uswds/pull/6593)
- [Character count accessibility improvement PR review](https://github.com/uswds/uswds/pull/6595)
- Triage of [new items](https://github.com/uswds/uswds/issues)
- PR review, PR review, [PR review!](https://en.wikipedia.org/wiki/Steve_Ballmer#cite_note-64) 
- Consults
- Sharing some news (see the end of this update)*  

### In progress
- [Tooling](https://github.com/uswds/uswds/pull/6708) to [save time spent on code reviews](https://github.com/uswds/uswds/issues/6707)
- Fixing [sass deprecation warnings](https://github.com/uswds/uswds/issues/6104)
- Investigating and fixing [modal component accessibility improvements](https://github.com/uswds/uswds/issues/6427)
- Range slider component work
- Updating Storybook versions
- Sharing proposed new alert component guidance with [#uswds-public](https://designsystem.digital.gov/about/community/#join-the-community-2) soon
- [USWDS Open Source Community](https://github.com/uswds/uswds/blob/develop/COMMUNITY.md) communication and workflow discussion
- Continued triage
- Rebooting processes, including updating the [USWDS roadmap](https://github.com/orgs/uswds/projects/8/views/59)

### Risks

- Still shorthanded and therefore depending heavily on community contributions, which creates various bottlenecks

### Upcoming
- Expanding our [workflow](https://github.com/uswds/uswds/wiki/Workflow) to the USWDS Open Source Community
- Updating the [USWDS GitHub roadmap](https://github.com/orgs/uswds/projects/8/views/1): filling out new sprints
- Tokens framework
- Paying down Public Sans dependency debt
- Will evaluate character count and date picker
- [Consults](https://calendar.app.google/jCsvtBpLkVBhwJWg9) 

*Posted 6/16/26 to the [#uswds-public Slack channel](https://designsystem.digital.gov/about/community/#join-the-community-2): 
> I know the USWDS community (including me!) has been watching for news about [this executive order](https://www.whitehouse.gov/presidential-actions/2025/08/improving-our-nation-through-better-design/)’s impact on the design system. Late yesterday, I got notified that there’s been a change in direction when it comes to Sec.3(ii), the part about updating USWDS consistent with that EO — and bottom line: that’s no longer a requirement.

> If anything changes, we’ll work with the CDO.



## early June 2026 updates

Oh hello there! :wave:

### Completed

- [Maintenance](https://github.com/uswds/uswds/pull/6685)
- [Security updates](https://github.com/uswds/uswds/pulls?q=is%3Apr+author%3Aapp%2Fdependabot+is%3Aclosed)
- Triage of new items
- [Community](https://github.com/uswds/uswds/blob/develop/COMMUNITY.md#uswds-community-contributors) updates 
- [Workflow](https://github.com/uswds/uswds/wiki/Workflow) updates 
- [Review guidelines](https://github.com/uswds/uswds/blob/ab4bf1f3d864c45a7e79000be07c661ac6535253/GOVERNANCE.md#review-guidelines) updates 
- New method to communicate with the [USWDS Open Source Community](https://github.com/uswds/uswds/blob/develop/COMMUNITY.md#uswds-open-source-community-members) 
- Governance discussions
- Published [Making the case for USWDS](https://github.com/uswds/uswds/wiki/Making-the-case-for-USWDS)
- Public Sans repo debt level of effort estimate

### In progress
- Range slider component work
- Updating Storybook versions
- [Date picker component accessibility improvement PR review](https://github.com/uswds/uswds/pull/6593)
- Presenting internally on the [difference between the Federal Website Standards and USWDS](https://docs.google.com/presentation/d/1gReJ32_cRj0dyatSe2UBmZ5fDxvmTvLKUH4vHMI_dGo/edit?slide=id.g245af80a169_0_93#slide=id.g245af80a169_0_93) (TTS-internal link, but similar material is available in [this monthly call](https://designsystem.digital.gov/about/monthly-calls/#december-2024-uswds-and-federal-website-standards), with more at [standards.digital.gov](https://standards.digital.gov/))
- Alert component guidance
- USWDS Open Source Community communication
- Continued triage
- Rebooting processes, including updating the [USWDS roadmap](https://github.com/orgs/uswds/projects/8/views/59)

### Risks

- Still shorthanded and therefore depending heavily on community contributions, which creates various bottlenecks

### Upcoming
- Continued triage (such as modal and memorable date accessibility issues)
- Further [workflow](https://github.com/uswds/uswds/wiki/Workflow) and [charter](https://github.com/uswds/uswds/wiki/USWDS-Open-Source-Community-charter) definition
- Updating the [USWDS GitHub roadmap](https://github.com/orgs/uswds/projects/8/views/1): filling out new sprints
- uswds-elements token refinement
- Public Sans dependency debt
- will evaluate character count and date picker
- Consults 

### Reading / of note
- "[Q: Does the Antideficiency act (ADA) prohibit all use of OSS due to limitations on voluntary services? No.](https://risacher.github.io/DoD-OSS-FAQ/#q-does-the-antideficiency-act-ada-prohibit-all-use-of-oss-due-to-limitations-on-voluntary-services)"
- [NYS design system’s MCP server](https://github.com/ITS-HCD/nysds/tree/develop/packages/mcp-server)
- [VA Design System’s MCP / prototyping kit](https://www.npmjs.com/package/@department-of-veterans-affairs/vads-mcp-server)
- [CircleCI feature outage due to updating their internal design system](https://status.circleci.com/incidents/2l1y8dhrvtzd)