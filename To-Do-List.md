**Disclaimer:** Planned enhancements are listed here. Note that plans may change.

## Chart control

* [ ] Support for string tags of values (both axis)
* [ ] Custom-draw support. (Probably only `CDRF_PREPAINT` and `CDRF_POSTPAINT`, no per-item draw stages as otherwise it would become incredibly complex)
* [ ] Support for tooltip contents customization.

## Expand control

* [ ] Animation timeout should not be hard-coded. (It might be derived from double-click period, see http://blogs.msdn.com/b/oldnewthing/archive/2008/04/23/8417521.aspx)
* [ ] Animation frame-rate should not be hard-coded. (It should be automatically-tuned depending on HW and how long it takes to do a single frame of the animation)

## Grid control

* [x] Custom-draw support
* [x] Support for standard notifications (`NM_CLICK`, `NM_DBLCLK`, `NM_RCLICK`, `NM_RDBLCLK`, `WM_CONTEXTMENU`)
* [ ] Hit-testing support
* [ ] Support for resizing columns and rows with mouse dragging
* [ ] Single-cell, region, column or row selection
* [ ] Keyboard events handling (scrolling, change of selection)
* [ ] Support for copy&paste operations
* [ ] Cell editing

## HTML control

* [ ] Context-menu customization support
* [ ] Cooperation with HTML forms

## Mditab control

* [ ] Better rendering with Direct2D/GDI+ (based on xdraw.c). (We need much better look; we also need alpha channel for glass support.)
* [ ] Glass support
* [ ] Better item scrolling. (Holding mouse down on a scroll button should do smooth scrolling as long as mouse is down)
* [ ] Item drag&drop support
* [ ] Item reordering support. (I.e. drag&drop within the single control)
* [ ] Support for tooltips

## Treelist control

* [ ] Incremental search support
* [ ] Item checkboxes
* [ ] Item/subitem editing

## Ideas for new controls

* Advanced edit control: Good enough as a core for a text editor, with syntax coloring, with SublimeText-like navigation pane, multi-cursor support, etc.
* Advanced static text for non-trivial texts with support for some text formatting (bold, italic, colors, multiple fonts), paragraph justification support, link support.
* Embeddable/floatable panel.
