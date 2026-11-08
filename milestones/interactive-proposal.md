# Sinan Grehan

## Description

For my static project, one idea for a diagram I had was a Sankey diagram that connected Super PACs to candidates (in the spirit of "following the money"). I quickly realized that this would be way too cluttered. However, I thought that if I could introduce interactivity to that kind of visualization, that clutter can be reduced and it could be a clean (and theme-fitting) way of visualizing the flow of big money into elections. I want to make a fully interactive visualization on a publicly hosted website that allows users to click through and see the link between donors, Super PACs, and political campaigns. 

## Technical Plan re: Option A

I'm planning on Option A because as I mentioned above, I had an idea for one centerpiece visualization that would show the "flow" of money ("following the money").

My most ambitious idea: the user inputs either a donor, Super PAC, or candidate into a search bar with a dropdown, and the website then generates a Sankey diagram of all the relevant entities. The width of each path is proportional to the amount contributed. For a donor, it would draw the Sankey diagram of that donor's contributions to Super PACs, and then those Super PACs' contributions to candidates. I could even include a tooltip that could for example allow the user to hover over parts of the diagram (e.g. for candidates, total amount spent in their race, party affiliation, state; for Super PACs, their ideology score, total contributions received, etc.). The paths between Super PACs and candidates could be colored by whether the spending was in support or in opposition to that candidate. Finally, there could be an option to toggle between different election cycles. This will probably require a decent amount of fine tuning (e.g., there will probably need to be a threshold for donor/Super PAC spending to isolate the biggest spenders so there aren't too many nodes to be connected).

An easier version of is project: I would still generate a Sankey diagram as described and maybe include the coloring of whether spending was supportive/oppositional. However, it would be limited to one election cycle, and I probably wouldn't include a tooltip unless it's easy. I could even restrict the search bar to just donors. This is probably what I'm going to aim for as a first pass, and if I can get it with time to spare, I'll try for option A.

Libraries I'm considering using: d3.js, pandas, networkx. I think d3 has a Sankey diagram tool that I would probably use.

Here's d3's [Sankey diagram example]( https://observablehq.com/@d3/sankey-component), which has a very similar structure to what I would have (Sankey diagram with a dropdown and a tool tip).

Here's a [very basic Sankey diagram example](https://d3-graph-gallery.com/graph/sankey_basic.html) that I would use to help me learn how to build mine.

## Mockup

![Interactive Visualization Example](../interactive_concept.svg)

## Data Sources

- FEC bulk data for independent expenditures
- Open Secrets data 
- DIME data

### Data Source 1: FEC bulk data for independent expenditures (2024)

[Link](https://www.fec.gov/data/browse-data/?tab=bulk-data)

Size: 73450 rows, 23 columns

I used this in my static visualization. It's a file that lists independent expenditures from Super PACs for/against candidates. I joined it to DIME Super PAC data to filter it for Super PACs. Since I have this data on hand, I can start with it.

### Data Source 2: OpenSecrets data (individual contributions, candidates, pac to candidates)

(The link is hidden unless you make an OpenSecrets account): https://www.opensecrets.org/bulk-data/downloads#campaign-finance

These are 3 separate tables (all stored as .txt files for some reason)

Individual contributions (for 2020):
The .txt file is being weird and I can't open it or read it with pandas. I'll have to look at it a bit more later, but it seems like a large file that I would have to filter down.

Candidates (for 2020):
Size: 8059 rows, 25 columns

PACs (for 2020, would filter down to just Super PACs):
Size: 890577 rows, 17 columns


I didn't end up looking at this data for my static visualization because they gave me access later than anticipated. But now that I have access, it seems like this may be a better, cleaner source of data.

### Data Source 3: DIME Recipients/Candidates Aggregate Data (Stanford)

URL: https://data.stanford.edu/dime

Size: 479503 rows, 64 columns

There's some useful variables in this dataset that I can join onto the other data, such as ideology scores for Super PACs and candidates.

## Questions

1. Is this feasible or am I biting off more than I can chew?
2. The backend process is what I'm most concerned about. What is the best way of storing data and retrieving it off of a user's query? Should I:
    - Have all the Sankey diagrams already stored in the background for each query, where one diagram corresponds to one search entity?
    - Try to store all this on a remote server (if that's not too complicated) and retrieve it?
    - Make a direct pipeline that makes API calls to relevant data source websites, cleans and then gives it to the website?
