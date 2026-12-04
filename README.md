# Rakshitha's Pixel Mansion

An interactive portfolio for **Pulikallu Rakshitha** (B.Tech CSE, AI & ML · GNITS, Hyderabad), built as a tiny pixel-art game.

Walk a pixel girl through a six-room mansion. Every glowing object opens part of the portfolio:

| Room | What's inside |
| --- | --- |
| Grand Foyer | Player card: who I am |
| Hall of Fame | Achievements and certifications |
| Tech Arcade | Tech stack, one arcade cabinet per area |
| Library | Education and skills |
| Mission Gallery | Experience (Shippyfy) and projects (Mooney AI) |
| Samskruthi Hall | Samskruthi Cultural Club and the Alakrithi fest |

Short on time? **Quick View** shows everything on one page.

## Controls

- Walk: arrow keys / WASD, or click anywhere
- Interact: E / Space, or click an object
- M: map with fast travel
- Phones: on-screen d-pad and A button

## How it's built

One self-contained `index.html`: plain HTML, CSS and JavaScript on a `<canvas>`. No frameworks and no image files. All pixel art is drawn in code, and the chiptune music is generated with the Web Audio API.

All portfolio content lives in the `D` object near the top of the script. Edit it, and the game and Quick View both update.

## Run locally

Open `index.html` in any modern browser.
