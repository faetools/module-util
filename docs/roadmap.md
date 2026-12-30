# Roadmap

Work not yet done in this module.

- **Decide whether this module stays.** `nested-inner` and `type` have moved to
  module-helpers, and the nodes to module-html-nodes, which parses HTML too.
  What is left are the maps.
- **Tell `data-href` from `href`.** An attribute with a dash is stored under
  what comes after the dash, so `data-href` replaces the `href` of a link.
- **Name `<br/>` correctly.** An element closed in its start tag, without a
  space before the slash, gets the name `br/`.
