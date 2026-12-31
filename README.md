# Salta Shift

![Salta Shift](preview.png)

A top-down pixel art game about working the floor at Salta, a skate shop in San Mateo. Get through nine shifts: help customers find what they want, restock the shelves, ring up sales and keep the place running when the line wraps around the block.

**Play it:** https://3fivesf.github.io/Skateshop-Game/

Works in any modern browser on desktop or phone. No install, no account.

## How to play

Each day has a sales goal. Hit it, or make it to 7 PM with at least 3 stars, to unlock the next day.

- Talk to customers to find out what they need, grab it from the right shelf and hand it over
- Ring them up at the register before they lose patience
- Keep the floor stocked from the stock room downstairs
- Answer the phone, pack web orders and put deliveries away
- Watch for shoplifters

New things show up as the week goes on: shoe releases with a line out front, an art show, completes built at the grip bench, and a premiere party to close it out. A perfect 5-star day earns you a break with a bonus game: Street Run or Schoolyard.

## Controls

| | Keyboard | Phone |
|---|---|---|
| Move | Arrow keys or WASD | Joystick |
| Action (talk, grab, pick) | Space, Enter, E or Z | A |
| Back, emotes | X, Esc, Q or B | B |
| Menu | M or P | Menu button |

Progress saves in your browser. Use **Menu → Load game** to pick up a saved shift.

## The nine days

1. Opening shift
2. First restock
3. Saturday
4. Release day
5. Restock day
6. Art show
7. Second drop
8. Holiday rush
9. Premiere night

## Tech

Everything lives in a single `index.html`: plain JavaScript drawing to a 192×192 canvas, with the music and sound effects synthesized live in the browser. No libraries, no build step, no tracking.

---

Made by [Tim Quinn](https://www.linkedin.com/in/tim-quinn-sf) · Off Top Skateboarding
