# ModularDropdown

The common ClientStack dropdown shell extracted from ModularGrid. Native ES module,
no framework runtime, no third-party dependencies. Use the published sibling
`assets/modulardropdown/index.js` and `styles/modulardropdown.css` through the
existing asset resolver when loading directly. ClientStack library consumers import
relative to their own deployed location. No runtime path detection or alternative
loader is used. The development source is copied byte-for-byte by
`sh ../../deploy-modular-dropdown.sh` from this directory.

## Contract

`attachFloatingDropdown(owner, { summary, menu, preferredAlign, preferredVertical, mountRoot, onToggle })`
attaches an existing native `details`/`summary` or a wrapper and button with an
existing menu DOM node. The caller supplies localized labels, accessible names,
content, state and action callbacks. `preferredAlign` is `start` or `end` (default).
`preferredVertical` is `auto` (default) or `up` to prefer space above the trigger.
The same floating positioner clamps height to available space and repositions
after menu content changes.
Omit `mountRoot` for viewport floating; provide a positioned, unscaled container
(e.g. a translated modal) to keep the menu within that container and focus scope.
The menu is moved into the containing fullscreen element when appropriate.
`onToggle(open)` receives connected-owner changes only. `setFloatingDropdownOpen`
and `isDropdownOpen` operate on the same owner. `cleanupDetachedFloatingDropdowns`
removes obsolete mounted menus; detached owners do not overwrite consumer state.
`appendMenuActionContent(button, label, iconNode)` renders a translated label and
optional caller-owned decorative DOM icon. Existing `mg-dropdown`,
`mg-dropdown-summary`, `mg-dropdown-menu`, `mg-menu-action` and floating state
class names remain shared CSS hooks, not a second grid implementation.

The content can contain arbitrary native controls, including tabs and form fields.
The library does not implement sort, pin, filters, export, chatbot modes or user
preferences. Grid rendering/reopening belongs to ModularGrid. No storage or
authorization is performed. Native controls retain keyboard interaction; Escape
closes the dropdown and restores trigger focus.

## Tests

The consuming ModularGrid browser smoke suite exercises ordinary actions,
header menus, filtering, column visibility and export tabs. The launcher
`tests/preferences-browser-test.py` exercises both copies, arbitrary checkbox
content, Escape/focus, selection and scoped positioning on narrow/wide viewports.
Run the standalone tests from the corresponding ClientStack development folders.
