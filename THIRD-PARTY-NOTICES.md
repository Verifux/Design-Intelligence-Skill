# Third-party notices

**Nothing in this repository is vendored or redistributed.** Every skill is original work, and the six-stage stack runs end to end on the skills shipped here with no peer dependency required. Two skills name external tools as optional pairings, covered below, neither of which you have to install for the stack to work.

## Sources cited in the skills

`evidence-led-frontend` cites measured observations from live public websites (Benjamin Creative, PZ Studio, Media.Monks, Red Collar) and names four public galleries (Awwwards, Dribbble, CSS Design Awards, Mobbin) as research sources.

Those citations are original measurements: font families, computed display sizes, and colour values extracted from the rendered pages with a script. No assets, markup, stylesheets, or copy from any of those sites are reproduced here, and none of the cited sites are affiliated with or endorse this project.

`jury` cites the Awwwards professional jury rubric (design, usability, creativity, technical, experience) as the methodology its scoring dimensions are modelled on. No Awwwards code, markup, or submission mechanism is used; the skill applies the published rubric's shape to your own verification workflow.

## Optional pairings named, not vendored

README.md names [`juliobsz/skills`](https://github.com/juliobsz/skills) (the `/awwwards` site-generator skill) as an optional S2-Alt pairing for full-stack generation from a single-line brief. `audit-snapshot` names [`impeccable`](https://github.com) as an optional complementary tool for AI-slop, buzzword, em-dash, and contrast checks it already covers well. Neither is vendored, installed, or required: both are named so you know what else exists if you want it, and neither project is affiliated with or endorses this one.

## History

Earlier versions pointed users at third-party skills and tools (taste-skill, 21st.dev, Refero, scroll-world, a frontend toolkit, and others) as optional peer dependencies at various stages. Version 1.4.0 removed those pointers. The stages were then carried entirely by the original skills in this repo, so there was nothing external to install and nothing redistributed. Version 1.2.0 had already replaced the last two vendored skills with the original `evidence-led-frontend`. Version 1.6.0 reintroduced one optional external pairing (juliobsz/skills); version 1.7.0 added a second (impeccable), both named rather than vendored, per the same rule.
