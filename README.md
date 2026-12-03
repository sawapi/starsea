# Endless Starsea (果てなき星海)

English | [日本語](README.ja.md)

![Planet Aria b seen from orbit, with a red nebula behind it](images/hero.jpg)

**▶ https://sawapi.github.io/starsea/**

A whole galaxy to travel, running in your browser. Fly to any of its 25 billion stars, tour their planets, and drop down to skim the ground.

Nothing is stored. Stars, planets, terrain, sky and sound are all computed from coordinates on the spot, so anyone who goes to the same place meets the same stars. It is a single HTML file with nothing to install.

| | | |
|---|---|---|
| ![The galaxy seen from outside](images/galaxy.jpg) | ![Sunset on a desert world](images/desert-sunset.jpg) | ![Mountains on an ice world](images/ice-mountains.jpg) |

## Controls

| Input | Action |
|---|---|
| Drag | Look around |
| Click | Select a star or planet |
| Right-drag (two fingers) | Circle the selected body |
| Enter | Travel to the selection |
| W / S | Speed up / slow down |
| N | Nearest star |
| / | Find a star by name |
| G | View the galaxy from outside |
| V | Sightseeing mode |
| Z | Telescope |
| T | Change the flow of time |
| L | Save the current location as a link |
| P | Photo mode |
| M | Sound on / off |
| H | Hide the interface |

To land, select a planet and press **Land**. A globe opens where you pick the spot. The **How it works** panel (bottom right) explains everything in more detail, in English and Japanese.

## How it works, briefly

- **The galaxy is one formula.** Arms, bar, dust lanes and nebulae are a function that returns light and dust at any coordinate, integrated along each pixel's line of sight.
- **Stars come from grid cells.** Space is divided into 10-light-year cells. Each cell's number seeds the count, position, type, brightness and name of its stars.
- **Star systems.** A star's luminosity sets where water can stay liquid. Lava worlds, ocean worlds, gas giants and ice worlds are arranged around that zone. Orbits follow Kepler's laws.
- **The ground.** Fifteen height maps centred on you are baked from the same formula that shapes the planet seen from orbit. Large numbers are handled in double precision in JavaScript, so detail holds down to a few centimetres.
- **The sky.** Each planet's temperature and gravity decide which atmosphere it keeps. Its sky colour then comes from Rayleigh and Mie scattering and ozone absorption. No sky is hand-painted.
- **Sound** is synthesised live with Web Audio. No recordings are used.

## Requirements

You need a browser with WebGL2. It is tested on Chrome and Safari on macOS. Resolution adapts to your GPU automatically.
