# Cheeseburger by AB

Website for the Cheeseburger by AB smash-burger restaurant: a scroll-driven burger film, the menu with an order basket that sends orders on WhatsApp, and the contact section.

Plain HTML, CSS and JavaScript, so there is no build step.

- `index.html`: the whole site. Contact details, menu and prices are in the `SHOP` and `MENU` blocks near the end of the file.
- `media/`: the three burger clips and two pictures.

## Host on Render (static site)

1. Push these files to a GitHub repository (index.html at the top level).
2. On Render: New → Static Site → pick the repository.
3. Build command: leave empty. Publish directory: `.`
4. Create the static site. Every push to the main branch redeploys it.
