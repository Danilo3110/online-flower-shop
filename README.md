# Online Flower Shop

A two-page online flower shop (*Online Cvećara*) built as a homework assignment in plain HTML5, CSS3 and JavaScript. It has an order form with live price calculation and a cart/receipt page. The UI is in Serbian and prices are in Serbian dinars (RSD).

## Features

- Three products (roses, lilies and gerberas), each with a unit price and stock level.
- Quantity validation: whole positive numbers only, and no more than the available stock.
- Live line totals and an order total.
- Payment details: first name, last name and card type (MasterCard or Visa; no card numbers are entered).
- Optional delivery for an extra 350 RSD.
- Cart kept in `sessionStorage`: repeated orders add up, and stock decreases during the session.
- Receipt page (`racun.html`, *račun* means bill) that lists the items, payment details and total, with buttons to confirm or cancel the order.

## Getting started

No build step. Open `Domaci_zad_Cvecara/index.html` in a browser.

```text
Domaci_zad_Cvecara/   "Flower shop homework"
  index.html          Order form
  racun.html          Cart and receipt
  JS/main.js          Price calculation, validation and cart storage
  JS/racun.js         Receipt page logic
  stil.css            Styles
  Images/
```

## Background

Built in early 2019 as a front-end course homework assignment. Kept as a record of early work and not actively maintained.

## License

No license has been specified; all rights reserved by the author.
