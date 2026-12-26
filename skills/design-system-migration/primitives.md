# Primitives

Kobra is built on Base UI. Most old libraries are built on Radix, on their
own primitives, or on nothing. The translation is mechanical once the
differences are known.

## Radix to Base UI

| Radix                                             | Base UI                                                            |
| ------------------------------------------------- | ------------------------------------------------------------------ |
| `asChild`                                         | `render={<a href="…" />}` (element) or `render={(props) => …}`     |
| `data-state="open" / "closed"`                    | `data-open`, `data-closed`                                         |
| `data-state="checked"`                            | `data-checked`, `data-unchecked`, `data-indeterminate`             |
| `data-state="active"` (tabs)                      | `data-active`                                                      |
| `data-side`, `data-align`                         | `data-side`, `data-align` (same names, on the Positioner)          |
| `data-highlighted`                                | `data-highlighted`                                                 |
| `Popover.Portal > Popover.Content`                | `Popover.Portal > Popover.Positioner > Popover.Popup`              |
| `Dialog.Portal > Dialog.Overlay + Dialog.Content` | `Dialog.Portal > Dialog.Backdrop + Dialog.Popup`                   |
| `Select.Trigger > Select.Value`                   | `Select.Trigger > Select.Value` (same), items under `Select.Popup` |
| `sideOffset`, `align` on Content                  | `sideOffset`, `align` on Positioner                                |
| `--radix-popover-content-transform-origin`        | `--transform-origin`                                               |
| `--radix-popover-content-available-height`        | `--available-height`                                               |
| `--radix-select-trigger-width`                    | `--anchor-width`                                                   |
| Enter/exit via `data-state` + keyframes           | `data-starting-style`, `data-ending-style` + transitions           |
| `onOpenChange(open)`                              | `onOpenChange(open, eventDetails)`                                 |
| `onOpenAutoFocus`, `onCloseAutoFocus`             | `initialFocus`, `finalFocus`                                       |
| `modal` prop                                      | `modal` prop (same)                                                |
| `Tooltip.Provider` with `delayDuration`           | `Tooltip.Provider` with `delay`, plus `closeDelay`                 |
| `Toast` primitives                                | Kobra's Toast, a component of its own                              |
| `Slot`                                            | `useRender`, or the `render` prop on the part                      |
| `forceMount`                                      | `keepMounted`                                                      |

Two shifts worth internalizing rather than looking up:

- **`render` replaces `asChild`.** Radix merges its props onto the child
  element. Base UI takes the element (or a function) to render and merges
  onto that. A `Link` from a router goes in as `render={<Link to="/x" />}`.
  Kobra's Button adds `nativeButton={false}` when rendering something that
  is not a `button`.
- **Transitions replace keyframes.** Base UI puts `data-starting-style` on
  the popup for the first frame and `data-ending-style` while it leaves, so
  enter and exit are ordinary CSS transitions that can be interrupted. A
  Radix `animate-in`/`animate-out` pair becomes one transition and two
  attribute selectors.

## Component-level differences

- **Form.** Kobra's Form pairs with `react-hook-form` and Base UI's Field
  parts. A Formik or MUI form keeps its validation and swaps the field
  components; a `FormControl`/`FormHelperText` pair becomes `Field` with
  `Field.Description` and `Field.Error`.
- **Select.** The styled Select and the native one are both in the
  component; a form that needs the native control on mobile can take it
  without a second component.
- **Combobox and Multi Select.** Autocomplete-style pickers from MUI or Ant
  split into two Kobra components by whether they hold one value or many.
- **Toast.** Imperative APIs (`toast.success(...)`, `enqueueSnackbar`,
  `message.info`) map onto Kobra's Toast; the call sites change, the
  provider is mounted once.
- **Dialog and Alert Dialog** are one component in Kobra; a confirmation
  uses the alert variant, which is what makes Escape and outside-click
  behave conservatively.
- **Sheet and Drawer** are two: Sheet is a dialog anchored to an edge;
  Drawer is Vaul, with the drag.
- **Button** carries the press feedback, the focus ring and the busy state
  through `BusySpinner`. A `LoadingButton` or a `loading` prop becomes
  `<BusySpinner busy={pending}>Label</BusySpinner>` with `aria-busy` on the
  button; the label is never rewritten into a status.

## Behavior to carry across

For each translated component, confirm from the old one:

- Controlled or uncontrolled, and which prop names the call sites use.
- What the `onChange` payload was. Old libraries hand over events; Base UI
  hands over values.
- Keyboard: typeahead in menus, Home/End in lists, arrow keys in tabs and
  radio groups. Base UI does all of these; the old code sometimes did them
  by hand and the hand-written version has to be removed, not kept.
- Focus return on close, which Base UI handles and MUI's dialog sometimes
  did not.
- Portals: where the old library portaled and whether any CSS depended on
  the popup being inside a container.

## Writing the compat layer

An old import path that resolves to the new component:

```tsx
// src/compat/button.tsx
import { Button as KobraButton } from '@/components/ui/button'

/** MUI's `variant="contained"` was the accent; `outlined` was the quiet one. */
export function Button({ variant = 'text', ...props }) {
  const mapped = variant === 'contained' ? 'default' : variant === 'outlined' ? 'outline' : 'ghost'
  return <KobraButton variant={mapped} {...props} />
}
```

The compat layer is temporary and its file count is the migration's
progress bar. It maps props, never adds behavior. When a screen is migrated,
its imports move from `@/compat/*` to `@/components/ui/*` directly, and when
no screen imports a compat file, the file is deleted.
