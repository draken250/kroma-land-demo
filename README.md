# Land plots page (template)

A one-page website for a land company: its sites to choose from (filtered by district), each site's UPI and zone, the site plan with each plot's state, a plot's size and price, "I'm interested", and Reserve with a Mobile Money deposit, all through KromaOS.

## Make it yours

1. Open `index.html` and change `CONFIG` at the top of the script (company name, phone, WhatsApp) and the words in the page.
2. Put your own photos in `img/` with the same names (`hero.jpg`, `hills.jpg`, `mist.jpg`, `kigali.jpg`).
3. In KromaOS: open the site, Edit, and under Website switch on "Show on your website" (and set "Deposit to reserve online" to take deposits).
4. Put your company id in `CONFIG.kroma.scope` (and a site id in `site` to show only one). Until then the page shows the sample sites in `sites.json`.

Everything in this page is public. It needs no key: never put one here.

Photos from Wikimedia Commons: Peace Batuma (CC BY-SA 4.0), Emile Maurice (CC BY 4.0), IsimbiP (CC BY-SA 4.0).
