The component maturity scale is a way to indicate the level of robustness of any component or asset within the Draft U.S. Web Design Standards. Best practices for agile delivery include releasing software incrementally, before it’s perfect. We can (and should) release new items in the Standards following this principle, and each component should be assessed independently of every other component or the library as a whole.

We should also clearly communicate the robustness of each new pattern to the folks using it by displaying the maturity level in the UI for each particular component and indicating the maturity in release notes and other documentation.

The draft design [contribution guidelines](https://github.com/18F/web-design-standards/blob/staging/CONTRIBUTING.md) help define the activities that help move a component from one maturity level to the next. 


This system is inspired by: http://usajobs.github.io/design-system/getting-started/#maturity (who outline a maturity scale of their own in Getting Started and who use these labels on the individual component page).


## Hypothesis
### Definitions of done
* The user need has been identified, but the approach to solving the problem has not yet been decided
* The core team has decided to tackle this UI pattern
* The pattern has been listed in the public roadmap

### Next level: Proposed


***


## Proposed
### Definitions of done
* Includes everything from the hypothesis phase and:
  * Identifies what user need the pattern solves
  * Lists alternative patterns that support this user need (along with reasons why the submitted pattern is the best choice)
  * Includes a rendering of the design: a wireframe, design mock-up, interaction pattern, prototype, or (link to) a finished pattern
  * Describes of any primary or secondary research that supports this pattern (include who you tested with, what kind of research was conducted, and links to any supporting documentation including interview protocols, prototype used, etc).

###Next phase: alpha


***


## Alpha
### Definitions of done
* Includes what is included in proposed and has been reviewed by the design team:
  * The pattern has passed all heuristic assessments
  * No secondary research that would explicitly reject the pattern has been surfaced (and/or secondary research supporting the pattern has been attached)

### Next phase: beta

***

## Beta
### Definitions of done
* Includes everything in proposed and alpha stages as well as:
  * Pattern is generally usable for people with relatively ‘normal’ digital literacy on multiple devices
  * Pattern works in multiple configurations with other components in the standards
  * First draft of documentation has been written
  * Pattern is available in beta in the web design standards

### Next phase: recommended

***

## Recommended
### Definitions of done
* Includes everything in proposed, alpha, and beta stages as well as:
  * Pattern has been proven to be easy to use for people with multiple disabilities (blind, low vision, cognitive disabilities, motor disabilities, low language and low digital literacy) on multiple devices.
  * Documentation is complete, including context of use rationale.
  * Pattern has been in beta for [period of time] and external teams report few problems using it

### Next phase: deprecated

***

## Deprecated
### Definitions of done
* Pattern has been removed from the pattern library and design stencils
* Pattern has been marked deprecated in release notes

### This is the end of the line, folks.
