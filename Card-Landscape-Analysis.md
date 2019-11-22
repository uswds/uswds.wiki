# Guidance and Principles

## [Material Design](https://material.io/components/cards/)
Cards contain content and actions about a single subject.

[[/images/Cards_-_Material_Design.png|Example of card from Material Design|width=400px]]

### Usage
* Cards are surfaces that display content and actions on a single topic.
* They should be easy to scan for relevant and actionable information. Elements, like text and images, should be placed on them in a way that clearly indicates hierarchy.

### Principles
* Contained: A card is identifiable as a single, contained unit.
* Independent: A card can stand alone, without relying on surrounding elements for context.
* Individual: A card cannot merge with another card, or divide into multiple cards.

## [Boostrap](https://getbootstrap.com/docs/4.3/components/card/)
A card is a flexible and extensible content container. It includes options for headers and footers, a wide variety of content, contextual background colors, and powerful display options.

[[/images/Cards_-_Bootstrap.png|Example of card from Bootstrap|width=326px]]

## [Salesforce Lightning](https://lightningdesignsystem.com/components/cards/)
Cards are used to apply a container around a related grouping of information.

### Accessibility
Cards should use an underlying `<article>` element to maintain usability for some screen reader users.

[[/images/Cards_-_Lightning_Design_System.png|Example of card from Salesforce Lightning|width=600px]]

## [Shopify Polaris](https://polaris.shopify.com/components/structure/card)
Cards are used to group similar concepts and tasks together to make Shopify easier for merchants to scan, read, and get things done.

[[/images/Card_-_Shopify_Polaris.png|Example of card from Shopify Polaris|width=600px]]

### Usage
* Use headings that set clear expectations about the card’s purpose
* Prioritize information so the content merchants most need to know comes first
* Stick to single user flows or break more complicated flows into multiple sections
* Avoid too many call-to-action buttons or links and only one primary call to action per card
* Use calls to action on the bottom of the card for next steps and use the space in the upper right corner of the card for persistent, optional actions (such as an Edit link)

### Notes
* They include content guidance, but there is not much about it specific to cards.

Interesting perspective on accessible card components [here](https://inclusive-components.design/cards/).

# Other Gov Sites
- [US Patent & Trade](https://uspto.github.io/designpatterns/1.x/docs/patterns/cards.html)
- [SBA](https://ussba.github.io/certify-design-system-documentation/patterns/card-patterns.html)

The cards above use divs rather than `<article>` or `<section>`. If they're *truly* standalone they could benefit from markup like:
```
article.card
  header.card__header
  div.card__body
  footer.card__footer
```

# Design and code 

- TK
- TK