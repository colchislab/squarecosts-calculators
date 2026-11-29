# Canada: calculator embed codes

Every calculator below works for every province. Pick the `data-calc` value from the table and use it in the standard code (see the [README](../README.md#how-to-embed)), or copy ready-made code from the [embed code generator](https://colchislab.github.io/squarecosts-calculators/).

The `data-calc` value is always `<calculator>-cost-<region>`. The link inside the box must point to the same page: `https://squarecosts.com/<data-calc>/`.

## Calculators

| Calculator | `<calculator>` part |
|---|---|
| New Home Construction | `new-home-construction` |
| Home Addition | `home-addition` |
| Garage Construction | `garage-construction` |
| Whole-Home Renovation | `interior-renovation` |
| Bathroom Remodel | `bathroom-renovation` |
| Kitchen Remodel | `kitchen-renovation` |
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
