# MiraLookS — free catalogue website (miralooks.com)

Customers browse products, add them to a bag and send the full order to your WhatsApp.
Payment: cash on delivery, bKash, Nagad or Rocket. Hosting cost: free (GitHub Pages).

## 1. Fill in your shop details
Open `index.html` and find the section marked `EDIT YOUR SHOP DETAILS HERE`:

```js
const SHOP={
  whatsapp:"8801XXXXXXXXX",      // your WhatsApp number, country code 880, digits only
  bkash:"01XXXXXXXXX", nagad:"", rocket:"",   // leave "" to show "Shared on WhatsApp"
  delivery:{"Inside Dhaka":70,"Outside Dhaka":130},
  facebook:"https://facebook.com/yourpage", instagram:""
};
```

## 2. Add your products
In the same place, edit the `PRODUCTS` list. One line per product:

```js
{id:"f5",name:"Denim Mule",cat:"Footwear",price:1590,old:1790,tag:"New",art:"slide",
 colors:[["Indigo","#34508c"]],sizes:[36,37,38,39,40],img:"images/denim-mule.jpg"},
```

- `id`: must be unique.
- `cat`: creates the category buttons automatically (Footwear, Fashion, Beauty, Accessories, or any new one).
- `old`, `tag`, `img`: optional.
- `img`: a real product photo. Put photos in an `images` folder (square, about 800×800 px, JPG under 200 KB). Without a photo, the drawing named in `art` is shown.
- `sizes:[]`: for products with no size (beauty, bags).

## 3. Put it online free with GitHub Pages
1. Sign in at github.com (account: abdulla-a-b), then **New repository** and name it `miralooks`. Make it Public.
2. **Add file → Upload files**: upload `index.html`, `CNAME` and your `images` folder. Commit.
3. **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main` / root. Save.
4. On the same page, **Custom domain** = `miralooks.com`. Tick **Enforce HTTPS** once it appears (up to 24 hours).

## 4. Point miralooks.com to it (Hostinger → Domains → miralooks.com → DNS / Nameservers)
Delete any existing `A` record for `@` and any parking `CNAME` for `www`, then add:

| Type  | Name | Points to            |
|-------|------|----------------------|
| A     | @    | 185.199.108.153      |
| A     | @    | 185.199.109.153      |
| A     | @    | 185.199.110.153      |
| A     | @    | 185.199.111.153      |
| CNAME | www  | abdulla-a-b.github.io |

DNS changes usually take from a few minutes to a few hours.

## 5. Updating later
Edit `index.html` on GitHub (pencil icon) or upload a new version. The site updates in about a minute.
