# Process

## 0. Setting the stage

What information can we provide to help design contributors be successful? 
* We can express the value that design contributors can provide (broadly speaking, as well as on individual issues we open to solicit contributions). This communication can take the form of positive encouragement, specific contribution-related suggestions, or a combination of the two.  
* We should flag Issues or roadmap features that need design work so contributors can look for and easily find those items.  We could possibly write these as user stories with acceptance criteria.
  * Related: We can also account for known deficiencies with the product.
* We can provide updated personas or user archetypes (designs must serve these people) 
* We can provide our list of design principles 
  * The principles address visual design, UX design, content, branding, and accessibility
  * They’re built off of or inspired by Federal Front Door design principles
* We can provide heuristic tests that contributors can run themselves
* We can offer research guidelines that state our priorities for research and how we’ll consider that. 
  * These guidelines may point to the method cards as examples of user-centered approaches we prefer. 
* We can provide process documentation for making a design contribution. 
  * This should avoid open source development jargon — for example, phrases like “submit a PR.” We should remain aware that many designers don’t know how to use Git or may not be familiar with GitHub. Following up on that example, if we ask designers to open an Issue on GitHub, we should clearly guide them through the process because it is not intuitive to  newcomers. 
* Finally, we can provide an example of a good design submission that follows our recommendations. If applicable, this can also include content-specific submissions.

##1. Submission
The first step in contributing to the  Draft U.S. Web Design Standards is submitting your suggestion to the core team. The core team will review all proposed changes as quickly as they can, and will respond to all suggestions from outside contributors.

