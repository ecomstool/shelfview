# ShelfView Privacy Policy

**Effective date:** December 17, 2026

ShelfView ("the extension") is a Chrome extension that shows product information under search results and on product pages on Amazon websites, and on the inventory page in Amazon Seller Central. This policy explains what the extension does with data.

## Summary

- ShelfView does **not** collect, store on our servers, sell or share any personal information.
- ShelfView has **no** account, login, analytics or advertising.
- Everything the extension does happens **inside your own browser**.

## What the extension reads

When you open an Amazon search, Best Sellers, New Releases or Movers & Shakers page, ShelfView reads, from the same Amazon website you are visiting:

- the product page of each product in the results (to find the Best Sellers Rank, brand and date first available), and
- the product's "All offers" list (to find the Buy Box seller's name and the number of Amazon, FBA and FBM sellers).

It also reads the "bought in past month" text that Amazon shows on the search page, to estimate monthly sales.

When you open a product page, ShelfView reads the Best Sellers Rank, brand, date first available and "bought in past month" text from that page itself, and the product's "All offers" list from Amazon.

When Amazon does not show a date first available, ShelfView estimates the year from the product's ASIN, inside your browser.

When you open the **Manage Inventory** page in Amazon Seller Central, ShelfView reads only the ASIN of each listing shown on that page. For each ASIN it reads the public product page and "All offers" list from the matching Amazon store (for example amazon.com), using the extension's own background page. ShelfView does not read, copy or store your sales, orders, prices, inventory, fees or any other account data from Seller Central, and it never changes anything there.

These requests go directly from your browser to Amazon, the same way they would if you opened those pages yourself. ShelfView does not run on cart, checkout or sign-in pages.

## What the extension stores

| Data | Where | Why | How long |
|---|---|---|---|
| Your display settings (which lines to show) | `chrome.storage.sync` in your browser | To remember your choices | Until you change them or remove the extension |
| Product results (rank, sales estimate, seller counts, Buy Box seller name) | `chrome.storage.local` on your computer | To load pages faster and send fewer requests to Amazon | 12 hours, then removed automatically |

If Chrome sync is turned on, Google may sync your settings between your own browsers. You can delete saved product results at any time with **Clear saved data** in the extension's popup, or by removing the extension.

## What we do not do

- We do not collect names, email addresses, passwords, payment details or any other personal information.
- We do not collect your browsing history or the products you look at.
- We do not send any data to our own servers or to any third party.
- We do not sell, rent or trade any data.
- We do not use data for advertising, credit scoring or any purpose other than showing product information on the page.

## Permissions

- **storage** – to save your settings and the 12-hour product cache described above.
- **Access to Amazon websites** – to show product information under search results, on product pages and on the Seller Central inventory page, and to read the product and offer pages listed above.
- **Access to Amazon store pages (www.amazon.com and the other Amazon stores)** – used only by the background page, so the Seller Central view can read public product pages and offer lists.

## Children

ShelfView is a tool for Amazon sellers and is not directed at children.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date. If a future version of ShelfView ever needs to collect information, it will ask you first and this policy will be updated before that version is released.

## Contact

Questions about this policy: **ecomstool@gmail.com**
