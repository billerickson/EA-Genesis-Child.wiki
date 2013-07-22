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

I use it frequently on sites, because it saves me time from having to deal with any widgets the break or scale down incorrectly when using a % width on the sidebar area.

The implementation below will work for 2 column layouts, it won't work with 3 columns, at least not without more tweaking.

First, the sidebars need to be repositioned outside the `content-sidebar-wrap`.

```
// Remove sidebar from default position
remove_action( 'genesis_after_content', 'genesis_get_sidebar' );

// Re-add sidebar in new location
add_action( 'genesis_after_content_sidebar_wrap', 'genesis_get_sidebar' );
```

Now we adjust the CSS. The CSS below is for a sidebar area that is 290px with a 25px gutter between the content.

```css
.content-sidebar .content-sidebar-wrap {
	float: left;
	width: 100%;
}

.sidebar-content .content-sidebar-wrap {
	float: right;
	width: 100%;
}

.content-sidebar .content {
	margin-right: 290px;
	padding-right: 25px;
}

.sidebar-content .content {
	margin-left: 290px;
	padding-left: 25px;
}

.content {
	float: none;
}

.sidebar-primary {
	float: left;
	width: 290px;
	margin: 0 0 0 -290px;
}

.sidebar-content .sidebar-primary {
	float: right;
	margin: 0 -290px 0 0;
}
```