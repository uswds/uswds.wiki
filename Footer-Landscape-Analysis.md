## Comparative Analysis
[Visual reference of usage across government sites + private org sites](https://bixal.invisionapp.com/freehand/document/FKDrzhzza)

## Ten Usability Heuristics 
* #1: Visibility of system status
* #2: Match between system and the real world
* #3: User control and freedom
* #4: Consistency and standards
* #5: Error prevention
* #6: Recognition rather than recall
* #7: Flexibility and efficiency of use
* #8: Aesthetic and minimalist design
* #9: Help users recognize, diagnose, and recover from errors
* #10: Help and documentation

[NNG] https://www.nngroup.com/articles/ten-usability-heuristics/


## Heuristic Analysis of Footer

### [GDS](https://design-system.service.gov.uk/components/footer/)
>The footer provides copyright, licensing and other information about your service and department.

Types
* Default Footer
* Footer with Secondary Navigation
* Footer with links to meta information
* Footer with secondary navigation and links to meta information

### [Good.com](https://thegood.com/insights/optimizing-website-footer/)
>Eight key characteristics of good website footer design. This is the most important information to include in your footer:
1. Logo
1. Navigation
1. Contact details
1. Support
1. Copyright, terms of service, privacy policy
1. Company info (i.e. Careers)
1. Social media icons
1. Call-to-action

### [Mozilla](https://protocol.mozilla.org/patterns/organisms/footer.html)
>A page footer organism, containing common links to complement primary navigation.
The optional elements are: logo, footer-sections (with links), language selector, and social media icons.

### [NNG](https://www.nngroup.com/articles/footers/)
>Footers can be found at the bottom of almost every web page, and often take many forms, depending on the type of content on a website. Regardless of the form they take, their presence is critical (and highly underrated).
* Act as a guide for users
* Footers serve as an important reference point.
* Footers can serve as a second change for validation
* Increase discoverability
* Last chance for user to see important content
* Builds credibility to reinforce awareness of brand/agency
* Purposely go to footer to start search

>Footer Elements
* Utility links
* Doormat navigation
* Secondary-task links
* Site map
* Testimonials or awards
* Brands within the organization
* Customer engagement (email newsletters and social media)

Though it’s the last place, **you should avoid**:
* Put EVERYTHING in the footer / avoid turning into dumping ground
* Going more than two levels deep in the IA structures
* Vague link titles

Recommended stick with two extremes. This helps show the essential info and the core functionalities.
* Fundamental info
* Extraneous information 

### [USWDS](https://designsystem.digital.gov/components/footer/)
>A footer serves site visitors who arrive at the bottom of a page without finding what they want.

### [WAI-ARIA](https://www.w3.org/TR/wai-aria-practices/#aria_lh_contentinfo)
**Content Info Landmark**
A contentinfo landmark is a way to identify common information at the bottom of each page within a website, typically called the "footer" of the page, including information such as copyrights and links to privacy and accessibility statements.
**HTML Techniques**
The HTML footer element defines a contentinfo landmark when its context is the body element.
**ARIA Technique**
If the HTML footer element technique is not being used, a role="contentinfo" attribute should be used to define a contentinfo landmark.


### [WebAIM](https://webaim.org/techniques/semanticstructure/)
* Most pages have a visual structure with a block of content (typically logo, navigation, search, etc.) at the top, a main content area, a footer, and sometimes sidebars with related information.
* Page regions such as _header_, _nav_, _main_, _aside_, and _footer_ programmatically define the essential semantic structure of a page.
* Screen reader users can easily navigate among these major page areas. 


### UX Recommendations in relation to Additional Footer Component
* Accordions are not recommended with clear and concise content. [see Accordion Landscape Analysis](https://github.com/uswds/uswds/wiki/Accordion-Landscape-Analysis
)
* In this component, it is more advantageous to show all content at once (for user and SEO).
* Remove the logo and have text link(s) instead. UNLESS we are making that an option for user to add. 
* Footer should be a dark color, to serve as a visual base of the page.
* Modules can be interchanged (optional logo, text left or right), but the component should be at the bottom of the page.
