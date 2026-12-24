# United States: calculator embed codes

Pick the `data-calc` value from the tables and use it in the standard code (see the [README](../README.md#how-to-embed)), or copy ready-made code from the [embed code generator](https://colchislab.github.io/squarecosts-calculators/).

## Construction calculators

Each one works for every state. The `data-calc` value is `<calculator>-cost-<region>`, and the link inside the box points to the same page: `https://squarecosts.com/<data-calc>/`.

| Calculator | `<calculator>` part |
|---|---|
| New Home Construction | `new-home-construction` |
| Home Addition | `home-addition` |
| Garage Construction | `garage-construction` |
| Whole-Home Renovation | `interior-renovation` |
| Bathroom Remodel | `bathroom-remodel` |
| Kitchen Remodel | `kitchen-remodel` |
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

One code covers the whole country: the visitor picks the state inside the calculator. Add `data-countries="us"` to show the United States only.

| Calculator | `data-calc` |
|---|---|
| Architect Fees Calculator | `architect-fees-calculator` |
| Interior Designer Cost Calculator | `interior-designer-fees-calculator` |
| Modular vs. Site-Built Home Cost Calculator | `modular-home-calculator` |
| Home Value Estimator | `home-value-estimator` |
| Renovation Cost & Value Calculator | `renovation-cost-and-value-calculator` |
| Build Cost vs. Home Value Calculator | `build-cost-vs-value-calculator` |
| Realtor Commission Calculator | `realtor-commission-calculator` |
| Property Tax Calculator | `property-tax-calculator` |
| Rental Property Calculator | `rental-property-calculator` |
| Rent vs. Buy Calculator | `rent-vs-buy-calculator` |

Realtor commission and property tax also have a code for each state: `realtor-commission-<region>` and `property-tax-<region>`, for example `property-tax-wyoming`.

## States

| Region | `<region>` part | Example |
|---|---|---|
| Alabama | `alabama` | `kitchen-remodel-cost-alabama` |
| Alaska | `alaska` | `kitchen-remodel-cost-alaska` |
| Arizona | `arizona` | `kitchen-remodel-cost-arizona` |
| Arkansas | `arkansas` | `kitchen-remodel-cost-arkansas` |
| California | `california` | `kitchen-remodel-cost-california` |
| Colorado | `colorado` | `kitchen-remodel-cost-colorado` |
| Connecticut | `connecticut` | `kitchen-remodel-cost-connecticut` |
| Delaware | `delaware` | `kitchen-remodel-cost-delaware` |
| District of Columbia | `district-of-columbia` | `kitchen-remodel-cost-district-of-columbia` |
| Florida | `florida` | `kitchen-remodel-cost-florida` |
| Georgia | `georgia` | `kitchen-remodel-cost-georgia` |
| Hawaii | `hawaii` | `kitchen-remodel-cost-hawaii` |
| Idaho | `idaho` | `kitchen-remodel-cost-idaho` |
| Illinois | `illinois` | `kitchen-remodel-cost-illinois` |
| Indiana | `indiana` | `kitchen-remodel-cost-indiana` |
| Iowa | `iowa` | `kitchen-remodel-cost-iowa` |
| Kansas | `kansas` | `kitchen-remodel-cost-kansas` |
| Kentucky | `kentucky` | `kitchen-remodel-cost-kentucky` |
| Louisiana | `louisiana` | `kitchen-remodel-cost-louisiana` |
| Maine | `maine` | `kitchen-remodel-cost-maine` |
| Maryland | `maryland` | `kitchen-remodel-cost-maryland` |
| Massachusetts | `massachusetts` | `kitchen-remodel-cost-massachusetts` |
| Michigan | `michigan` | `kitchen-remodel-cost-michigan` |
| Minnesota | `minnesota` | `kitchen-remodel-cost-minnesota` |
| Mississippi | `mississippi` | `kitchen-remodel-cost-mississippi` |
| Missouri | `missouri` | `kitchen-remodel-cost-missouri` |
| Montana | `montana` | `kitchen-remodel-cost-montana` |
| Nebraska | `nebraska` | `kitchen-remodel-cost-nebraska` |
| Nevada | `nevada` | `kitchen-remodel-cost-nevada` |
| New Hampshire | `new-hampshire` | `kitchen-remodel-cost-new-hampshire` |
| New Jersey | `new-jersey` | `kitchen-remodel-cost-new-jersey` |
| New Mexico | `new-mexico` | `kitchen-remodel-cost-new-mexico` |
| New York | `new-york` | `kitchen-remodel-cost-new-york` |
| North Carolina | `north-carolina` | `kitchen-remodel-cost-north-carolina` |
| North Dakota | `north-dakota` | `kitchen-remodel-cost-north-dakota` |
| Ohio | `ohio` | `kitchen-remodel-cost-ohio` |
| Oklahoma | `oklahoma` | `kitchen-remodel-cost-oklahoma` |
| Oregon | `oregon` | `kitchen-remodel-cost-oregon` |
| Pennsylvania | `pennsylvania` | `kitchen-remodel-cost-pennsylvania` |
| Rhode Island | `rhode-island` | `kitchen-remodel-cost-rhode-island` |
| South Carolina | `south-carolina` | `kitchen-remodel-cost-south-carolina` |
| South Dakota | `south-dakota` | `kitchen-remodel-cost-south-dakota` |
| Tennessee | `tennessee` | `kitchen-remodel-cost-tennessee` |
| Texas | `texas` | `kitchen-remodel-cost-texas` |
| Utah | `utah` | `kitchen-remodel-cost-utah` |
| Vermont | `vermont` | `kitchen-remodel-cost-vermont` |
| Virginia | `virginia` | `kitchen-remodel-cost-virginia` |
| Washington | `washington` | `kitchen-remodel-cost-washington` |
| West Virginia | `west-virginia` | `kitchen-remodel-cost-west-virginia` |
| Wisconsin | `wisconsin` | `kitchen-remodel-cost-wisconsin` |
| Wyoming | `wyoming` | `kitchen-remodel-cost-wyoming` |

## Example

```html
<div class="squarecosts-embed" data-calc="bathroom-remodel-cost-alabama">
  Bathroom Remodel Cost Calculator for Alabama | Cost data by <a href="https://squarecosts.com/bathroom-remodel-cost-alabama/">SquareCosts</a>
</div>
<script src="https://squarecosts.com/embed.js" async></script>
```
