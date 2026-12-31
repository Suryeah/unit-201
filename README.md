# Unit 201 — don't cross the Gruha Jyothi cliff

The 201st unit can cost you ₹1,300+. In Karnataka's Gruha Jyothi scheme, crossing 200 units in a billing cycle removes the month's subsidy and the full bill becomes payable.

Unit 201 answers one question before you add a big load — an EV charge, hard AC use, water heating:

**Can I add this many units this cycle without crossing 200?**

## Use it

Open `index.html` in any browser. No account, no server, no data leaves your device. It also works as a static GitHub Pages site as-is.

Inputs: your free entitlement, units used so far, days elapsed / days in cycle, planned extra load, sanctioned load.

Outputs: forecast with and without the extra load, max safe extra load, safe units per remaining day, and the estimated bill both ways.

## Worked example

154-unit entitlement, 150 units used in 24 of 30 days:

- Forecast: 187.5 units, estimated bill ≈ ₹230
- Add an 18-unit EV charge: 205.5 units, estimated bill ≈ ₹1,712 (2 kW sanctioned load)
- Max safe charge this cycle: 12.5 units

## Maths and limits

FY2026–27 BESCOM LT-1 estimate: ₹5.80/unit energy + ₹0.35/unit pension & gratuity surcharge + ₹0.20/unit FPPCA + 9% electricity duty on energy = ₹6.872/unit; fixed charge ₹150/kW/month. Rates verified line-by-line against a real Nov 2026 BESCOM bill (154-unit entitlement, 3 kW, 133 units, ₹0 payable under subsidy).

- At or below entitlement: ₹0
- Above entitlement, up to 200 units: pay only for excess units
- Above 200 units: full bill including fixed charge

FPPCA varies month to month; excludes true-up and other bill adjustments. This is a decision estimate, not your BESCOM bill. Verify entitlement and sanctioned load on your own bill before acting. Forecast assumes the rest of the cycle runs at your average rate so far.

Not affiliated with BESCOM or the Government of Karnataka.

## Disclosure

I built this with AI assistance (Muse) to write the page and check the tariff maths. I verified every rate line-by-line against my own BESCOM bill before publishing.

## Licence

MIT — see [LICENSE](LICENSE).
