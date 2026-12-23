# Reman

**Software for running a store floor.** Reman brings a store's layout, stock and
staff together in one place, so the people managing a store can see what needs
doing and who is best placed to do it.

This repository is the public website, live at [reman.space](https://reman.space).

![Reman's 3D digital twin of a pharmacy store: aisles, shelves and products modelled from real packages](docs/images/digital-twin-3d.webp)

<table>
  <tr>
    <td width="50%"><img src="docs/images/floor-map.webp" alt="Live floor map showing where each worker is and what they are doing"></td>
    <td width="50%"><img src="docs/images/restock-tasks.webp" alt="Restock tasks: low shelves become tasks and the emptiest spots form the next worker route"></td>
  </tr>
  <tr>
    <td align="center"><sub>Live floor map: every worker's position and current task</sub></td>
    <td align="center"><sub>Restock tasks ordered into the next worker route</sub></td>
  </tr>
</table>

## What Reman does

- **Digital twin of the store.** Aisles, shelves and fixtures are laid out in 2D
  and viewed in 3D. Every shelf holds a record of its products and stock, and
  low or empty shelves are flagged on the map as soon as it happens.
- **Real-time staff positions** from UWB hardware that Reman designs and builds,
  installed on the shop floor.
- **AI task assignment.** When a shelf needs restocking, Reman creates a task,
  decides who should take it based on where staff are and what they're doing,
  and orders the work to keep walking time short. The task goes to that
  person's phone with directions to the exact shelf.
- **One system for every role.** Floor staff get tasks and directions, managers
  assign and oversee work, and administrators keep the layout and product list
  up to date.

## The website

![The Reman product page](docs/images/site-product.webp)

Plain HTML, CSS and a little JavaScript (`index.html`, `product.html`,
`contact.html`, `site.js`, `styles.css`) with a light/dark theme, served by
GitHub Pages with the custom domain in `CNAME`.

## Contributors

[lucakane246](https://github.com/lucakane246) and [robertwelles](https://github.com/robertwelles).
