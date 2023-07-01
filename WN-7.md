# Hidde de Vries

> Wednesday 19-04-2023

Modal mischief and dialog dilemmas

Hidde de Vries is a freelance professional working with the Dutch government, Mozilla, and W3C. He shares his insights and expertise on his blog [Hidde.blog](https://hidde.blog/).

## Terminology
- **Modal**: The only interactive element on a page, while the rest of the page remains inert. Focus remains within the modal.
- **Non-modal**: Interactive elements that allow interaction with the rest of the page.
- **Chat widgets**: Often non-modal.

Hidde advises to use modals sparingly and only for important actions.

## Light vs Explicit Dismiss
- **Light**: The modal automatically hides when clicked outside the element.
- **Explicit**: Dismissal is triggered by clicking an "x" button.

## Z-index vs Top Layer
- **Z-index**: Determines the stacking order of elements.
- **Top layer**: Elements that are on top of everything else, such as full-screen content, dialogs, and popovers.

The backdrop serves as a layer behind the element.

## Keyboard Focus Trap
It is essential to prevent the focus from exiting a component when using the Tab key. This should always be temporary.

## Patterns

### Dialog
1. HTML element
2. `role="dialog"`
3. The word "dialog" itself.

A dialog is a component that contains an action, usually presenting options like "yes" or "no" or opening a new file.

### Modal
- Outside the inert area
- Top layer
- Closes when pressing the "esc" key

### Non-modal
- Not inert
- No top layer
- May close when pressing the "esc" key

### Popover
- Can be added to any element
- Not always visible
- No default role
- Used for components like date pickers, tooltips, menus, etc.

Popovers have a top layer, are not inert, and can be closed by pressing the "esc" key.

Dialogs have better support compared to popovers, which are still behind flags.

## Anchor Positioning
Tethering elements to each other is a new technique used for positioning.

## Disclosure Widgets
These widgets show and hide specific elements or content, similar to the `<details>` element. They use attributes like `aria-expanded` and `aria-controls`.

## Open UI
Open UI is a collaborative group of people working on creating standardized UI components.

Styles serve as hints for browsers, developers, and users.

"Sometimes the browser knows better" - For example, the `<select>` element.

"Sometimes it doesn't know better."

The goal is to make it unnecessary to reinvent built-in UI controls through the Open UI initiative.

## W3C
- Consensus-based organization
- Focuses on accessibility, privacy, and security
- Involves diverse industries and stakeholders
- Aims to create stable and interoperable standards.

## Written notes

|   |   |   |
| - | - | - |
| ![](images/hidde-1.png) | ![](images/hidde-2.png) | ![](images/hidde-3.png) |
| ![](images/hidde-4.png) | ![](images/hidde-5.png) | ![](images/hidde-6.png) |