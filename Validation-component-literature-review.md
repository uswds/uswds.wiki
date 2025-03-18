

# Exploring use cases for the validation component

Created Jan 9, 2024   
Last Updated  Jul 3, 2024 by [Jacline Contrino - QQE-C](mailto:jacline.contrino@gsa.gov)

# **Summary**

**The USWDS [validation component](https://designsystem.digital.gov/components/validation/) is unique in its implementation that’s not commonly found in the literature nor other design systems. The closest example is a password strength indicator,** which gives upfront requirements and live feedback as users type. However, unlike our component, the password strength feedback is usually placed near the input field and uses colors and icons, making it more noticeable.

**Our validation component also doesn’t follow familiar form validation design conventions that users expect, leading to usability issues.** Common form validation methods in the landscape include clear labels, hint text, and inline validation near inputs to help prevent mistakes. While stating validation requirements upfront is considered a best practice, they should be placed close to the input fields, not at the top of the page. 

**Recommendations:**

1. Deprecate the validation component in its current form.   
2. Consider adding a password validation component if we think it could fulfill a need for USWDS users.   
3. Research and provide robust guidance on form validation and error handling best practices. It would likely be a new pattern (e.g. ‘Help a user avoid and easily fix errors’).

# **Background and goals**

During “Buffalo” batch component usability testing, participants were confused and unclear on what the purpose of the [validation component](https://designsystem.digital.gov/components/validation/#known-issues) is. It did not match their expectations for how their information should be validated in a form input. They expect inline validation. The USWDS team discussed the issue and agreed that the validation component seems unconventional.

We decided to investigate the use cases and proper implementation for the validation component with a literature review and light landscape analysis. The findings will help the team know if the component should be updated or possibly deprecated.

# **Search strategy**

Keywords:

* “Live validation”  
* “Instant validation”  
* “Real-time validation”  
* “Up front” validation  
* Requirements  
* Live feedback  
* Authentication  
* User validation requirements  
* Password strength indicator   
* Password strength meter  
* User experience  
* UX  
* UI  
* Usability  
* User interface  
* “Design system”  
* HCI

Example search:

(Validation OR “live validation”OR form validation OR “password creation systems” OR “password validation”)  
AND  
(UX OR user experience OR usability OR UI OR user interface OR design OR “design system\*” OR HCI)

# **Key findings and takeaways**

**The USWDS validation component is unique in its implementation and it is not found in the literature or landscape.**

**The only use case that most closely matches our validation component is for creating a password, such as a password strength indicator.** On the USWDS [validation component page](https://designsystem.digital.gov/components/validation/#known-issues), we say that the **purpose of the component is to state validation requirements up front and give live feedback** to reassure users if they are on the right track when they enter data that meets the requirements. Again, this interaction is most often seen with helping a user create a password, and requirements should appear near the input, not at the top of the page.   
   
**Even though a password strength indicator is a close example of the USWDS validation component, it is visually implemented differently than USWDS:**

* Strength indicators appear below or very near the input, not at the top of the page.   
* They employ more use of color and icons (like a red x and green checkmarks)

Perhaps live validation could be presented as an [icon list](https://designsystem.digital.gov/components/icon-list/).   
   
**Form validation is often handled in other ways that are ubiquitous, effective, well studied, and expected by users because they follow familiar design conventions**. **Our validation component does not follow these same design conventions.**

* Forms and components that are designed well enough so that they prevent errors/mistakes in the first place:  
  * Clear labels and hint text  
  * [Create "one thing per page" forms](https://www.smashingmagazine.com/2017/05/better-form-design-one-thing-per-page/) 
  * [USWDS complex form patterns best practices](https://designsystem.digital.gov/patterns/complete-a-complex-form/) including:
     * Help users understand expectations
     * Progressively disclose information
     * Break questions into small, meaningful chunks
     * Show the user where they are in the process

* Inline validation should appear near form inputs. It should be triggered “on blur” or when the focus indicator leaves the input.  
* Error messages appear when the user tries to submit.  
* Our validation looks like the alert component which may contribute to confusion.

**The name given for “live validation” and different types of validation vary across the literature.** While it is all considered inline validation, WHEN it is triggered is the key concept. Examples of terms used across the literature:

* Live validation  
* Instant validation  
* Real-time validation  
* Up front validation  
* “During” validation  
* “While” validation

## 

# **Recommendations**

1. Deprecate the validation component in its current form.   
2. Consider adding a password validation component if we think it could fulfill a need for USWDS users.   
3. Research and provide robust guidance on form validation and error handling best practices. It would likely be a new pattern (e.g. ‘Help a user avoid and easily fix errors’).

# **Disclaimer**
Links to nongovernment sources are made for educational or source citation purposes only, and do not represent an endorsement of the organizations by the General Services Administration. The General Services Administration does not assume any responsibility for the content, operation, or policies of other entities’ websites.

# **References**

1. Babick, N. (2019, January 30). How to craft effective registration. *UX Planet*. [https://uxplanet.org/how-to-craft-effective-registration-f27caf633936](https://uxplanet.org/how-to-craft-effective-registration-f27caf633936)  
2. Chen, Q. (2023, February 28). Password forms: 3 ways to make them more accessible. *Medium*. [https://medium.com/kiipco/password-creation-3-ways-to-make-it-accessible-bc8f2b53b7ee\#9485](https://medium.com/kiipco/password-creation-3-ways-to-make-it-accessible-bc8f2b53b7ee#9485)  
3. City of Helsinki. (n.d.). Dynamic validation. *Helsinki Design System*. [https://hds.hel.fi/patterns/forms/form-validation/\#dynamic-validation](https://hds.hel.fi/patterns/forms/form-validation/#dynamic-validation)  
4. Craig, W. (n.d.). Best practices for hints and validation in web forms. *WebFX*. [https://www.webfx.com/blog/web-design/best-practices-for-hints-and-validation-in-web-forms/\#:\~:text=server%2Dside%20validation.-,Real%2Dtime%20Validation,-Real%2Dtime%20validation](https://www.webfx.com/blog/web-design/best-practices-for-hints-and-validation-in-web-forms/#:~:text=server%2Dside%20validation.-,Real%2Dtime%20Validation,-Real%2Dtime%20validation)  
5. Friedman, V. (2022, August 25). Designing better error messages UX. *Smashing Magazine*. [https://www.smashingmagazine.com/2022/08/error-messages-ux-design/](https://www.smashingmagazine.com/2022/08/error-messages-ux-design/)  
6. Friedman, V. (2022, September 21). A complete guide to live validation UX. *Smashing Magazine*. [https://www.smashingmagazine.com/2022/09/inline-validation-web-forms-ux/](https://www.smashingmagazine.com/2022/09/inline-validation-web-forms-ux/)  
7. Jacquelin, C. (2021, November 10). 8 UI/UX tips about password design. *Medium*. [https://medium.com/@indieklem/8-ui-ux-tips-about-password-design-9564da937490\#:\~:text=4.%20Limit%20password%20conditions%20and%20display%20them](https://medium.com/@indieklem/8-ui-ux-tips-about-password-design-9564da937490#:~:text=4.%20Limit%20password%20conditions%20and%20display%20them)  
8. Krause, R. (2019, February 3). How to report errors in forms: 10 design guidelines. *Nielsen Norman Group*. [https://www.nngroup.com/articles/errors-forms-design-guidelines/\#:\~:text=server%20for%20verification.-,2.%20Indicate%20Successful%20Entry%20for%20Complex%20Fields,-Inline%20validation%20can](https://www.nngroup.com/articles/errors-forms-design-guidelines/#:~:text=server%20for%20verification.-,2.%20Indicate%20Successful%20Entry%20for%20Complex%20Fields,-Inline%20validation%20can)  
9. Login.gov. (n.d.). Secure login. [https://secure.login.gov/](https://secure.login.gov/)  
10. Pereira, S. (2023, February 27). A guide to accessible form validation. *Smashing Magazine*. [https://www.smashingmagazine.com/2022/09/inline-validation-web-forms-ux/](https://www.smashingmagazine.com/2022/09/inline-validation-web-forms-ux/)  
11. Roselli, A. (2022, May 4). Avoid messages under fields. [https://adrianroselli.com/2017/01/avoid-messages-under-fields.html](https://adrianroselli.com/2017/01/avoid-messages-under-fields.html)  
12. U.S. Department of Labor. (n.d.). DOL registration. [https://dcmwc.dol.gov/\#/register](https://dcmwc.dol.gov/#/register)  
13. Ur, B., Kelley, P. G., Komanduri, S., Lee, J., Maass, M., Mazurek, M. L., Passaro, T., Shay, R., & Vidas, T. (2012). 21st USENIX security symposium (USENIX Security 12). *USENIX*. [https://www.usenix.org/system/files/conference/usenixsecurity12/sec12-final209.pdf](https://www.usenix.org/system/files/conference/usenixsecurity12/sec12-final209.pdf)  
14. Healthcare.gov. (n.d.). Create account. [https://www.healthcare.gov/create-account](https://www.healthcare.gov/create-account)  
15. ID.me. (n.d.). Registration. [https://api.id.me/en/registration/new](https://api.id.me/en/registration/new)
