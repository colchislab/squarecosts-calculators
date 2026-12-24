# SquareCosts calculators for your website

**33 free calculators for your website**: construction and renovation costs, architect and designer fees, home value, realtor commission, property tax, rental property and rent vs. buy. They cover every U.S. state, Canadian province and Australian state (a few are for fewer countries, see the table). Copy one block of HTML, paste it into your page, and your visitors get their result without leaving your site.

**[Open the embed code generator and live demo →](https://colchislab.github.io/squarecosts-calculators/)**

[![40-second demo: paste the code and the calculator appears in your article](docs/media/squarecosts-embed-demo.gif)](https://colchislab.github.io/squarecosts-calculators/)

*The same walkthrough with sound, recorded when there were 23 calculators: [MP4 video, 40 seconds](docs/media/squarecosts-embed-video.mp4)*

- 23 construction calculators: new home, additions, kitchens, bathrooms, roofing, siding, decks, fences, HVAC and more, with an itemized estimate and a free PDF
- 10 calculators for fees, home value, selling, tax and renting
- 72 states, provinces and territories in 3 countries
- Figures come live from SquareCosts, so there is nothing to maintain on your side
- No sign-up, no API key, no cookies on your site
- Works in WordPress (Custom HTML block), Webflow, Wix, Squarespace and plain HTML

## One code per calculator

Pick a calculator on the [demo page](https://colchislab.github.io/squarecosts-calculators/), click **Get the code**, choose which countries your visitors should see (United States, Canada, Australia or all three) and copy. The code carries that choice as `data-countries="us|ca|au|all"`.

Your visitors pick their own state or province inside the calculator, from the countries you chose. Construction calculators open with the national average (U.S., Canada or Australia) until they choose. If you want the calculator to open on one state or province, use the state codes described below; visitors can still switch to another one in the same country.

## How to embed

```html
<div class="squarecosts-embed" data-calc="kitchen-remodel-cost-texas">
  Kitchen Remodel Cost Calculator for Texas | Cost data by <a href="https://squarecosts.com/kitchen-remodel-cost-texas/">SquareCosts</a>
</div>
<script src="https://squarecosts.com/embed.js" async></script>
```

The calculator appears inside the box and resizes itself. To show several calculators on one page, repeat the `<div>`; the `<script>` line is needed once.

### Choosing a calculator

`data-calc` is the address of the calculator page on squarecosts.com, and the link inside the box points to that page (for a Canada-only or Australia-only construction code, to a page of that country):

| You want | `data-calc` | Example |
|---|---|---|
| A construction calculator where visitors pick the place | `<calculator>-cost-calculator` | `deck-building-cost-calculator` |
| A construction calculator for one state or province | `<calculator>-cost-<region>` | `roof-replacement-cost-florida` |
| Fees, home value, selling, tax or renting | the name in the [second table](#fees-home-value-selling-tax-and-renting) | `architect-fees-calculator` |
| Realtor commission for one state or province | `realtor-commission-<region>` | `realtor-commission-ontario` |
| Property tax for one U.S. state | `property-tax-<state>` | `property-tax-texas` |

In Canada and Australia the remodel calculators are called renovations: `kitchen-renovation-cost-ontario`, `bathroom-renovation-cost-victoria`.

Full lists: [United States](embeds/united-states.md) · [Canada](embeds/canada.md) · [Australia](embeds/australia.md) · every ready-made snippet in [`calculators.json`](calculators.json) (1,804 codes).

## The one rule: keep the credit link visible

The line **“Cost data by SquareCosts”** with its link must stay visible next to the calculator. The script checks this; if the link is removed or hidden, the calculator does not load. You can edit the text around the link.

## Calculators

### Construction and renovation

The basement calculator covers the United States and Canada; the others cover all three countries.

<!-- construction -->
| Calculator | `data-calc` | What it covers |
|---|---|---|
| New Home Construction | [`new-home-construction-cost-calculator`](https://squarecosts.com/new-home-construction-cost-calculator/) | Full build cost: foundation, framing, roof, MEP and finishes. |
| Home Addition | [`home-addition-cost-calculator`](https://squarecosts.com/home-addition-cost-calculator/) | Bedroom, family room or bathroom addition with tie-in to the house. |
| Garage Construction | [`garage-construction-cost-calculator`](https://squarecosts.com/garage-construction-cost-calculator/) | Detached or attached garage: slab, framing, roof, doors, electrical. |
| Whole-Home Renovation | [`interior-renovation-cost-calculator`](https://squarecosts.com/interior-renovation-cost-calculator/) | Full gut renovation of a house or apartment — kitchen, bathrooms, wiring, plumbing, walls and floors. |
| Bathroom Remodel | [`bathroom-remodel-cost-calculator`](https://squarecosts.com/bathroom-remodel-cost-calculator/) | Demolition, waterproofing, tile, fixtures, vanity and lighting. |
| Kitchen Remodel | [`kitchen-remodel-cost-calculator`](https://squarecosts.com/kitchen-remodel-cost-calculator/) | Cabinets, countertops, backsplash, appliances, flooring and lighting. |
| Basement Finishing | [`basement-finishing-cost-calculator`](https://squarecosts.com/basement-finishing-cost-calculator/) | Framing, insulation, drywall, flooring, egress windows and a bathroom. |
| Roof Replacement | [`roof-replacement-cost-calculator`](https://squarecosts.com/roof-replacement-cost-calculator/) | Tear-off, decking repair, underlayment, shingles / metal / tile. |
| Siding Replacement | [`siding-replacement-cost-calculator`](https://squarecosts.com/siding-replacement-cost-calculator/) | Vinyl, fiber cement, wood, stucco or brick veneer siding including trim and wrap. |
| Window Replacement | [`window-replacement-cost-calculator`](https://squarecosts.com/window-replacement-cost-calculator/) | Vinyl, fiberglass, wood or aluminum windows and patio doors. |
| Exterior Painting | [`exterior-painting-cost-calculator`](https://squarecosts.com/exterior-painting-cost-calculator/) | Pressure washing, scraping, priming and two coats on siding and trim. |
| Swimming Pool | [`swimming-pool-cost-calculator`](https://squarecosts.com/swimming-pool-cost-calculator/) | Concrete, vinyl or fiberglass in-ground pool with equipment and deck. |
| Wood & Vinyl Fence | [`wood-vinyl-fence-cost-calculator`](https://squarecosts.com/wood-vinyl-fence-cost-calculator/) | Privacy or picket fence: posts, concrete, rails, pickets and gates. |
| Iron & Metal Fence | [`metal-fence-cost-calculator`](https://squarecosts.com/metal-fence-cost-calculator/) | Wrought iron, steel, aluminum or chain link with gates and openers. |
| Block Wall Fence | [`block-wall-fence-cost-calculator`](https://squarecosts.com/block-wall-fence-cost-calculator/) | Concrete block (CMU) wall with footing, rebar, grout, cap and stucco. |
| Concrete Driveway & Slab | [`concrete-driveway-slab-cost-calculator`](https://squarecosts.com/concrete-driveway-slab-cost-calculator/) | Driveway, patio or slab: base, reinforcement, ready-mix and finish. |
| Paver Patio | [`paver-patio-cost-calculator`](https://squarecosts.com/paver-patio-cost-calculator/) | Excavation, gravel base, sand, pavers, edging and polymeric sand. |
| Deck Building | [`deck-building-cost-calculator`](https://squarecosts.com/deck-building-cost-calculator/) | Footings, framing, decking, railings and stairs in wood or composite. |
| Flooring Installation | [`flooring-installation-cost-calculator`](https://squarecosts.com/flooring-installation-cost-calculator/) | Laminate, vinyl plank, hardwood, carpet or tile including removal. |
| Interior Painting | [`interior-painting-cost-calculator`](https://squarecosts.com/interior-painting-cost-calculator/) | Walls, ceilings, trim and doors: prep, primer and paint. |
| Drywall Installation | [`drywall-installation-cost-calculator`](https://squarecosts.com/drywall-installation-cost-calculator/) | Hang, tape, finish and prime drywall for walls and ceilings. |
| HVAC Replacement | [`hvac-replacement-cost-calculator`](https://squarecosts.com/hvac-replacement-cost-calculator/) | Furnace + AC, heat pump or ductless mini-split with ductwork. |
| Electrical Rewiring & Panel | [`electrical-rewiring-cost-calculator`](https://squarecosts.com/electrical-rewiring-cost-calculator/) | Panel upgrade, full or partial rewire, outlets, switches and light boxes, EV charger. |
<!-- /construction -->

### Fees, home value, selling, tax and renting

<!-- tools -->
| Calculator | `data-calc` | Countries | What it does |
|---|---|---|---|
| Architect Fees Calculator | [`architect-fees-calculator`](https://squarecosts.com/architect-fees-calculator/) | US, Canada, Australia | What an architect charges for your project, by state and big city, with permit costs. |
| Interior Designer Cost Calculator | [`interior-designer-fees-calculator`](https://squarecosts.com/interior-designer-fees-calculator/) | US, Canada, Australia | Hourly, per-square-foot and percentage fees for your rooms, with furniture markup. |
| Modular vs. Site-Built Home Cost Calculator | [`modular-home-calculator`](https://squarecosts.com/modular-home-calculator/) | US | Compare a modular, panelized, manufactured and site-built home for your state, from Census data. |
| Home Value Estimator | [`home-value-estimator`](https://squarecosts.com/home-value-estimator/) | US, Australia | A market value estimate from area data, adjusted for size, age, condition and extras. |
| Renovation Cost & Value Calculator | [`renovation-cost-and-value-calculator`](https://squarecosts.com/renovation-cost-and-value-calculator/) | US, Canada, Australia | What the renovation costs, next to the home’s estimated value before and after. |
| Build Cost vs. Home Value Calculator | [`build-cost-vs-value-calculator`](https://squarecosts.com/build-cost-vs-value-calculator/) | US, Canada, Australia | Your land price plus construction cost, compared with our value estimate for a similar home. |
| Realtor Commission Calculator | [`realtor-commission-calculator`](https://squarecosts.com/realtor-commission-calculator/) | US, Canada, Australia | What agents charge in your state or province, at your price, plus transfer tax and what the seller keeps. |
| Property Tax Calculator | [`property-tax-calculator`](https://squarecosts.com/property-tax-calculator/) | US | Yearly and monthly property tax for any home value, with each state’s exemptions and rules. |
| Rental Property Calculator | [`rental-property-calculator`](https://squarecosts.com/rental-property-calculator/) | US, Canada, Australia | Cash flow, cap rate and return on a rental home, pre-filled with local rents and prices (by ZIP code in the U.S.). |
| Rent vs. Buy Calculator | [`rent-vs-buy-calculator`](https://squarecosts.com/rent-vs-buy-calculator/) | US, Canada, Australia | Compare renting and buying where you live, with local rents and prices (by ZIP code in the U.S.). |
<!-- /tools -->

- **Realtor commission in Canada and Australia** starts by asking for the province or state, because we have no national average there.
- **Rental property and rent vs. buy in Canada and Australia:** the visitor first fills in the fields we have no official figure for: the mortgage rate, buying costs, property tax (council rates in Australia), insurance and, for an Australian rental, the vacancy rate. In the United States these fields are pre-filled.
- **Renovation cost & value and build cost vs. value in Canada:** a home value appears for the provinces and territories where Statistics Canada publishes a median sale price (British Columbia, Manitoba, New Brunswick, Nova Scotia and Yukon). Elsewhere they show the cost only; in the renovation calculator the visitor can type the home's value.

## Open data

[`data/regional-material-price-factors.csv`](data/regional-material-price-factors.csv): material and equipment price factor for each region relative to its country's national average (1.00 = average), and the sales tax rate used in the calculators. Licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): please credit “SquareCosts (squarecosts.com)”. Method and sources: [squarecosts.com/data-sources](https://squarecosts.com/data-sources/).

## Privacy and security

The calculator runs in a sandboxed iframe served from squarecosts.com. It reads public price data, has no forms that post to your site, and sets no cookies on your domain. In the home value, renovation value and build vs. value calculators, the address a visitor types is looked up with Photon, a search service based on OpenStreetMap, and the map comes from OpenStreetMap. To keep the service fair, squarecosts.com records which domains embed a calculator and checks that the credit link is present.

## About

SquareCosts is an independent cost research project built by [Colchis Lab](https://colchislab.com) in Tbilisi, Georgia. Estimates are for planning only and are not contractor quotes. Questions or a calculator you'd like to see: [open an issue](https://github.com/colchislab/squarecosts-calculators/issues) or use the [contact page](https://squarecosts.com/contact/).

The code in this repository (snippets, gallery page) is [MIT](LICENSE). The calculator service and its data stay with SquareCosts; the CSV in `data/` is CC BY 4.0.
