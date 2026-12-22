[← Radiant UI](README.md) · [Component index](catalog.md) · [Testing](testing.md)

# How a component reaches a website

A developer needs to answer three questions before accepting an update. What will it bring into the project? What has changed? Will it overwrite work specific to this site?

I designed Radiant’s distribution workflow around those questions.

```mermaid
flowchart TD
    A[React components and design tokens] --> B[Documentation build]
    B --> C[Public examples and guides]
    A --> D[Version and dependency checks]
    D --> E[Private component registry]
    E -->|Authorized installation| F[Selected files in the project]
    F --> G[Website build]
```

## What belongs in a component?

Consider a dialog. Base UI provides the interaction primitives. Radiant gives the parts a visual treatment and a consistent way to compose them. The site author still has to write a meaningful title, label the controls and decide where the user should return after an action.

Keeping those responsibilities visible helps explain both the [composition guide](https://radiant-ui.com/handbook/composition/) and the [accessibility checklist](https://radiant-ui.com/overview/accessibility/). The checklist follows the work all the way to the page a visitor will use.

## How much should a project take?

An authorized developer selects a component through the shadcn CLI. The installation brings in the files it needs. For example, Section uses Container, and the shared styling foundation supplies the tokens. The project can start with neutral styling, add the optional Radiant theme or supply its own brand values.

CSS Modules keep component rules local. CSS custom properties let a site change a shared value at the page level or inside one section. That makes it possible to embed a distinct campaign section without redesigning every button on a page.

[Compare styling choices](https://radiant-ui.com/handbook/styling/) · [Explore the tokens](https://radiant-ui.com/handbook/token-reference/)

## Why copy files?

The running site has no dependency on the Radiant registry. The project can review and adapt installed files locally within its permissions. The cost of that independence is that later improvements have to be reconciled with local edits.

I give each item its own version and stamp it on installation. The build records the files and dependencies associated with each version. A check flags a changed item whose version stayed the same. The [changelog](https://radiant-ui.com/overview/changelog/) explains which changes are optional and which related files need to move together.

For example, adding the ability to skip a two-column state in Grid left existing layouts alone. A developer can try the new behavior on a single three-card section before adopting it elsewhere.

## Where public access ends

The documentation shows rendered behavior, design choices and usage examples. Registry downloads require authorization. Seeing how to use a component does not grant permission to install or redistribute its implementation.

[Try Grid](https://radiant-ui.com/layout/grid/#allowed-columns) · [Read the verification notes](testing.md)
