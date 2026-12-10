# CORE UI design exercise: Campaign spend donut card

A data card for Epsilon's CORE UI design system. It shows campaign spend by channel as a donut chart with a table, and two channels (Email and Paid Social) drill down into their breakdowns.

![The donut card in a PeopleCloud-style dashboard](img/showcase.png)

## Links

- **Live case study:** https://alif-arch.github.io/core-ui-design-exercise/
- **Figma file:** https://www.figma.com/design/oyRdRL9aQgBa4i4IXeIrhe/Epsilon-Design-Test?node-id=1-15

## What's in it

**Figma**
- **Foundations:** CORE UI colors, type, spacing and radius rebuilt as variables, with Light and Dark modes.
- **Components:** Button, Checkbox, Input and Select, with every state in light and dark, built as variants and properties.
- **Card building blocks:** Title lockup, donut chart, table rows, legend, footer and messages.
- **Donut card:** 24 variants covering 4 sizes (xlg, lg, md, sm) and 6 states (rest, hover, drilled, loading, empty, error).
- **Usage guidelines, motion and accessibility:** When to use the card, how it moves and the WCAG 2.2 AA audit.

**Prototype (this repo)**
- A dashboard showcase with a scripted demo of the card in context.
- A playground for trying the card yourself: switch state, breakpoint, footer and data set, drill in, and open the table view.
- How-it's-made slides covering process, usage guidelines, a motion spec with timings, and the accessibility fixes.
- Light and dark mode, keyboard and screen reader support, and a reduced-motion fallback.

## Sample data

| Channel | Spend | Breakdown |
|---|---|---|
| Email | $100K | Promotional $55K, Newsletter $30K, Triggered $15K |
| Paid Social | $75K | Meta $35K, TikTok $25K, LinkedIn $15K |
| Display | $50K | No breakdown |
| Search | $25K | No breakdown |
| **Total** | **$250K** | |

## Run it locally

No build step. Clone the repo and open `index.html` in a browser.

## How it was made

I designed the components and the card in Figma. I used Claude to read the CORE UI docs and Storybook so the tokens matched the live code, and to help code the prototype. I made the design decisions and reviewed every rule and state against the component. The case study covers this process in more detail.

---

Made by Alif Ishmam for a design exercise, December 2026. This is not an official Epsilon product. Epsilon and CORE UI belong to Epsilon.
