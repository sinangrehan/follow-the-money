# Sinan Grehan

## Description

I'm going to visualize the campaign financing and it's effect on elections. I'm interested in showing how much money is being spent on elections (both specific ones and in aggregate), what the top donors are and who they donate to, which industries those donors come from, how much candidates receive, and even how each dollar might affect elections (if that isn't too much).

## Data Sources

(I'm treating these as mutually exclusive options, but a couple of these could be linked)

### Data Source 1: DIME Recipients/Candidates Aggregate Data (Stanford)

URL: https://data.stanford.edu/dime

Size: 479503 rows, 64 columns

Notes: It's a comprehenesive dataset by candidate on election funding (breakdowns by individual/PAC contribution, number of contributors), voting outcomes (primary and general), electoral office, and even political ideology. It's from 1979-2024. There's another source of data that I could link it to get more information on the contributors themselves (DIME Individual Donors/PACs Aggregate Data), but that one has substantially more rows.

## Questions


### Data Source 2: FEC Contributions from committees to candidates data

URL: https://www.fec.gov/data/browse-data/?tab=bulk-data


(For just the 2023-2024 election cycle)
Size: ~122 million rows, 22 columns

Notes: It seems like a lot of rows, but each row represents a single entity's (PAC, individual, party comittee, etc.) expenditures on a particular election. I can filter this down to just political action committees. I can also filter it down to just general elections. I don't know how much that would reduce it by, but I think it would be simple to write a script to do this for each election cycle.


## Questions

1. This data is good, but I know I can get cleaner (and potentially more informative) data from OpenSecrets' bulk data. From my understanding, OpenSecrets takes FEC data, cleans it, and adds its own data on top. I requested access, but they have yet to approve me (I've heard it takes 1-2 business days). If they do give me access, can I switch to using that data instead?

