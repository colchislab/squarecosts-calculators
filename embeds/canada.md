# Canada: calculator embed codes

Pick the `data-calc` value from the tables and use it in the standard code (see the [README](../README.md#how-to-embed)), or copy ready-made code from the [embed code generator](https://colchislab.github.io/squarecosts-calculators/).

## Construction calculators

Each one works for every province or territory. The `data-calc` value is `<calculator>-cost-<region>`, and the link inside the box points to the same page: `https://squarecosts.com/<data-calc>/`.

| Calculator | `<calculator>` part |
|---|---|
| New Home Construction | `new-home-construction` |
| Home Addition | `home-addition` |
| Garage Construction | `garage-construction` |
| Whole-Home Renovation | `interior-renovation` |
| Bathroom Renovation | `bathroom-renovation` |
| Kitchen Renovation | `kitchen-renovation` |
| Basement Finishing | `basement-finishing` |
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

One code covers the whole country: the visitor picks the province or territory inside the calculator. Add `data-countries="ca"` to show Canada only.

| Calculator | `data-calc` |
|---|---|
| Architect Fees Calculator | `architect-fees-calculator` |
| Interior Designer Cost Calculator | `interior-designer-fees-calculator` |
| Renovation Cost & Value Calculator | `renovation-cost-and-value-calculator` |
| Build Cost vs. Home Value Calculator | `build-cost-vs-value-calculator` |
| Realtor Commission Calculator | `realtor-commission-calculator` |
| Rental Property Calculator | `rental-property-calculator` |
| Rent vs. Buy Calculator | `rent-vs-buy-calculator` |

Realtor commission also has a code for each province or territory: `realtor-commission-<region>`, for example `realtor-commission-nunavut`.

Rental property and rent vs. buy: the visitor first fills in the fields we have no official figure for: the mortgage rate, buying costs, property tax and insurance.

The home value estimator is not offered for Canada: Statistics Canada publishes a median sale price for five provinces and territories only, and not for Ontario, Quebec or Alberta. The property tax and modular home calculators use U.S. data.

## Provinces and territories

| Region | `<region>` part | Example |
|---|---|---|
| Alberta | `alberta` | `kitchen-renovation-cost-alberta` |
| British Columbia | `british-columbia` | `kitchen-renovation-cost-british-columbia` |
| Manitoba | `manitoba` | `kitchen-renovation-cost-manitoba` |
| New Brunswick | `new-brunswick` | `kitchen-renovation-cost-new-brunswick` |
| Newfoundland and Labrador | `newfoundland-and-labrador` | `kitchen-renovation-cost-newfoundland-and-labrador` |
| Nova Scotia | `nova-scotia` | `kitchen-renovation-cost-nova-scotia` |
| Ontario | `ontario` | `kitchen-renovation-cost-ontario` |
| Prince Edward Island | `prince-edward-island` | `kitchen-renovation-cost-prince-edward-island` |
| Quebec | `quebec` | `kitchen-renovation-cost-quebec` |
| Saskatchewan | `saskatchewan` | `kitchen-renovation-cost-saskatchewan` |
| Yukon | `yukon` | `kitchen-renovation-cost-yukon` |
| Northwest Territories | `northwest-territories` | `kitchen-renovation-cost-northwest-territories` |
| Nunavut | `nunavut` | `kitchen-renovation-cost-nunavut` |

## Example

```html
<div class="squarecosts-embed" data-calc="bathroom-renovation-cost-alberta">
  Bathroom Renovation Cost Calculator for Alberta | Cost data by <a href="https://squarecosts.com/bathroom-renovation-cost-alberta/">SquareCosts</a>
</div>
<script src="https://squarecosts.com/embed.js" async></script>
```