###Activities
* The contributor submits their proposed contribution by opening a GitHub issue or by sending an email to the group email address. If you’re not familiar with GitHub, check out this [tutorial blog post](https://18f.gsa.gov/2015/03/03/how-to-use-github-and-the-terminal-a-guide/). 
* One person on the Web Design Standards team owns the process of making sure new issues are routed appropriately. They don’t have to personally respond to every issue, but they should ensure that the most appropriate person on the team does respond. A member of the Standards team will respond to each email within 24 hours, and will respond to code submissions within 48 hours.  
* A member of the Web Design Standards team marks the pattern or piece of content as **proposed**. 

###Definitions of done
Each new submission should: 
* Identify what user need the pattern solves.
* List alternative patterns that support this user need, along with reasons why the submitted pattern is the best choice. 
* Include a rendering of the design: a wireframe, design mock-up, interaction pattern, prototype, or (link to) a finished pattern.
* If the proposed contribution is content related, include a draft of the content to be added. Ideally, the contributor will submit alternative drafts and explain how each draft meets user needs and reflects the conventions of the 18F Content Guide. If the contributor is proposing minor changes —spelling corrections, corrections of typos, and so on — they can disregard this step. 
* Describe any primary or secondary research that supports this pattern. This description should include who the contributor tested with, the type of research conducted, and links to any supporting documentation, including interview protocols, prototype(s) used, and so on.

##2. Heuristic review
After a design contributor has submitted a new pattern or piece of content, a member of the core team will conduct a heuristic review. This is primarily to assess whether the pattern can be rejected outright, or whether small fixes are needed to address accessibility, usability, or other concerns. 

###Activities
1. A member of the core team looks for secondary research — that is, other research supporting or refuting the pattern — and links this research to the issue. If the contribution is content specific, secondary research should point to the 18F Content Guide (or AP Stylebook, if no relevant Content Guide entry exists — this because 18F’s guide uses AP as its primary source).
1. Someone on the core team  conducts a heuristic analysis for the following: 
  1. Usability (Is the pattern responsive? Is the interaction flow clearly documented?) 
  1. Accessibility
  1. Visual design (Is the contribution consistent with our visual style? Does it work with different typography pairings?) 
  1. Content (Does the pattern use plain language and correct spelling and grammar? Does the author clearly describe actions? Does the author include the appropriate amount of contextual information, given the readers’ existing knowledge?)
1. During the assessment, the reviewer jots down rough notes that will inform later documentation around the pattern.
1. These steps are all part of an asynchronous and public critique process. During this time, the reviewer (or anyone else) can offer additional critiques of the pattern.
  1. This follows the principle of public code reviews. Critique of  and decisions about designs should be made in a public space, and contributors should expect that their proposed contributions will be publicly discussed. Public critique, which incorporates more diverse voices than limited/private critique,  will encourage better submissions and help everyone improve their work. 
1. Depending on the outcome of the assessment (step 3), the reviewer may ask the submitter to make revisions before moving the pattern to alpha. If the pattern is good to go as is, the reviewer moves the pattern on to **alpha**, or rejects the pattern and closes the issue. 

###Definitions of done 
The definitions of done for this stage include everything from **proposed**. Additionally,  the pattern has been reviewed by the design team and meets these criteria: 
* The pattern passed all heuristic assessments.
* The submitter included secondary research with their pattern.
* The team didn’t surface any secondary research that explicitly rejects the pattern. 

**For content:** The content conforms to the guidelines in either the 18F Content Guide or the AP Stylebook, and no secondary research indicates that the proposed change contradicts our content style guidelines. 

##3. Usability testing
During this stage, the core team will conduct primary usability testing on the pattern to test for further robustness. 

###Activities
1. A core team member creates a prototype or code in this design pattern. (Note: If the submitter already included a prototype or code, the core team will begin with step 2.) 
1. The core team conducts usability testing on this pattern in a variety of contexts; they may use prototypes or mockups of sample pages.
1. A member of the core team writes the first draft of documentation.
1. Next, the core team member inserts pattern code into various other configurations with the Draft U.S. Web Design Standards to see how adaptable it is — how well it plays with the other components as part of a system. 
1. Finally, the core team member either asks the submitter for revisions; moves the pattern as-is on to **beta**; or rejects the pattern and closes the issue. 

####Definitions of done
The definitions of done for this stage Include everything in the **proposed** and **alpha** stages, as well as the following:
* The pattern is generally usable (on multiple devices) for people with relatively typical digital literacy.
* The pattern works in multiple configurations with other components in the Standards.
* The core team has written the first draft of documentation.
* The pattern is available in beta as part of the Draft U.S. Web Design Standards.

**For content:** Content included is suitable for all identified audiences (relatively “typical” digital literacy) and works equally well on multiple devices.
* Regarding documentation: All of our documentation is written in plain language and follows the recommendations in the 18F Content Guide. 

##4. Accessibility usability testing & beta testing
In this phase, the component is available within the Standards as **beta** (clearly marked as such, and perhaps only in a cutting-edge version of the Standards) and we collect input from those teams on its use. 

###Activities
1. The core team conducts usability testing on this pattern in real-world products with hard-to-serve populations.
1. Documentation is complete and reflects 18F’s content standards.
1. After a period of time, the core team will review the pattern and either ask the submitter for revisions; make revisions themselves; move the pattern into **recommended** (the core set of patterns); or reject the pattern and close the issue. 

###Definitions of done
The definitions of done for this stage include everything in the  **proposed**, **alpha**, and **beta** stages, as well as the following:
* The pattern has been made to be as easy-to-use as possible for any person with multiple disabilities (blindness, low vision, cognitive disabilities, motor disabilities, low literacy skills, and low digital literacy) on multiple devices.
* Documentation is complete and adheres to 18F’s guidelines.
* The pattern has been in beta for a month and external teams have very few problems using it.

##5. Recommended
In this phase, the pattern is considered **recommended** and a stable part of the Draft U.S. Web Design Standards. This phase contains comparatively fewer activities than the previous phases. 

###Activities
1. The pattern is included in all available design stencils.
1. The core team will conduct ongoing maintenance such as bug fixes, minor enhancements, and so on. 

###Definitions of done
The definitions of done for this stage include everything from the **proposed**, **alpha**, and **beta** stages, as well as the following:
* The pattern has associated renderings available in the design stencils.

##6. Deprecated
This is a less formal phase, but an important one nonetheless. As technology changes, certain UI patterns will become less relevant or may be replaced by better patterns. Likewise, as conventions in plain-language writing evolve, certain pieces of content may need to be updated or removed from the Standards.  As the team becomes aware of these changes, they’ll remove patterns (and content) from the library.