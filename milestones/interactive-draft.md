# Follow The Money

Sinan Grehan

## Goal

I haven't changed the goal of my visualization. The goal is again for a user to be able to see for the 2020 election, for a given entity, where does the money they received/spent go/come from. I'm definitely compromising between my more ambitious proposal and my baseline proposal (only doing one year, but including a tooltip with statistics, etc.). 

## Data Challenges

I'm currently depending on mock data (example.json). I have finished my actual data but it doesn't format well on the page, and I need to figure out if I want to display it all (if that's possible maybe through a zoom element), or if I want to make it so the user can only access it piecemeal by searching for an entity. 

Unsurprisingly I spend a vast majority of my time cleaning the data and thankfully it's ready (sankey2020.json). I've spent some of Thanksgiving and most of week 9 coding the interactive portions of the website. Right now I'm trying to implement the interactive components of the website (I recently finished making the tooltip, and I still need to make the search bar and checkboxes interactive).

## Walk Through

The user upon entering the website is prompted to search for an entity (e.g. Joe Biden) in the search bar. They can write in the search bar but not enter(I believe it's called a restricted combobox searchbar), and I'm hoping to implement some kind of fuzzy matching algorithm as they type to show relevant options in a popup list underneath the search bar. The user clicks on Joe Biden, and the page refreshes with a new Sankey diagram generated with a column of all the donors who donated to Super PACs, to all the Super PACs who spent (for and against) Joe Biden. The user can toggle for/against independent expenditures on and off, hiding the relevant paths (the page would probably have to refresh each time). Finally, the user would be able to scroll and hover over nodes and links, each displaying relevant information. The nodes show the name, and if applicable the party and office the candidate is running for election. The links show the expenditure amount and the proportion of this entity's total expenditures going towards the one being hovered over. The nodes for candidates are also colored by party, blue for Democrat, red for Republican, and yellow/orange for Other.

Note for graders: if you want to use the website, cd into the /www folder and then run python3 -m http.server 8000, then go to http://localhost:8000 to see it. Otherwise the data won't display on the page.

## Questions

1. My main question is, since I'm so deep into this project I'm having trouble understanding it from a new user's lens, does the website seem intuitive, and is there anything that needs more explaining? Like should I add a blurb about what this website is trying to do at the top? Does anything appear unclear and need more labeling? Also, is the tooltip too small? 

2. The background: I just realized this but since the Sankey diagram is going left to right and the background is red blending into blue, does that add an element of confusion? Do you think it's something that's worth changing? I was really happy with the aesthetic before I added the Sankey diagram but now I'm afraid that users will associate donors with red (republican) and candidates with blue (democrat), which is not really the point of the visualization (that republican donors back democratic candidates). 