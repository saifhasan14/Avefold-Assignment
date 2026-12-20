# Personal profile card

Keep all HTML, CSS, and JavaScript in `index.html` with no external dependencies.

## Implementation steps

| Step | Acceptance criteria |
| --- | --- |
| 1. Mark up the profile using a heading and a skills list. | The card shows the person's name, role, and exactly three skills. |
| 2. Set the viewport and style the card mobile first. | Content fits a 320px screen without horizontal scrolling. The card has a comfortable maximum width on desktop. |
| 3. Add a theme button and define light and dark colors. | The button switches modes in both directions and indicates the active mode. Text, controls, and focus indicators remain easy to see in both modes. |
| 4. Add a Projects section using native `details` and `summary` elements. | Users can expand and collapse the section by touch, mouse, or keyboard. Each project has a title and short description. |

## Manual testing checklist

- [ ] Open `index.html` directly in Chrome, Firefox, and Safari. Record any unavailable browsers.
- [ ] Verify the name, role, three skills, and project descriptions against the supplied content.
- [ ] Check mobile and desktop widths and 200% zoom with Projects open. Look for clipping, overlap, and horizontal scrolling.
- [ ] Use Tab to check focus order and visibility. Activate both controls with Enter and Space.
- [ ] Switch themes twice with Projects open. Confirm it stays open and check contrast in both modes.
- [ ] Expand and collapse Projects in each mode using touch or mouse. Check the console for errors.
