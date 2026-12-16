# Coffee shop menu engineering dashboard in Power BI

9 of 41 drinks are Stars, but the high-margin Puzzles earn even more. A Large earns $0.48 more margin per cup, and a drink visit that adds a bakery item is worth $9.18 instead of $5.29.

![Menu Matrix](images/01_menu_matrix.png)

## Context
Maven Roasters, a coffee chain with 3 stores in New York, is reprinting its menu board for the second half of the year. The owner wants to know which items earn their place, which need a new price or a better spot, which could go, and which combos are worth offering. Period analyzed: Jan – Jun 2023.

Business questions:
1. Which items are Stars, Plowhorses, Puzzles and Dogs?
2. How much margin does each class bring, and how sensitive is that to the cost assumption?
3. What should we do with each item?
4. Do larger sizes pay off?
5. What does an average visit look like?
6. Which drink and bakery pairs sell together more often than chance?
7. When and where do bakery add-ons drop?

## Data and cleaning
- Source: [Coffee Shop Sales](https://mavenanalytics.io/data-playground/coffee-shop-sales) from the Maven Analytics Data Playground: 149,116 sales lines, $698,812 in revenue, 3 stores, Jan – Jun 2023.
- No receipt number: lines with the same store, date and exact second count as one visit, which gives 116,790 estimated visits.
- Sizes are hidden in the product name (Latte Rg, Ethiopia Sm): a Size column is built from the suffix.
- No costs in the data: food cost is assumed by product type (15–35% of price). A what-if slider moves every cost by ±10 points. **The classes show the method, not the shop's real margins.**
- Some items sell at two prices, so the price stays in the fact table, not in the product table.
- `Menu.xlsx`: a product master written for this project (menu section, kind and a short description for each of the 80 items).
- Retail items and syrups are left out of the menu analysis: they have no cost and are not on the menu board.

## Model
Star schema: FactSales (1 row = 1 sales line, with an estimated Visit Key) and 4 dimensions (DimDate, DimHour, DimProduct and DimStore), with one-to-many relationships in a single direction. Four disconnected tables drive the controls: Menu Class, Pop Method (popularity rule), Pair Bakery and Cost Change (what-if). 32 DAX measures, including menu mix %, a median or classic 70% popularity threshold, a unit-weighted margin threshold, class and class color, basket measures and pair lift.

![Model](images/04_model.png)

## Findings (drinks, median rule, assumed costs)
- Popularity: every drink sells between 3,262 and 4,708 units, so the classic 70% rule calls all 41 drinks popular. The median rule gives a useful split: 9 Stars, 12 Plowhorses, 11 Puzzles, 9 Dogs.
- Margin: the 9 Stars bring 27.7% of the $420.7K drink margin. The 11 Puzzles bring more ($120.7K), and the 9 Dogs bring $74.0K in total.
- Sizes: a Large earns $0.48 more margin per cup than a Regular, and Large is 38.8% of all drink units.
- Baskets: 17.9% of drink visits add a bakery item. Those visits average $9.18, against $5.29 for drink-only visits. Scones are the top add-on for every drink type.
- Pairs: Ouro Brasileiro shot + Ginger Scone appear together in 688 visits, 15.8 times more often than chance. No other pair with 40+ visits passes 1.9. 913 of the 982 shots sold at $2.10 were in a visit with a Ginger Scone, which looks like a combo price (inferred, not stated in the data).
- Timing and stores: bakery attach peaks at 10 AM (19.8%) and drops to 15.6% at noon and 6 PM. Lower Manhattan attaches 21.0%, Astoria 16.9% and Hell's Kitchen 16.0%.

## Recommendations
1. Promote the 11 Puzzles (better spot on the board, suggest them at the till) before cutting any Dogs: they bring more margin than the Stars.
2. Make Large the default suggestion: +$0.48 margin per cup.
3. Offer a drink + scone deal at noon and 6 PM, when attach drops, and test it first in Hell's Kitchen.
4. Put the Ouro Brasileiro shot + Ginger Scone combo on the board officially.
5. Replace the assumed costs with real recipe costs before removing any item: the 9 Dogs depend on them.

## Dashboard pages
| Page | What it shows |
|---|---|
| Menu Matrix | Class cards, popularity vs margin scatter with thresholds, margin by class, ranked items, popularity rule and cost what-if |
| Actions & Sizes | Star margin, Large share, Large vs Regular, an action for every item, margin per cup by size and size mix by drink type |
| Pairings & Baskets | Visit cards, drink type × bakery type heatmap, pairs above chance and attach rate by hour and store |

![Actions & Sizes](images/02_actions_sizes.png)

![Pairings & Baskets](images/03_pairings.png)

## Files
- `Maven_Menu_Engineering.pbix`: the report.
- `Menu.xlsx`: the product master used by the model.
- The sales file is not included: download it from the Maven Analytics link above. To refresh, point the two queries to your own folder in Power Query (Home › Transform data › Advanced Editor).

## Tools
Power BI Desktop, Power Query and DAX.
