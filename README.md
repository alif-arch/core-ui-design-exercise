# Designing a donut card with CORE UI

A case study by Alif Ishmam. It covers one donut chart card, designed for a concept Epsilon PeopleCloud dashboard using the CORE UI v22.1.0 design system. There was no CORE UI Figma library to start from, so I rebuilt the foundations from the docs and Storybook, built one card by hand, then scaled it to 24 variants (4 sizes × 6 states). The deck walks through that process, along with the card's usage guidelines, motion and accessibility.

- **Live case study:** https://alif-arch.github.io/core-ui-design-exercise/
- **Figma file:** https://www.figma.com/design/oyRdRL9aQgBa4i4IXeIrhe/Epsilon-Design-Test?node-id=1-15
- **CORE UI docs:** https://coreui.epsilon.com/

![The donut card, Wide size: campaign spend by channel, with the accent rule, campaign eyebrow, total in the center and a legend table](img/readme-card.png)

The live version is interactive. You can drill into a channel, switch states and breakpoints, replay the motion at quarter speed, and view it in Light or Dark mode, on desktop or on a phone.

---

Built as a single `index.html` with no build step, plus the images in `img/`. It's hosted on GitHub Pages from `main`, so every push republishes the site.
