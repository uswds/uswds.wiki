
# Issues that need guidance
* When to use breadcrumbs while other navigation aids are present.
  * Main nav and section nav enable to see where to go from where you are, but they don't always necessarily tell you _where you are now_.
* How to truncate long content (considering both individual items within the breadcrumb and the overall breadcrumb itself).
  * From interviews, there seems to be an assumption that shortening means "removing from the end" (whether a link or series), but there may be other viable alternatives like truncating the _middles_ of things. This shorterns the overall length but can still provide good context for what you're looking at (without having to click something first)
  * Another option to consider is that clicking something in a breadcrumb can reveal something first as opposed to taking you directly there.
* The importance of having well-structured content within your CMS. (Without breadcrumbs are not useful or need to be hacked to provide non-default content, which increases development time.)

# User interviews

## BB (designer)
* Refers to existing/related department sites for guidance on approach (e.g., USDA).
* Refers to expert guidance on how to use (e.g., including current page in breadcrumbs).
* On current project, considering removing breadcrumbs for two reasons:
  * Implementation difficulty related to rendering breadcrumbs in the intended way using Drupal.
  * Redundancy of breadcrumbs has navigational aid when both main navigation and section navigation are available.
* User testing not currently planned to see whether inclusion of breadcrumbs would be beneficial or not.
* For small screen, options are too shorten or eliminate.
  * For shortening, considered truncated entire breadcrumb text (not just current page).,
* For separator, feels it's a stylistic decision what to use.
  * Likes pipe because "cleaner".
  * Slash "looks too much like a link"(?)
* Most common separators:
  * Dot, colon, slash, double-slash

[Full transcript (.vtt)](interview-transcripts/breadcrumbs-bb.vtt)

## KC (designer)
Initial chat convo:
* "I wanted them to appear in the Resources section so you could get around a very shallow site architecture (didnt feel like a big ole nav was necessary)."
* "We talked about it but they never would have worked on the plan portal part - page titles are waaay too long and sections too deep."
* "There was also discussion around whether to include the current page title in the breadcrumb list - it could look repetitive (having page title in breadcrumb list and then again, larger as the page title) unless styled nicely."

Interview:
* In one example, used in lieu of main nav: "didn’t want to design big nav, wanted something unobtrusive"
* low priority on page
* client thought repeated page felt redundant
* only added value on third level
* what if there was longer content? maybe don’t need them on mobile?
* references for inspiration
  * [checklist.design](https://www.checklist.design/)
  * [ui-patterns.com](https://ui-patterns.com/)
  * [collectui.com](http://collectui.com/designs)
* pet peeve: space between each one
    * want it to be consistent, spacing
    * like having options (for levels of spacing)
    * "never more close than this” (least amount of space)

[Full transcript (.vtt)](interview-transcripts/breadcrumbs-kc.vtt)

## TC (designer)
* kind of important when dealing with audience of certain age... they like familiarity... been around for quite some time
* sometimes can be overwhelming, more time to process side menu
* easy way, kind of like a back button
* gets difficult on mobile... small links (have to be precise where you click)
* "if your breadcrumbs are difficult for your developer to build, maybe you’re being a little unreasonable"
* "such a small part of the design, most effort shouldn’t go there"

[Full transcript (.vtt)](interview-transcripts/breadcrumbs-tc.vtt)

## PG (developer)
* Breadcrumbs "helps you understand where you are within pages."
* On shortening: "tricky, what are we giving them before ellipsis to tell them where they are at."
* mentioned Google Developer Docs as example, but actually a confusing example.
  * mismatch between hierarchical location and breadcrumb content.
  * "feel like it set up based on path how you got there" but not sure
* likes Amazon example because "gives context for the current page as well."
* "sometimes want to go back one section"
* most CMSes have their own breadcrumb component
* In Drupal, "if you don’t get content structure correctly, that’s where developers will have a hard time."
* "how many levels do we want to display?... if they go one level up, start shrinking... what are we going to be hiding?... always good to leave parent element showing (even on small screen)."
* would like to see: more dynamic, ability to show different things at different breakpoints.

[Full transcript (.vtt)](interview-transcripts/breadcrumbs-pg.vtt)

## CC (developer)
* Likes Natural History Museum example because "their content followed a true site map."
* "When you have side menu and breadcrumb, doesn’t make sense to have both."
* On FSIS, "Recalls content can show in a couple different places... can have two parents."
* example: news  & events might fall under resources
* more common use case, follows URL structure
* _Two options for what to do: either follow URL structure (always accurate) or follow site map structure_
* Drupal out of the box follows site structure, not URL structure
* Purpose of breadcrumbs: "hit back button but know where going before they hit the back button"
* other purpose: parent content level
* Shortening priority:
  * wrapping
  * first hide current
  * then go to just parent
  * then just home
* for long titles, recommends a shorter sub-title

[Full transcript (.vtt)](interview-transcripts/breadcrumbs-cc.vtt)
