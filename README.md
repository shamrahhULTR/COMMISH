# Commish. 💰

**Know your number.** A commission calculator + tracker for sales reps — enter the sale price, see exactly what you make, and watch your month and year build in real time.

## Features

- **Instant commission math** — sale price + 100% retail price + payment method → your exact pay, with the full breakdown shown
- **Every payment type** — cash/check, card, Amex, and all financing plans (GreenSky 1509 and no-fee Wells Fargo up top)
- **Self-gen bonus** — one toggle adds the +10%
- **Deal tracker** — save deals, grouped by month, CSV export
- **My Pay** — made this month/year, month pace, and a year-finish projection that follows your current pace
- **Fully adjustable** — every rate and dealer fee is editable in Settings, no code required

## The formula

```
commPrice  = salePrice × paymentFactor − $500
par        = retail × 65%
commission = (commPrice − par) × 40% + par × 8%
below par  → flat 1% of sale (minimum)
self-gen   → +10% of (sale − $500)
```

## Run it

It's one file. Open `index.html` in a browser, or host it anywhere (GitHub Pages, Netlify, a $5 VPS). No build, no dependencies, no backend — deals are stored privately in the rep's own browser (localStorage).
