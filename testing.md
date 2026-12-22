[← Radiant UI](README.md) · [Engineering notes](engineering.md)

# How Radiant checks interface changes

A screenshot shows where a tab list sits. Browser tests check what happens when someone presses an arrow key, selects a panel or resizes the window.

## Responsive tabs

[Try the sidebar example](https://radiant-ui.com/components/tabs/#sidebar-spans). The Playwright suite checks the same control at two widths a pixel apart.

| Viewport | Layout | Expected keyboard behavior |
| --- | --- | --- |
| 767 px | A horizontal row above the panel | Right moves focus forward. Left returns it. |
| 768 px | A vertical list beside the panel | Down moves focus forward. Up returns it. |

The test also constrains the available space inside the page. The list has to stay usable when a component sits in a narrow parent on a wide screen. Separate checks cover disabled tabs, scrolling a focused tab into view and selecting a panel with Enter.

## When the focused control disappears

[Video facade](https://radiant-ui.com/components/video-facade/) starts with a poster and a play button. On activation, the button leaves the page. Browser tests check that the player appears once and that focus moves to it or its frame. With a custom player that loads later, the frame provides a focus target.

A separate concern is loading cost. Deferring the player does not defer an SDK imported by the page itself. The guide explains what the integrating team still needs to load on demand.

## Checks beyond a single interaction

| Risk | How the suite checks it |
| --- | --- |
| A style change affects another component | Visual baselines and scoped theme checks in light and dark modes |
| A documentation example stops compiling | TypeScript checks against the examples readers can copy |
| Navigation points to a missing section | Browser checks for internal links, anchors and page metadata at desktop and phone widths |
| A component update goes unnoticed | Registry checks for changed files and dependencies without a version change |
| A private download becomes public | Anonymous access checks on representative registry items |

Automated accessibility checks catch a subset of issues. The finished page still needs review with a keyboard and assistive technology, actual content and the site’s final colors.

[Read the page-level checklist](https://radiant-ui.com/overview/accessibility/) · [Explore the full catalog](catalog.md)
