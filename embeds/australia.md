# Australia: calculator embed codes

Pick the `data-calc` value from the tables and use it in the standard code (see the [README](../README.md#how-to-embed)), or copy ready-made code from the [embed code generator](https://colchislab.github.io/squarecosts-calculators/).

## Construction calculators

Each one works for every state or territory. The `data-calc` value is `<calculator>-cost-<region>`, and the link inside the box points to the same page: `https://squarecosts.com/<data-calc>/`.

| Calculator | `<calculator>` part |
|---|---|
| New Home Construction | `new-home-construction` |
| Home Addition | `home-addition` |
| Garage Construction | `garage-construction` |
| Whole-Home Renovation | `interior-renovation` |
| Bathroom Renovation | `bathroom-renovation` |
| Kitchen Renovation | `kitchen-renovation` |
| Roof Replacement | `roof-replacement` |
| Siding Replacement | `siding-replacement` |
| Window Replacement | `window-replacement` |
| Exterior Painting | `exterior-painting` |
| Swimming Pool | `swimming-pool` |
| Wood & Vinyl Fence | `wood-vinyl-fence` |
| Iron & Metal Fence | `metal-fence` |
| Block Wall Fence | `block-wall-fence` |
| Concrete Driveway & Slab | `concrete-driveway-slab` |
| Paver Patio | `paver-patio` |
| Deck Building | `deck-building` |
| Flooring Installation | `flooring-installation` |
| Interior Painting | `interior-painting` |
| Drywall Installation | `drywall-installation` |
| HVAC Replacement | `hvac-replacement` |
| Electrical Rewiring & Panel | `electrical-rewiring` |

## Fees, home value, selling, tax and renting

One code covers the whole country: the visitor picks the state or territory inside the calculator. Add `data-countries="au"` to show Australia only.

| Calculator | `data-calc` |
|---|---|
| Architect Fees Calculator | `architect-fees-calculator` |
| Interior Designer Cost Calculator | `interior-designer-fees-calculator` |
| Home Value Estimator | `home-value-estimator` |
| Renovation Cost & Value Calculator | `renovation-cost-and-value-calculator` |
| Build Cost vs. Home Value Calculator | `build-cost-vs-value-calculator` |
| Real Estate Agent Commission Calculator | `realtor-commission-calculator` |
| Rental Property Calculator | `rental-property-calculator` |
| Rent vs. Buy Calculator | `rent-vs-buy-calculator` |

Agent commission also has a code for each state or territory: `realtor-commission-<region>`, for example `realtor-commission-australian-capital-territory`.

Rental property and rent vs. buy: the visitor first fills in the fields we have no official figure for: the mortgage rate, buying costs, council rates, insurance and, for a rental, the vacancy rate.

The property tax and modular home calculators use U.S. data and are not offered for Australia.

## States and territories

| Region | `<region>` part | Example |
|---|---|---|
| New South Wales | `new-south-wales` | `kitchen-renovation-cost-new-south-wales` |
| Victoria | `victoria` | `kitchen-renovation-cost-victoria` |
| Queensland | `queensland` | `kitchen-renovation-cost-queensland` |
| South Australia | `south-australia` | `kitchen-renovation-cost-south-australia` |
| Western Australia | `western-australia` | `kitchen-renovation-cost-western-australia` |
| Tasmania | `tasmania` | `kitchen-renovation-cost-tasmania` |
| Northern Territory | `northern-territory` | `kitchen-renovation-cost-northern-territory` |
| Australian Capital Territory | `australian-capital-territory` | `kitchen-renovation-cost-australian-capital-territory` |

## Example

```html
<div class="squarecosts-embed" data-calc="bathroom-renovation-cost-new-south-wales">
  Bathroom Renovation Cost Calculator for New South Wales | Cost data by <a href="https://squarecosts.com/bathroom-renovation-cost-new-south-wales/">SquareCosts</a>
</div>
<script src="https://squarecosts.com/embed.js" async></script>
```
