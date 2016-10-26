> **This document is a draft, and may be subject to heavy revision!**

### Table of contents
1. [Web standards](#web-standards)
1. [Progressive enhancement](#progressive-enhancement)
1. [Performance](#performance)

## Web standards
Whenever possible, we will embrace any relevant web standards, namely:

1. [HTML(5) living standard][HTML]: the markup that defines web documents and their content
1. [Cascading Style Sheets (CSS)][CSS]: the language that determines the visual appearance and layout of web documents
1. [JavaScript][]: the language that drives interactive and otherwise scripted behaviors of web documents
1. [Accessible Rich Internet Applications (ARIA)][ARIA]: a standard set of HTML conventions and patterns for ensuring document accessibility for differently abled users

## Progressive enhancement
The design system should favor patterns and solutions that function as intended in less compliant or otherwise "competent" environments (such as older, non-compliant web browsers; or on smaller screens), and provide improved user experiences in newer, more compliant, or otherwise "better" ones. Some tactics for progressive enhancement include:

#### Mobile first design
[Mobile first] design optimizes for smaller screens then successively enhances (or otherwise modifies) designs for larger screens.

#### JavaScript Polyfills
[Polyfills][polyfill] make it easier to write browser JavaScript by "upgrading" browser APIs to be more compliant with web standards (see [above](#web-standards)). Browsers that cannot be upgraded are served simpler—**but fully accessible**—versions of the requested content.

## Performance
Government web sites should load and respond quickly. We can provide best practices for performant web pages and sites, and advice or tools for measuring and improving page load times and user interactions.

[HTML]: https://html.spec.whatwg.org/
[ARIA]: http://w3c.github.io/aria/aria/aria.html
[CSS]: https://www.w3.org/Style/CSS/
[JavaScript]: https://www.w3.org/standards/webdesign/script
[polyfill]: https://en.wikipedia.org/wiki/Polyfill
[mobile first]: http://www.lukew.com/resources/mobile_first.asp