# Follow The Money

Sinan Grehan

## License

- **Data** (`www/sankey2020.json`) is derived from OpenSecrets.org bulk data and is
  licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/),
  the same license as the source data. Data: OpenSecrets.org.

## Description

The overarching purpose of this project is to visualize how Super PAC spending has impacted federal elections. The static visualization project attempts to explain the rise of Super PACs, how they spend their money, and which campaigns they support and oppose. The interactive visualization project directly maps these connections out between Donors, Super PACs, and Campaigns.

## Data Sources

Bonica, Adam. 2024. Database on Ideology, Money in Politics, and Elections: Public version 4.0 dime_recipients_1979_2024.csv. Stanford, CA: Stanford University Libraries. https://data.stanford.edu/dime.

Federal Election Commission. (2024). Independent expenditures, 2023–2024. Retrieved from https://www.fec.gov/data/browse-data/?tab=bulk-data

OpenSecrets. "OpenSecrets Bulk Data: 2020 Election Cycle." Data set. Accessed 11/7/2026. https://www.opensecrets.org/open-data.

![Interactive Visualization](interactivevis_screenshot.png)

[Link to interactive visualization](https://sinangrehan.github.io/follow-the-money/)

![Static Visualization](./static-viz/follow-the-money-infographic.svg)

## Repository Structure
```text
follow-the-money
├── README.md
├── AI.md
├── data
│  ├── dime_recipients_1979_2024.csv
│  ├── independent_expenditure_2024.csv  
│  ├── cands20.txt
│  ├── cmtes20.txt
│  ├── indivs20.txt
│  ├── indivs20_utf8.txt
│  ├── pacs20.txt
│  ├── opensecrets.db
│  └── opensecrets.db.wal
|
├── scratch
│  ├── example.json
│  └── recipients.ipynb
│  
├── src
|  ├── follow_the_money
|  |  └── __init__.py
│  ├── opensecrets.ipynb
│  └── recipients2.ipynb
│  
├── milestones
│  ├── static-proposal.md
|  ├── static-draft.md
|  └── draft_imgs
|     ├── draft1.png
|     ├── draft2.png
|     ├── draft3.png
|     ├── draft4.png
|     ├── draft5.png
|     ├── draft6.png
|     ├── draft7.png
|     └── draft8.png
|
├── static-viz
|  ├── chart1.pdf
|  ├── chart2.pdf
|  ├── chart3.pdf
|  ├── chart4.pdf
|  ├── chart5.pdf
|  ├── chart6.pdf
|  ├── chart7.pdf
|  └── follow-the-money-infographic.svg
|
└── www
|  ├── index.html
|  ├── style.css
|  └── sankey2020.json 

```