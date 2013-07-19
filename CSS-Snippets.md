CSS snippets for implementing specific fixes, that aren't worthy of being in the core of the starter theme, but may be sometimes needed. Add more as you come up with them.

### Three column support
(Soon)

---

### Embedded Gists
This stops `<pre>` and `<div>` elements within the Gist markup from having spaces `::after` the elements (needed), and also sets a more sensible line-height (optional).
```css
/* Embeded Gists */
.line-pre::before,
.line-pre::after,
.line::before,
.line::after {
	content: '';
}

.line-number,
.gist .line-data > .line-pre {
	line-height: 1.2;
}
```

---

### Two column layout with flexible content area, static sidebar

This is useful in the event your client has something in the sidebar area (ads, etc) that does not scale down. It lets you have a fluid layout, but keep a fixed sidebar width. For example, see [Leites Culinaria](http://leitesculinaria.com/).

(Soon)
