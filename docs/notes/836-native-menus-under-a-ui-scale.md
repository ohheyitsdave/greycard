# §836. Native menus under a UI scale (2026-12-08)

A UI scale other than 100 (Settings, Interface, §377) put the window's
menus off where they were asked for on a Mac and on Windows. At 90 the
toolbar's Fit menu under the Studio themes opened past the window's
right edge; the same menu at the foot of the right panel under the
other themes opened low, by less, since the error grows with the
distance from the window's top left corner.

The menus are muda's, the system's own. Slint hands muda the position
it was asked for in its logical pixels, and muda reads it as the
system's points (`show_context_menu` in the winit backend's
`muda.rs`). Under a UI scale one of Slint's pixels is the scale's share
of a point, so a position of 1000 at 90 lands at 1000 points where 900
was meant. §377 found the same mistake there and left it out of the
patch to Slint, which carried only the window's size and position.

Every menu greycard opens goes through `ContextMenuArea.show` with
`enabled: false` on the area, so the fix is in one place in Slint terms:
`NativeMenu.at` in `controls.slint` turns a position asked for, at an
area's place in the window, into the points muda wants, the window's
position times the scale less the area's place, and every `show` call
asks through it. The scale is the one the window started at
(`ui-scale-started`), which is the one in force until the next start.
On Linux the menus are Slint's own, drawn in its pixels, and the
position passes as it was. At 100 the sum is the position itself.

The right fix is in Slint's backend, converting at the window's scale
factor before muda sees the position, as §377's patch does for the
window. When a Slint release has it, `NativeMenu.at` comes out.

A second fault showed once the scale was mended, at 100 as at 90: the
menus opened from a button (Fit, Import..., Help, Sort, the archive
and rejects buttons, the masks' Landscape and People, the white
balance presets) asked for their place from the button's corner, but
their `ContextMenuArea`, 0 by 0 px with no place of its own, sat in the
button's middle, where Slint puts a child it is not told where to put.
Every such menu opened half the button's width to the right and half
its height lower than meant: the Fit menu, 82 by 24, 41 px right and
12 down. Each area now sits at its button's corner (`x: 0; y: 0`), as
the masks panel's own menu already did. The menus placed at a pointer
measure from the area itself and were not off.

