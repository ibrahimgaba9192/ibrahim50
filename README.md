# Noiré Brew Website

A simple multi-page website for **Noiré Brew**, a sample coffee shop in Islamabad, Pakistan. It is built with plain HTML and CSS only. There is no JavaScript, no framework and nothing to install.

## How to open it

1. Unzip the folder.
2. Double-click `index.html`. It opens in your web browser.
3. Use the menu at the top to move between pages.

Keep every file in the same folder. The pages and images find each other by file name, so moving one file out will break links or pictures.

## Pages

| File | Page | What it shows |
|---|---|---|
| `index.html` | Home | Welcome section, two picture sections, 3 signature drinks |
| `menu.html` | Menu | Hot coffee, cold coffee, desserts and a link to the specials |
| `specials.html` | Specials | 4 limited-time drinks |
| `about.html` | About | The story of the name and 3 beliefs |
| `gallery.html` | Gallery | 9 photos with captions |
| `reserve.html` | Reservations | Booking form and opening hours |
| `contact.html` | Contact | Map picture, address, phone, email and hours |

## Files

```
NoireBrew_Website_clean/
├── index.html, menu.html, specials.html, about.html,
│   gallery.html, reserve.html, contact.html
├── style.css          (all colours, spacing and layout)
├── README.md          (this file)
└── 20 images          hero.jpg, interior1-5.jpg, drink1-3.jpg,
                       menu1-6.jpg, special1-4.jpg, map.png
```

## Design

| Colour | Code | Used for |
|---|---|---|
| Black | `#1A1A1A` | Header, footer, dark buttons |
| Brown | `#3B2418` | Menu bar, banners |
| Cream | `#F5EDE0` | Page background, light text |
| Gold | `#C8963E` | Buttons, highlights, active link |
| Tan | `#DDB38A` | Highlighted sections |

- Headings use Georgia (serif). Body text uses Arial.
- The layout adapts to phones: two columns become one at 700px wide, and some grids become one column at 480px wide.

## How the code is organised

- Every page has the same header, menu and footer. Only the part inside `<main>` is different.
- `style.css` has 9 sections: basics, header and footer, buttons, page layout, cards, menu page, form and map, centring the hot coffee cards, and phone layouts.
- The current page's menu link has `class="active"`, which is shown in gold.

## Good to know

- The address, email and phone number are **sample details**, not a real business.
- The "Confirm booking" button on the reservation page does nothing yet. Saving bookings would need JavaScript or a server.
- Everything works offline. No internet connection is needed.

## Changing things

- **Colours and fonts:** edit `style.css`.
- **Prices and descriptions:** edit the text inside the matching `<article class="card">` in `menu.html`, `index.html` or `specials.html`.
- **Pictures:** replace an image with a new file of the **same name**, or change the `src` and `alt` in the HTML.
- **Opening hours or address:** change them in the footer of every page, and on `reserve.html` and `contact.html`.

## Author

Group Ibrahim: Muhammad Ibrahim, Zainab Bukhari and Sadia Nasir. Applications of ICT, Institute of Space Technology (IST), Islamabad.
