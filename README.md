# Deli Food Waste Dashboard (Power BI)

A six-page Power BI report for a Circle K style deli counter in Ireland. It shows what food is wasted, why and when, how much to prepare, and what could be saved.

**All data in `Deli_Waste_Data.xlsx` is generated sample data.** The products, costs, prices and quantities are not real Circle K figures. This is an independent project, not an official Circle K product.

![Overview page](docs/images/overview.jpg)

[Watch the 58-second walkthrough](docs/dashboard-walkthrough.mp4)

**Tools:** Power BI, DAX, Power Query and Excel. Built with AI assistance.

## Open it

1. Open `Deli Waste Dashboard.pbix` in Power BI Desktop. The data is already loaded.
2. In Power BI Desktop, hold **Ctrl** and click a page button in the top bar to move between pages. After publishing, a normal click works.
3. To refresh the data, first go to **Home > Transform data > Edit parameters** and set `DataFile` to the full path of `Data/Deli_Waste_Data.xlsx` on your computer.

The `.pbip` file and the two folders beside it are the same dashboard as readable source files, useful for GitHub. Opening the `.pbip` needs the preview option **Store reports using enhanced metadata format (PBIR)**.

## Pages

| Page | Question it answers |
|---|---|
| Overview | How much are we wasting, and where? |
| Daily Check | What happened on this day, against a usual one? |
| Products and Reasons | Which products and reasons cost the most? |
| Time and Shifts | When does waste happen? |
| Prep Planner | How much should we prepare? |
| Savings | What could we save in a year? |

### Daily Check

![Daily Check page](docs/images/daily-check.jpg)

### Products and Reasons

![Products and Reasons page](docs/images/products-and-reasons.jpg)

### Time and Shifts

![Time and Shifts page](docs/images/time-and-shifts.jpg)

### Prep Planner

![Prep Planner page](docs/images/prep-planner.jpg)

### Savings

![Savings page](docs/images/savings.jpg)

## Use it with your own records

1. Open `Data/Deli_Waste_Log_BLANK.xlsx`. Check the products, costs and prices first.
2. Type over the example row in **Waste Log** and **Daily Production**, then add a row for each entry.
3. Save and close the workbook. Set `DataFile` to its path, then refresh.

The comparisons need history: the Daily Check needs earlier weeks of the same weekday, and the Prep Planner works best after 8 weeks.

## Data model

Two fact tables, `Waste` and `Production`, share the `Date`, `Product` and `Daypart` dimensions. `Reason` filters `Waste` only. `Period` filters `Date` and counts back from the latest day in the log.

## How the main figures work

- **Waste %** = ingredient cost of wasted food / ingredient cost of food made.
- **Suggested prep** = average sales for the weekday over the last 8 weeks + safety buffer, rounded up for each product and part of the day.
- **Sold out** = everything made was sold. Real demand may then be higher than sales show.
- **Yearly figures** scale the selected period to 365 days. They are estimates.
- **Reduced sales** count only food marked "Can Sell Reduced" in the Reasons sheet. Hot food past its hold time is excluded.
- **Assumptions to replace:** the 10% waste target and 50% price cut in the Settings sheet.

## What is in this repository

| Path | Contents |
|---|---|
| `Deli Waste Dashboard.pbix` | The finished dashboard with its data |
| `Deli Waste Dashboard.pbip` | Opens the source version below |
| `Deli Waste Dashboard.Report` | Report pages and visuals as text files |
| `Deli Waste Dashboard.SemanticModel` | Tables, relationships and DAX measures as text files |
| `Data` | Sample data and a blank log |
| `docs` | Screenshots and video |
