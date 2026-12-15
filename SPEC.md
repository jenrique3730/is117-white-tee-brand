# Brand Studio decisions

This file records the current proposal and implementation state. The learner confirmed the SIDEQUEST name and campus creative audience on Dec 15, 2026. Visual style and brand personality are AI proposals, not validated customer research. See [LEARNING.md](LEARNING.md) for the short learner evidence record.

## Current stage

- Stage: SIDEQUEST name and campus creative audience confirmed; styling-led storefront and research record pushed to the draft PR; visitor test and human review pending.
- Feature: `BRAND-001` — first branded storefront, paired hero studies, and live style guide.
- GitHub repository: https://github.com/jenrique3730/is117-white-tee-brand
- Issue: https://github.com/jenrique3730/is117-white-tee-brand/issues/1
- Feature branch: `1-brand-001-first-branded-storefront-and-live-style-guide`
- Pull request: Draft PR #2: https://github.com/jenrique3730/is117-white-tee-brand/pull/2. It is not merged; no human review yet. Formatting, lint, and seven server tests pass. Playwright cannot launch Chromium in this environment due to macOS Mach port permissions.

## Product boundary

The same plain white short-sleeved T-shirt illustration appears throughout. The starter specifies sizes S, M, L, XL and an illustrative $28 demo price. It supplies no verified fabric, fit, sourcing, sustainability, shipping, or production facts. The selector and temporary demo bag remain; no payment, checkout, accounts, or persistence are implemented.

## Audience hypotheses — primary learner-selected, not validated

| Tiny card                      | Primary                                                                              | Secondary                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| Person in a concrete situation | Campus creatives using a plain tee as a base for self-expression (learner-confirmed) | Student seeking a simple, no-fuss tee for class (comparison hypothesis)    |
| Goal or meaning                | Use a plain tee as a base for self-expression (learner-confirmed)                    | Find a simple tee for class without styling effort (comparison hypothesis) |
| Concern                        | Not chosen yet                                                                       | Not chosen yet                                                             |
| What page should help decide   | Not chosen yet                                                                       | Not chosen yet                                                             |
| Evidence                       | Learner-confirmed audience hypothesis; not validated with a visitor                  | Comparison hypothesis; not validated                                       |

## Early brand brief — name learner-selected; other choices AI proposals

| Decision                  | Proposal                                                                                                                                                                                            |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Brand name                | SIDEQUEST (learner-confirmed)                                                                                                                                                                       |
| One-sentence promise      | AI proposal pending learner choice                                                                                                                                                                  |
| Archetype                 | Creator — brand character, not customer type                                                                                                                                                        |
| Voice traits              | Playful, experimental, open (AI proposal)                                                                                                                                                           |
| Example line              | “A plain starting point. Your styling, your direction.” (AI proposal)                                                                                                                               |
| Predicted visitor benefit | A campus creative can see the plain shirt, available sizes, and a styling invitation without mistaking the mockup for a verified product offer. This is a design rationale, not a measured outcome. |

## Visual decision — AI proposal

Shared preview offer:

- Headline: “A white tee. A clear point of view.”
- Support: “One familiar piece, presented with intention. See what’s shown, choose a size, and decide if it belongs in your everyday uniform.”
- Action: “Explore the T-shirt”

| Direction     | Reference and implementation                                                                                                                                                                            | Intended effect and risk                                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Modernist     | V&A discussion of modernism and the functional, restrained Dell-Lampe Type K by Christian Dell (1929). Translated into an ordered grid, quiet rules, open space, sans-serif display, and a warm accent. | May support quick scanning for a student seeking a simple class basic. Risk: too restrained can feel clinical or generic.                |
| Postmodernist | V&A discussion of postmodernism and the playful Super lamp by Martine Bedin for Memphis (1981). Translated into a shaped panel, oversized numeral, expressive serif, and warm contrast.                 | May feel expressive to someone who sees basics as a styling canvas. Risk: decoration can compete with the object or reduce scan clarity. |

References: [V&A — What was modernism?](https://www.vam.ac.uk/articles/what-was-modernism) and [V&A — What is postmodernism?](https://www.vam.ac.uk/articles/what-is-postmodernism). The research page treats the postmodernist study as the current styling-led proposal because the confirmed audience uses a plain tee for self-expression. It remains an untested design hypothesis.

Original logo: `public/assets/sidequest-logo.svg`, a custom SVG wordmark using `currentColor`; shown on the storefront and at small and one-color sizes in the style guide. Actual visitor review at intended size remains pending.

Shared implementation: `public/styles.css` and the SVG asset are used by the storefront, style guide, and paired studies.

## Ethical persuasion — AI proposal

| Principle   | Actual implementation                                                                                           | Visitor benefit / factual support                                                                   |
| ----------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Reciprocity | A free styling note: “Try it beneath an open overshirt, or let it stand alone.” No signup or purchase required. | Offers an immediate styling idea without an exchange; it makes no performance claim.                |
| Unity       | “For people who dress by their own rules.”                                                                      | Invites self-identification without invented membership, customer counts, reviews, or endorsements. |

## Checks and observations

- Retailer observations were checked against the linked original UNIQLO, Nike, and Gymshark pages on Dec 15, 2026. These pages do not validate the audience assumption.
- `npm run check`: formatting, lint, and 7 server tests pass; 10 Playwright tests fail to launch because macOS denies Chromium Mach port access.
- The learner has not reported a visitor test, keyboard/mobile observation, or a keep/revise decision. GitHub Pages is not configured; the public deployment URL returns 404.
- This evidence is not customer research, proof of conversion, or proof of full accessibility.

## BRAND-001 evidence

| Spec ID   | Files                                                                                                                                                            | Issue / PR                                                                                                                                              | Actual checks and observations                                                                                                                                                         |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BRAND-001 | `public/index.html`, `public/research.html`, `public/styles.css`, `public/styleguide.html`, `public/explorations/index.html`, `public/assets/sidequest-logo.svg` | [Issue #1](https://github.com/jenrique3730/is117-white-tee-brand/issues/1); [draft PR #2](https://github.com/jenrique3730/is117-white-tee-brand/pull/2) | Research page and name update pushed on branch. Formatting, lint, and server tests pass; browser automation blocked by Chromium launch permission. Peer test and human review pending. |

## Later

No next feature selected. Complete learner review and a verified feature PR before treating BRAND-001 as kept.
