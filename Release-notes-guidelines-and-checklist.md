# Release notes guidelines and checklist

Release notes keep our users informed of all the changes, big and small, that we’ve made in a given release.

We publish release notes as soon as a release goes live, which means that we should aim to have the notes drafted (and approved) at least 24 hours before the launch date. 

Everyone on the core team is welcome to contribute to and review the notes; the content folks on the team are responsible for editing and publishing the notes. 

## Process guidelines

- As soon as a release date is set for a new version of the Standards, it’s time to get started on drafting the release notes! 
- The technical lead/release manager will create the first draft of the release notes, which will highlight all the changes that went into the release — this includes major changes (new features introduced, for example) and smaller ones (bug fixes, typo corrections, and the like).
  - More significant changes warrant more narrative detail: A description of what the change is and how it will impact the user are always good to include.
  - Smaller changes don’t need as much contextualizing narrative as larger ones. Bug fixes, for example, can be listed as “Fixed X bug.”
  - Each item mentioned should link to the relevant issue.
  - As the technical lead/release manager is reviewing issues and pull requests, they’ll identify contributors who aren’t members of the core team and copy the links to the issues that these folks created/resolved. We like to thank these folks in the Kudos section of our notes.
- Once the technical lead/release manager has created the initial draft of the notes, they’ll send it to the content designer on the team. What’s the best next step if there’s no dedicated content designer on the team?
  - Another team member can review the notes for clarity and tone, referring to the [18F Content Guide](https://pages.18f.gov/content-guide/). 
  - The Standards team can ask a Writing Lab editor to review the notes. (Note: Depending on the release date, it might be helpful to file the issue as high-priority or urgent.)
- To add a new set of release notes to the Releases tab in GitHub, visit the [WDS repo](https://github.com/18F/web-design-standards) > releases and click the Draft a new release button. This will bring you to a page with fields for the version, the title, and the notes. Add the version number and title (see previous versions’ release notes for inspiration) and copy/paste your notes from your Drive doc (or, if it’s more your style, you may compose your notes here).
- Once your notes are to your liking, save them as a draft — don’t publish them yet!
  - Get another core team member to review the notes and verify their accuracy.
  - Once the release is live, publish the notes! Though many people contribute to the notes, content folks are responsible for publishing them. In the event that there are no dedicated content folks on the project, the WDS core team can elect a person who’s responsible for publishing. 

## Tips for writing release notes

**Version number**: If you’re unsure about the current version number, please refer to the Releases tab to find the previous release’s version number. (You can also ask another member of the core team.)

**Release title**: All of our release titles follow the same format: Draft USWDS release notes version [insert version # here]

**Each batch of release notes includes this information**:
- Version number
- Release title
- Urgent/pressing updates
- The “All updates” section
  - Fixed (Bugs we fixed; separate categories for the Standards website and UI components)
  - Changed (Other updates we made; separate categories for the Standards website and UI components)
- Kudos
- Link to the full changelog
- Zip file for the Standards package for this particular release (this is done manually).
  - This zip file gets created prior to publishing the release and gets attached to the release notes. The command to do this is `npm run build:package`

**Headings**: If there are no updates of a particular variety — for example, if we didn’t make any bug fixes for the Standards site — please don’t include that section heading in your notes. In other words, only include headings for sections with items in them! 

For each item you include in the notes, please link to the relevant issue so readers can get more details, if they like. If a fix was spread over multiple issues, pick the most relevant one.

**Kudos**: The Kudos section is where we thank folks who 1) aren’t on the core team and 2) who contributed to a given release.
- Use this intro for the Kudos section: “We'd like to thank all the contributors who worked on our current release! We appreciate your service and all the time you spent making the Standards even better. Big kudos to the following folks:”
- List the GitHub handles of all the folks who contributed to this release, and link each contributor’s handle to the issue they proposed or resolved. (If they helped with multiple issues, link to the most impactful one. If you’re not sure which issue was most impactful, ask another team member for their opinion!)

**Tone**: We follow the guidance of the 18F Content Guide and create documentation that’s authoritative, conversational, and easy to read; all of our documentation, including release notes, uses plain language. For more information on tone, visit [this page of the Content Guide](https://pages.18f.gov/content-guide/voice-and-tone/). 

**Project-specific style**: Our content folks have created a project-specific style sheet, which includes capitalization preferences, project-specific terminology, and more! This style sheet lives in our Drive folder. 

## Release notes pre-publication checklist

- [ ] I’ve filled in the three major fields (version number, release title, notes) in the notes template.
- [ ] I’ve listed all of the bug fixes and updates that took place during this sprint cycle.
- [ ] For each item (fix or update), I’ve linked to the relevant issue.
- [ ] I’ve deleted headings for sections that don’t contain any news.
- [ ] I’ve listed all outside contributors in the Kudos section and have linked to relevant issues.
- [ ] I’ve made sure the notes have the appropriate tone and follow the project-specific style sheet.
- [ ] I've added the zip file to the notes.
- [ ] I’ve copy edited the notes.
- [ ] I’ve shared the notes with the team and have incorporated team members’ feedback. 