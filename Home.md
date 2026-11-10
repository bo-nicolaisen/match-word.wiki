# Match Word wiki

Match Word lets you drag technical terms onto a screenshot of a landing page. Each term becomes a sticker you can move later. It is built with vanilla JavaScript ES modules, an MVC structure and atomic design.

## Pages

- **[Components](Components)**: every atom, molecule, organism, template and page, with props, CSS classes, tokens and accessibility notes.
- **[Modules](Modules)**: core helpers, models, views, controllers, the entry point and the data files (the MVC side).
- **[Design Tokens](Design-Tokens)**: all CSS custom properties, their values, where they are used, and the rules for using them.

## Quick links

- [README](https://github.com/bo-nicolaisen/match-word#readme): how to run the app and how to add subjects and screenshots
- [`assets/data/terms.json`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/data/terms.json): subjects and terms
- [`assets/css/tokens.css`](https://github.com/bo-nicolaisen/match-word/blob/main/assets/css/tokens.css): token source
- [`assets/js/components/`](https://github.com/bo-nicolaisen/match-word/tree/main/assets/js/components): component source

## Keeping the wiki in sync

The wiki is a separate Git repository (`match-word.wiki.git`). **The wiki is the source of truth.** Every component, module, token and data file must be documented here. Update the matching page in the same piece of work as the code change. The workflow rules are in [`CLAUDE.md`](https://github.com/bo-nicolaisen/match-word/blob/main/CLAUDE.md).
