# Abstract


# Background
The USWDS team aims to set up a process to regularly test its components for accessibility and UX with people with disabilities. This test is designed to be the start of what will be ongoing testing of components. The Inclusive Interactions Team conducted User Acceptance Testing (UAT) in late 2022 and early 2023, and uncovered some usability and accessibility issues with components. We are building off of their research — we will test the same components again using the existing ‘Round 2’ scenario and prototype. Some components will be updated with new functionality to see how they perform.

# Goals
1. Assess how the components perform for people with visual impairments so that improvements can be made to enhance accessibility and the user experience.
2. Test drive the process of conducting usability testing with people with disabilities in order to learn, build, and refine the process for future testing.

# Method
* 1-hour 20 minute moderated usability testing sessions conducted via Zoom.
* We will use semi-structured interviews and think aloud protocol.
* Participants will be given a fictional scenario and asked to interact with a semi-functional prototype. We will observe and take note of any user pain points, highlights, or otherwise noteworthy interactions.

# Participants
5 people with vision impairment participated: 3 blind, 2 legally blind but with some vision  

Assistive technology (AT) and tech setups used in sessions:
3 using only screen reader:
* VoiceOver on Macbook Air, Safari browser
* NVDA on PC laptop with Windows 10 or 11, Edge browser
* JAWS 2023, mini PC, typically uses Edge browser
1 using ONLY screen magnification
* Fusion, PC, Chrome browser
1 using combination of screen reader and screen magnification
* Fusion  (screen magnification & JAWS), Dell desktop PC with Windows 11, Chrome browser

Experience levels with using AT ranged from advanced beginner (2 years using AT) to expert (20 years using AT).

# General accessibility insights
## Most common challenges they face with websites or apps
* It is challenging when items are not clearly marked or labeled. All 5 users said this. It’s important that the page is organized well with proper headings usage so users can more easily parse the information.
_> “I feel sometimes like instead of being given a nice organized book, you're just given like this pile of notes and it's just like one by one.”_

> _“If somebody doesn't have headings designated in the website and you're having to tab or arrow through each tiny little thing that's on the page that can be incredibly time consuming, especially if you're just kind of trying to do a quick look up” _

> _“Wikipedia [is] a good example of how they organize the page. So I can see the, like their tree, so to speak of, of outline of how the content below is laid out.”_

* Popups and advertising that you can’t skip. 2 users said this.
* Calendar pickers._ “...why don't you let me just type in the date or use a dropdown menu or something? Because a lot of those times those calendar pickers don't work.”_
* No alt text for images
* Interactive maps with a pin instead of an address are unhelpful and unusable.

## Advice for making online forms easier to use
* Keep it simple and use clear labels.

_> “Just keeping it as simple as possible as far as forms and clearly indicating if it's a required field or not is helpful”_

_> “If those are not labeled correctly, then the person doesn't actually know what type of control they're interacting with. So the screen reader will pick up that something is there but then won't tell you what it is or how you interact with it. So then you're doing a lot of fumbling around trying to figure out how to make it work.”_

* Provide clear ways to navigate multi page forms like previous and next buttons. 
* Provide helpful errors upon form submission. For instance, if there’s a required field but it doesn’t indicate where, the user has to hunt down where the problem is.

# Component testing results

## High level findings
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Component | Major friction experienced | Minor friction experienced | Good performance | Needs more research
-- | -- | -- | -- | --
Accordion |   |   | X |  
Character count |   | X |   |  
Combo box | X |   |   |  
Date picker | X |   |   |  
File input |   | X |   |  
Input mask | X |   |   |  
Step indicator |   |   | X |  
Validation | X |   |   |  
Sign-in link styled as a button |   |   |   | X
Banner |   |   |   | X

# Components where most friction was experienced
## Input mask
When participants entered incorrect characters, they were not given proper feedback (4 users). They were not aware if the characters they were typing properly typed, or if they got deleted, and they were not made aware that they were unacceptable characters. One user said it was not apparent to her what characters were acceptable to begin with (U4).

## Date picker
* Keyboard controls did not work as expected. All screen reader users that we tested with (3…we ran out of time with 1) had difficulty using the date picker. They could only use up and down arrows, not left or right or page up or down.
* User preference on entering dates: 2 prefer to type it in, one likes memorable date picker drop downs
* 1 person was not able to tab to date picker calendar icon and had to use a mouse.
* One participant entered an incorrect format for date entry and it did not give any error message/feedback that the format was wrong. (ex: entering 10/1/2023 instead of 10/01/2023)
* Date picker calendar icon disappeared for one person who was using a special dark mode and high contrast extensions for her setup.

