[![Radiant UI · A React design system for custom websites by Jeremy Cox](assets/brand/cover.png)](https://radiant-ui.com/)

**[Explore the components](https://radiant-ui.com/#components) · [Read the engineering notes](engineering.md) · [Explore the browser tests](testing.md) · [View releases](https://radiant-ui.com/overview/changelog/)**

I’m [Jeremy Cox](https://www.linkedin.com/in/jeremycoxdev/). I built Radiant to keep the parts of a website that should behave consistently across projects while giving each site room to look different. The documentation site is itself built with Radiant.

I designed the component APIs, styling system, layouts, documentation and release workflow. I use Base UI for interactive primitives and the shadcn CLI to deliver selected source files to authorized projects.

## One card, three visual identities

The three cards below use the same composition. The first uses the neutral defaults, the second follows the Radiant theme, and the third has a custom palette, typography and shape. [Switch the documentation theme](https://radiant-ui.com/handbook/theming-with-tokens/) and watch which card changes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/theme-dark.png">
  <img src="assets/screenshots/theme-light.png" alt="The same card with neutral, Radiant and custom green styling, including different type and button shapes.">
</picture>

## When a sidebar becomes a row

[Open the responsive tabs](https://radiant-ui.com/components/tabs/#sidebar-spans). Focus the first tab in the print example. On a wide screen, press ↓. Narrow the window below 768 pixels and try → instead. Press Enter to select the focused tab.

| Wide viewport | Narrow viewport |
| --- | --- |
| ![Vertical tabs beside a print instruction](assets/screenshots/wide-light.png) | ![Horizontal tabs above the same instruction](assets/screenshots/narrow-dark.png) |

Changing the CSS alone would leave keyboard users navigating in the wrong direction. [See the checks on either side of the breakpoint](testing.md#responsive-tabs).

## Three more things to try

| Try it | What to look for |
| --- | --- |
| [Start a video with Space](https://radiant-ui.com/components/video-facade/) | The player takes the poster’s place. Keyboard focus has somewhere to go when the play button disappears. |
| [Resize a grid of three cards](https://radiant-ui.com/layout/grid/#allowed-columns) | The cards can go straight from one column to three, avoiding a lone card on the second row. |
| [Review a component update](https://radiant-ui.com/overview/changelog/) | Each component has a version. A project can compare its local changes before adopting an update. |

## Inside the system

| Layer | What I built |
| --- | --- |
| React and TypeScript | Component contracts, layout primitives and composition patterns on top of Base UI |
| CSS Modules and design tokens | Scoped styles, neutral defaults, optional light and dark themes, and section-level overrides |
| Next.js and Shiki | Interactive documentation with live previews and copyable usage examples |
| Private registry | Authenticated delivery through Cloudflare Workers, component dependencies and independent version checks |
| Playwright and axe-core | Browser interactions, visual comparisons, automated accessibility checks and documentation tests |

**[Browse every component](catalog.md) · [Follow a component from development to installation](engineering.md) · [Connect on LinkedIn](https://www.linkedin.com/in/jeremycoxdev/)**

The demos and documentation are public. Radiant’s implementation and registry downloads are private. This portfolio contains only writing and images. [Usage terms](LICENSE)
