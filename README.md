# Sire & Sons Smokehouse website

Plain HTML on Netlify. No build step: change a file, save, and the site updates.

| File | Page |
| --- | --- |
| index.html | Home |
| menu.html | Menu |
| catering.html | Catering |
| careers.html | Careers |
| photos.html | "Photos soon". Hidden from the nav and from Google until there are photos. |
| thanksgiving.html | "Orders are closed". Hidden from the nav and from Google. |
| 404.html | Shown when a page doesn't exist |

Styles are in css/style.css (colours are listed at the top). Fonts are in fonts/. Images are in img/.

The header and footer are copied into every page. If you change one, change all seven files.

## Common edits

### Hours
Change these together, then update Google Business Profile the same day:
1. index.html: the brown strip under the headline ("Call for today's hours")
2. index.html: "Find us on Main Street", under Hours
3. menu.html: the "Before you come" box
4. index.html: the block near the top that starts `application/ld+json`. This is what Google reads.
   Add this after the `"acceptsReservations": false,` line, with your real days and times (24-hour clock):

       "openingHoursSpecification": [
         {"@type": "OpeningHoursSpecification", "dayOfWeek": ["Wednesday", "Thursday"], "opens": "00:00", "closes": "00:00"}
       ],

### Prices
In menu.html, add the price right after the item name:

    <li><h3>Brisket</h3><span class="price">$00/lb</span><p>...</p></li>

### Sold out
    <li class="sold"><h3>Ribs</h3><span class="price">Sold out</span></li>

### Menu items
Change the item in menu.html, in the list on index.html, and in the `application/ld+json` block at the top of menu.html.

### Photos
Save photos as .webp or .jpg, about 1600 px wide, under 300 KB, with a plain file name such as sliced-brisket.webp.
Use a new file name when you replace a photo, so visitors don't see the old one.
Describe what is in the photo in the alt text.

- **Top of the home page:** change `<section class="hero">` to `<section class="hero has-photo">`, and replace the
  `<img class="mark" ...>` line inside it with
  `<img class="photo" src="img/sliced-brisket.webp" alt="Sliced smoked brisket" width="1600" height="1200" fetchpriority="high">`
- **Photo strip (exactly 5 photos, first one is large):**
  `<div class="shots"><img src="..." alt="..." width="800" height="800" loading="lazy"> ... </div>`
- **Link preview** (what shows when someone texts the link): img/share.jpg, 1200 x 630.

### Job application form
The Tally form ID is in careers.html in two places: the "Trouble with the form?" link and the script at the bottom.

### Holiday orders
The Thanksgiving 2026 order page is in git history at d191b77. Do not copy that whole file or its css/style.css over the current ones: they use the old design, deleted images and the old phone number.
Keep the current thanksgiving.html. Copy in only the order section from the old page, and add only the `.tg` style rules it needs to the end of css/style.css.
Then use the phone number 214-789-5509 and update the dates, prices, sold-out items and order form link.
It linked to the Jotform at pci.jotform.com/form/263155683163056.
When orders open again, remove the `noindex` line from the current thanksgiving.html and add the page to sitemap.xml.

## Search files
- sitemap.xml: pages Google should list. Add new pages here.
- robots.txt: points to the sitemap.
- _headers: Netlify caching rules.
