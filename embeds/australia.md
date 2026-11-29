# Australia: calculator embed codes

Every calculator below works for every state. Pick the `data-calc` value from the table and use it in the standard code (see the [README](../README.md#how-to-embed)), or copy ready-made code from the [embed code generator](https://colchislab.github.io/squarecosts-calculators/).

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
