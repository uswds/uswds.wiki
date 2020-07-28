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



### [WAI-ARIA](https://www.w3.org/TR/wai-aria-practices/#breadcrumb)
>A breadcrumb trail consists of a list of links to the parent pages of the current page in hierarchical order. It helps users find their place within a website or web application. Breadcrumbs are often placed horizontally before a page's main content.
* Breadcrumb trail is contained within a navigation landmark region.
* The landmark region is labelled via aria-label or aria-labelledby.
* The link to the current page has aria-current set to page. If the element representing the current page is not a link, aria-current is optional.
