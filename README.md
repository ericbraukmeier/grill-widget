# grill-widget

Darstellungscode für Verhör-Runden des Skills grill-me als Inline-Widget in Claude.
Enthält nur Code, keine Inhalte. Einbindung über jsdelivr, immer auf einen festen Commit:

```html
<div id="grill"></div>
<script src="https://cdn.jsdelivr.net/gh/ericbraukmeier/grill-widget@<commit>/grill.js"></script>
<script>GrillMe.render({ r: 1, q: [ … ] })</script>
```

Datenformat: siehe Kopfkommentar in `grill.js`.