## Combo box
Pain points felt for 4 out of 5 participants:
* Doesn’t behave as users expect. They expect to be able to use 1st letter navigation to get to their selection (“T” takes them to states starting with “T”) - [4 out of 5 participants]. One person said it acted as expected (searched using ‘Texas”) and this user seemed savvy/familiar with combobox functionality conventions. 
* One person was unclear that the “X” to the right in the box is meant to clear results. The participant commented that she only saw those in comboboxes where there were multiple selections possible - so she thought it had a deselect function rather than a clear function.

Positive: One person liked that when you enter something wrong, it gives feedback of “no results found.” Often she sees combo boxes that give no feedback and are just blank.

There is past evidence/research for combobox that bolster the above findings:
* Combobox problems documented in this [combobox bug report](https://github.com/uswds/uswds/issues/5161). Perhaps the recommendation should be to use a SELECT component for state dropdowns, not a combobox.
* [Combobox feedback and recommendations](https://docs.google.com/document/d/11V_0QGD2NCNPLRJkH0gOkCw0kntY9Y_r8U33-hBd-yo/edit?usp=sharing) from research
* [Video clip of user struggling with first letter nav issue](https://drive.google.com/file/d/1J25wdVSczuRf7YUfvPpUdt6xH-TLQjvO/view?usp=sharing):lock:

## Validation
Participants (4) were confused on what the purpose of this validation message was (we have seen 2 others in previous testing say the same thing (see below)), and no one noticed the state of it changing (the checkmark) once they entered the correct email. Users expect an error message (in-line validation or error at hitting submit button) if the input is invalid instead.

Previous research from patterns team: :lock:
* UAT [Findings presentation slide 26](https://docs.google.com/presentation/d/10KwPR77BF4Xrp2Goz0St-YGuBVojSf0Fdm6tn5qEEsQ/edit?usp=sharing)
* Clip: [Participant not used to seeing validation](https://drive.google.com/file/d/12N1k4uI6upysLoExm9f3BgO2mIYafj-1/view?usp=sharing); 
* Clip: [another person was not sure what the point of using validation was “Just ask for it.](https://drive.google.com/file/d/1mWjcYo1kXLGtYHX8Tbwzi-ujNBU_YFEc/view?usp=sharing)” Said it doesn’t serve a purpose and seems verbose. 
* [Error message research and recommendations for USWDS presentation](https://docs.google.com/presentation/d/1SmjPMxol6JNpMaUhzXtVvkNcYXmnRsP-y-NOozKNuA0/edit?usp=sharing)

# Components where minor friction was experienced

## File input
Overall, this component is usable. All of those who tested it (4) felt it was clear that it was an area where they needed to upload a file, and they could all open the dialog box by pressing the space bar to select a file.

Issues:
* One person commented that some sort of instructions might be nice. Instead of or in addition to “no file chosen,” guide the user on how to choose a file. (U7)
* One person could open the dialog box but was unable to navigate files to select one. He kept getting lost and accidentally closed the prototype. He said he wasn’t experienced in uploading a file. (U2)
* One person thought it might make more sense for “Drag file here” and “Choose from folder” to be two separate elements. She thought it was a little confusing that they were combined into one button (U4)

## Character count
Overall, 3 participants gave very positive feedback. They liked how the component offered delayed feedback, and let you know when you’ve gone over the character limit.

_“Oh, it worked really well. It was, it was giving me updates. It wasn't like being overzealous with it and trying to tell me how many characters there were every single time I typed a character like it was waiting until it was done. I think that works pretty well.”_

* That said, a majority of participants (3) prefer a hard cutoff when they have gone over the character limit. In other words, they prefer the system to stop allowing them to type characters. They said it’s annoying to type a whole novel in a box, not knowing you’ve gone over the limit until you stop typing and (in the case of this component) wait for the delayed feedback to tell you. It’s especially problematic for fast typers. Having to go back and see where to edit and cut content is a pain, so they’d rather  just be prevented from typing with some audible feedback. They still want the feedback of how many characters left and if they have gone over.

* The screen magnification user needs more visual affordance when she’s gone over the limit by outlining the box in red and/or stopping her from typing (her expectation).  She didn’t notice that she went over the limit and did not notice the little white hint box saying she went over the cutoff.

# Components that performed well
## Accordion
Though it seemed like the accordion was not well placed in the prototype itself (“instructors wanted” on the sign in page seemed weird to people), most understood that it was a collapsed thing that they could interact with to see more information.

## Step indicator
Performed well for 4 out of 5 participants. They felt it oriented them well to what step they were at in the form and felt they could anticipate how much was left.

# More research is needed

## Links styled as buttons

## Banner
2 users were confused by the banner component.
* U7 confused it for a header. She said “I was thinking then that might be more menu options. Because usually any buttons like that that are collapsed at the top of the page like that are usually menu, navigation things.”
* U4 (has some vision) commented that it was another example of something labeled as a button that wasn’t a button. Looks more like a dropdown menu/combobox, or a link.

