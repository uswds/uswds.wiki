# High-level findings and references from a literature review on best practices for usability testing with users with disabilities

**Ensure what you’re testing has achieved a baseline level of accessibility before usability testing**(appropriate color contrast, alt text, etc.). Don’t waste time discovering problems in usability testing that could’ve been found with [other, lower effort testing](http://www.uiaccess.com/accessucd/evaluate.html#standards:~:text=and%20usability%20testing.-,Standards%20Review,-A%20standards%20review), such as:
* **Standards reviews:** review and test against WCAG / Section 508 standards to ensure compliance
* **Manual accessibility testing:** you or a team member uses assistive devices and technologies, as well as adaptive strategies — techniques that improve interaction, like increasing text size, reducing mouse speed, and turning on captions — to check that everything works as intended
* **Brief usability review:** make sure it’s usable on a basic level — links and interactions work, and it follows typical best practices 

**Accessibility should be part of every stage of your process, much like UX research.** This approach means that projects should include accessibility expertise in all phases of the project as an essential — rather than expendable or reduceable —ingredient. You may hear this referred to as “shifting left,” which refers to including accessibility earlier in any process.

**When recruiting participants with disabilities, being  intentional is essential.**
* **Recruit with diversity in mind.** Don’t just recruit screen reader users — consider people with motor disabilities and situational lesser access (for example, those in rural areas with poor wifi). Reflect on all cases of who might need to use your product or service.
* **Finding participants with disabilities:**
  * Consider working with an external recruiting firm. Look for options that already have a variety of people with disabilities on their research panel.
    *  Make key contacts by reaching out to sources and organizations that might serve your target user groups:
    *  Organizations that focus on specific disabilities or conditions
    *  Cross-disability organizations
    *  Mailing lists
    *  College and university programs for students with disabilities
    *  Local disability-related support groups
    *  Local or regional government rehabilitation or disability services departments
    *  Seniors organizations and local senior centers
    *  Independent living organizations
    *  Social media groups
  * Plan for additional time to recruit 

**Technical preparation and logistics planning is a MUST.**
* **Use pilot tests to work out difficulties,** such as issues that crop up with technology or other logistics, facilitation, etc.
* **Do technical checks prior to testing.** Build in extra time at the beginning of the session for getting your participants comfortable by getting to know them, technical setup and configuration, and allowing them time to get familiar with the software or hardware you’re using to observe and record. Be sure you’re able to record both human speech and the audio/speech of the assistive technology (AT), such as screen readers.

## Do’s and don’ts

* Plan for additional time. Consider the disability of your participant when planning your timing.
* Be aware of participant (and facilitator and note-taker) energy levels and encourage  as many breaks as needed. Prepare to end the session early if anyone might be having a tough time in any sense.
* Let them use their own equipment unless you absolutely can’t. People who use assistive technology often set up their configurations the way that works best for them and know how it works, and may not be able to do things well (if at all) if they have to change anything.
    * Don’t ask users to change their configurations. For example, seasoned users of screen readers may have their speed rate turned quite high, making it difficult for you to understand it. But asking them to slow it down could frustrate your participants and will invalidate any data you might want to collect on task completion times. Only ask them to change it if absolutely necessary.
* Use high fidelity prototypes. Screen readers rely on code to tell the user what’s on the page, so low to medium fidelity prototypes likely won’t give you applicable feedback. 
* Use accessible technology to conduct the test and make sure it’s compatible with their assistive tech. This includes web conferencing software, platforms specifically designed for conducting usability testing, and any other tools you might use for carrying out or communicating around the test.
* Use common terminology — don’t make it weird. For most blind people, it's okay and preferred to use terms like “see a person,” “watch a movie,” “read a book,” etc.
* Pay attention to the language the participant uses to describe themselves and use their preferred terminology.
* Special considerations for participants with cognitive disabilities:
    * Provide both written and verbal instructions.
    * If they have a caretaker, ensure the caretaker understands the goals and structure of the session and what to expect.
    * Be prepared to break tasks into smaller sub-tasks to support memory/attention challenges or fatigue.
    * Prepare to go off-script or modify tasks on the fly if needed.

# Prototype requirements: what to focus on for various disabilities
## Accessibility testing resource from Veterans Affairs (VA)

Consult the [Prototype testing portion](https://depo-platform-documentation.scrollhelp.site/research-design/testing-your-prototype-with-assistive-technology-u#:~:text=Help%20and%20feedback-,Testing%20your%20prototype%20with%20assistive%20technology%20users,-Do%20you%20have) of the [VA’s Research guide for planning sessions with assistive technology users](https://depo-platform-documentation.scrollhelp.site/research-design/research-at-va)

## [From the USWDS Accessibility page](https://designsystem.digital.gov/documentation/accessibility/) 
### Visually impaired and blind users
* Support screen readers and other assistive technology like braille displays
* Outline semantic landmarks and regions
* Ensure all content has clear context and labeling
* Provide text equivalents for visual resources
* Announce updates of page state changes
* Ensure keyboard focus follows a logical and predictable pattern
* Never use visual elements alone to convey meaning
* Include descriptions of videos
### Limited-vision users
* Design for readability
* Design large, easy-to-select interaction targets
* Allow layouts to respond to user zoom settings and screen magnifiers
* Design with linear layouts
* Don’t rely on hover to communicate critical information
* Use legible visual contrast
* Don’t use color alone to convey meaning
* Allow for customization of fonts and contrast styles
### Deaf users
* Provide an accurate text equivalent for audio resources
* Don’t convey meaning through audio alone
### Limited-mobility users
* Support keyboard-only (linear) functionality
* Support touchscreen (direct input) functionality
* Design large, easy-to-select readability and interaction targets
* Prefer linear layouts
* Don’t rely on hover for critical information
### Sensory-sensitive users
* Keep layouts simple
* Avoid flashing and repetitive animation
* Avoid very high color contrast
* Avoid alarming colors and images
* Avoid audio and video that start automatically
* Allow a user to pause or stop content on their own

# Disclaimer

Links to nongovernment sources are made for educational or source citation purposes only, and do not represent an endorsement of the organizations by the General Services Administration. The General Services Administration does not assume any responsibility for the content, operation, or policies of other entities’ websites.

# References
* [Accessibility in User-Centered Design: Evaluating for Accessibility](http://www.uiaccess.com/accessucd/evaluate.html#utestpwds)
* [Conducting my first ever remote accessibility user testing](https://bootcamp.uxdesign.cc/conducting-my-first-ever-remote-accessibility-user-testing-1c9a3124c455)
* [Difference between usability and accessibility testing](https://moduscreate.com/blog/usability-testing-and-accessibility-testing/)
* [How to Conduct Usability Studies for Accessibility](https://www.nngroup.com/reports/how-to-conduct-usability-studies-accessibility/)
* [Real-Time Remote Usability Testing with Screen Reader Users, Part 1: Practical Overview](https://www.deque.com/blog/real-time-remote-usability-testing-screen-reader-users-part-1-practical-overview/)
* [Research at the VA](https://depo-platform-documentation.scrollhelp.site/research-design/research-at-va)
* [Tips for recruiting people with disabilities](http://www.uiaccess.com/accessucd/ut_plan.html#:~:text=their%20skill%20level.-,Recruiting%20Participants%20with%20Disabilities,-Often%20usability%20specialists)
* [Tips For Conducting Usability Studies With Participants With Disabilities](https://www.smashingmagazine.com/2018/03/tips-conducting-usability-studies-participants-disabilities/)
* [USWDS Accessibility](https://designsystem.digital.gov/documentation/accessibility/)
