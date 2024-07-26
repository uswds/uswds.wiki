# Banner

* What do participants think the banner’s purpose is when they encounter it? Does it communicate what we intend for it to communicate? 
* How do participants expect it to function when they interact with it? Does it behave the way they expect?
* What are the most important elements users should encounter on the page first?
* * How do participants expect to be notified of something really important on a page?
* * Should people encounter the site alert or the banner first?  How might the alert type (informational versus emergency) affect this order?
* What are people on different browsers and screen readers hearing when they open and close the banner? 
* Is the expanding and collapsing confusing to users?
*  How do screen reader users perceive something is coded and announced vs how it looks or functions? What about those who use a combination of screen reader and screen magnification software?
* What, if any, friction do these participants experience when an element is coded as something but appears to be something else (like a coded button that looks like a link or drop-down menu)?

# Site alert

* Does the heading element disrupt a page’s heading/reading order for screen readers? (question from [Patterns team UAT presentation](https://docs.google.com/presentation/d/10KwPR77BF4Xrp2Goz0St-YGuBVojSf0Fdm6tn5qEEsQ/edit?usp=sharing) :lock: — see slide 30). 
* How does it change a screen reader users’ perspective of urgency/seriousness/importance of a site alert when different semantic aria tags are used (assertive, etc. — see [ARIA alert role info](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/alert_role))?
* (Repeated from banner section) What are the most important elements participants should encounter on the page first?
* How do participants expect to be notified of something really important on a page?
* Should people encounter the site alert or the banner first? How might the alert type (informational versus emergency) affect this order?

# Memorable date

* What types and configurations of inputs provide the best experience, particularly for blind users of screen readers? 
* * How important is consistency of inputs? Should inputs all be one element type  or a mix of text inputs and dropdowns? Why?
* * If inputs should all be the same type, should they all be text, or should they all be dropdowns?
* Does the screen reader announce everything properly? What improvements are needed?
* What are some examples of memorable dates that screen reader users really liked, and why did they like them?
* How does error handling perform for various user groups?
* Does the search function in the dropdown work as users expect?

# Time picker

* Should it expand when users of various assistive technology tab to it or focus on it?
* Do participants understand the format in which the time must be entered? Is the helper text working well?
* Does the search in the combo box function as users expect?
* * What is the experience of typing in and selecting a time? Is anything confusing? 
* How easy or difficult is it for participants to recover from an error? For instance, if they accidentally select 1:30 a.m. but need to change to p.m., how does that go?
* How should we communicate to users that a time is available? Should we show only available times, or should we use disabled states for times that aren’t available?


# Radio button

* How do participants with visual processing impairment or cognitive disabilities experience the default radio buttons and the tiled buttons? Is one better than the other? Do the borders on the tiled radio buttons pose any friction for people with dyslexia?
* How easy or difficult is it for those with motor disabilities who use voice command and other alternative navigation tools to focus on and select radio button options?
* When a radio button is disabled and accompanied by a tooltip, do participants understand why they cannot select the option? Is it clear why the button is disabled? What usability problems, if any, does the disabled option present?