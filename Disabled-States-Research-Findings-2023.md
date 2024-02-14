# Background and goal
A “disabled state” is when elements such as buttons, inputs, forms, or other components are temporarily inactive or unavailable for interaction. In summer 2023, the U.S. Web Design System (USWDS) team investigated industry best practices for disabled states. We wanted to find out if the benefits of using them outweighed their disadvantages. 

We reviewed the available literature from both a user experience (UX) and accessibility perspective, and here we’re documenting our recommendations.

# Approach
* Research timeframe: May to June 2023
* Research method: landscape analysis and literature review

# Summary

We found that **disabled states can lead to a low-quality user experience**, especially for people who use assistive technology. Disabled states often:
* Do not pass color contrast requirements
* Do not provide useful feedback to users
* Do not work consistently across browsers (see [previous landscape analysis](https://github.com/uswds/uswds/issues/5117))

**We recommend against using disabled states. Instead, keep elements enabled and provide feedback to the user.**

In a few particular situations it might be okay to use disabled states. For example, in the case of multiple form submissions, disabled states can prevent errors by telling users that a system is loading or processing. Disabled states can also show that certain controls or options exist but are currently unavailable, such as an unavailable date for appointment scheduling. 

**Carefully consider **whether the benefits of using disabled states outweigh the negatives. Do usability research to find out if using disabled states improves UX in your particular implementation for your users. When you must use disabled states, **follow best practices to reduce potential harm.**

# Detailed findings

## Reasons to NOT use disabled states

Overall, disabled states can confuse and frustrate users because:

* Disabled states don’t provide feedback about why actions are unavailable. People are left guessing why they can’t proceed. They might think, “Why does this button look so strange? What does it say? Why can’t I click it? What should I do now?” 
* Disabled states can unintentionally fool people into clicking. These states often have call-to-action words like “Submit,” which match what people want to do. 
* Disabled states make the interface feel broken. If the user thinks their input is valid, they are left wondering why they can’t proceed.
* People may not notice the action becoming enabled or disabled. For example, a button may be off-screen when it becomes enabled (on longer forms, on a small screen, when using zoom magnification). Or, they may be too focused on filling out the field to notice the button change.
* Disabled states create a barrier to people with disabilities:
> * People with low vision may not see them due to low contrast.
> * Screen reader users and keyboard navigators can’t tab to a disabled element (i.e., they are not focusable) and may wonder why not.
> * Disabled states tend to cause challenges for people who have difficulties filling out forms. Consider people with dyslexia, cognitive or learning impairments, motor disabilities, people who are less tech savvy, etc.

## What to do instead
* Keep the user interface (UI) element enabled and provide feedback. 
> * Use contextual helper text, a [tooltip](https://designsystem.digital.gov/components/tooltip/), and validate user input upon submission. 
> * Show a helpful error message when anyone tries to interact with a disabled element. A good error message helps people understand what caused the problem and guides them to a solution. 
* Use [inline validation](https://design.cms.gov/patterns/Forms/validation/?theme=core). Validate what people enter in each field to prevent error messages after submission in the first place. 
* Reduce cognitive load for users by following USWDS guidance for helping people [progress easily through a form](https://designsystem.digital.gov/patterns/complete-a-complex-form/progress-easily/).

## Possible appropriate reasons to use disabled states
**Loading or processing**: The user has initiated an action, and the system is processing. Disabling the element can prevent errors such as multiple submissions.
* Example 1: Using the “submit” button after filling out a form. To prevent multiple submissions, the button is disabled after it is pressed and while the system processes. Disabling the button could prevent unintentional errors like submitting twice or transferring funds more than once in bank transfers.
* Example 2: Asking the user to submit a file but not allowing submission until the file is fully uploaded. This practice prevents data loss that could happen if a file were sent before it finished uploading.

**Discoverability and preventing future steps**: You want the user to know that the control or option exists but that it is currently unavailable.
* Example 1: A future date is not available in an appointment scheduling tool.
* Example 2: Future steps in a multi-step process (such as filling out an online form) are disabled, so users do not skip ahead.

## If you must use disabled states, follow best practices

**Support screen readers**
* Use aria-disabled=true rather than disabled, which lets the user know that a button is present. Use aria-live to prevent accidental submission of an incomplete form. 
* You will still need to prevent the click programmatically using JavaScript. 

**Provide feedback** to explain what just happened, what is happening now, and what will happen next. 
* Use helper text or tooltips to explain why something is disabled. 
* Use inline validation.

## When to hide elements instead of disabling them
* The user is not authorized to use the control, so it is never available to the user.
* The control is only active in rare situations. Don’t show the user a button that can’t be used or enabled.
* A page has a lot of disabled functionality  (e.g., a whole extra block of form inputs).

# Disclaimer
Links to nongovernment sources are made for educational or source citation purposes only, and do not represent an endorsement of the organizations by the General Services Administration. The General Services Administration does not assume any responsibility for the content, operation, or policies of other entities’ websites.

# References list

* Aria-disabled. (n.d.). Retrieved on July 20, 2023, from https://a11y-101.com/development/aria-disabled
* Button design: Best practices for optimal UI buttons. (n.d.). Retrieved on July 20, 2023, from https://baymard.com/learn/button-design
* Buttons. (June 19, 2023) Retrieved on July 20, 2023, from https://design-system.w3.org/styles/buttons.html
* Disabled buttons in user interface. (Oct 2, 2021). Retrieved on July 20, 2023, from https://uxplanet.org/disabled-buttons-in-user-interface-4dafda3e6fe7
* Disabled buttons suck. (July 7, 2017). Retrieved on July 20, 2023, from https://axesslab.com/disabled-buttons-suck/
* Form validation. (n.d.). Retrieved on August 23, 2023, from https://design.cms.gov/patterns/Forms/validation/?theme=core
* Hidden vs. disabled states: When should you use hidden/disabled states? (Oct 25, 2021). Retrieved on July 20, 2023, from https://uxpsychology.substack.com/p/hidden-vs-disabled-states
* Making disabled buttons more inclusive. (May 24, 2022). Retrieved on July 20, 2023, from https://css-tricks.com/making-disabled-buttons-more-inclusive/
* The disabled state in UI design. (March 6, 2023) Retrieved on July 20, 2023, from https://uxknowledgebase.com/the-disabled-state-in-ui-design-8c091d72868
* The problem with disabled buttons and what to do instead. (May 14, 2023). Retrieved on July 20, 2023, from https://adamsilver.io/blog/the-problem-with-disabled-buttons-and-what-to-do-instead/?ck_subscriber_id=2000653862
* Understanding Success Criterion 1.4.11: Non-text Contrast (Level AA) Website: Web Content Accessibility Guidelines (WCAG) 2.1. (June 20, 2023). Retrieved on July 20, 2023, from[ https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)
* Usability pitfalls of disabled buttons, and how to avoid them. (August 5, 2021). Retrieved on July 20, 2023, from https://www.smashingmagazine.com/2021/08/frustrating-design-patterns-disabled-buttons/
* Visibility of System Status (Usability Heuristic #1). (June 3, 2018). Retrieved on July 20, 2023, from https://www.nngroup.com/articles/visibility-system-status/