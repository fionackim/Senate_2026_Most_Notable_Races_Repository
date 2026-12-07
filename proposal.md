

**Final Project: Revised Proposal**

Fiona Kim

University of Colorado Boulder

INFO 4617

Dr. Brian Keegan

December 7, 2026

**Research Question**

“How did campaign fundraising, spending and independent expenditures differ among candidates in four notable U.S. Senate races during the 2026 midterm elections?”

Voters, political researchers and news organizations might care about this because it could provide a better understanding of how much money goes into federal elections and where that money comes from. I am particularly interested in how much money candidates raise and spend compared to how much outside organizations spend supporting or opposing them. I expect Texas to have the highest overall campaign spending because of its large population. I would be surprised if outside organizations spent more money opposing certain candidates than those candidates spent on their own campaigns.

**Source and collection method**

I will use the Federal Election Commission’s OpenFEC API to collect publicly available campaign finance data from the 2026 election cycle. The Federal Election Commission provides access to financial reports submitted by candidates, political committees and outside organizations (Federal Election Commission, n.d.-a).

I will use Python and the requests library in a Jupyter Notebook to collect the data. I will use the candidate totals endpoint to retrieve financial information for Senate candidates in Iowa, Michigan, Ohio and Texas. I will filter my requests by election cycle, state and federal office.

I will also use the Schedule E endpoint to collect independent expenditure data. Independent expenditures are expenses made by outside individuals or organizations to support or oppose a candidate without coordinating with their campaign (Federal Election Commission, n.d.-b). The API returns data in JSON format. I will use pandas to organize the data into a DataFrame, select relevant columns and export the cleaned data as a CSV file.

**Scope and analysis**

My cleaned dataset contains 94 Senate candidate records from four states. There are 12 records from Iowa, 25 from Michigan, 16 from Ohio and 41 from Texas. I chose these four states because I was interested in comparing some of the most notable Senate races during the 2026 midterm elections. I will compare campaign receipts and disbursements across the four states. Receipts represent money received by a campaign, while disbursements represent money spent by a campaign. For each state, I will calculate the median campaign receipts and disbursements. Since some candidates have zero reported receipts or spending, I will also calculate the medians using only positive reported amounts. This will allow me to see how including candidates with little or no reported financial activity affects the overall comparison.

I will then identify the Democratic and Republican candidates with the highest reported campaign spending in each state. This will give me eight candidates to compare more closely. For each of these candidates, I will collect independent expenditure data and separate the amounts spent supporting and opposing them. I will make two bar charts to visualize my findings. The first will compare campaign spending between the highest spending Democratic and Republican candidates in each state. The second will compare campaign fundraising, campaign spending, outside support and outside opposition for all eight candidates. I will use Python in a Jupyter Notebook to analyze and chart the data. With pandas, I will load the CSV file, convert financial columns into numeric values, group candidates by state and political party and calculate the median financial amounts. I will also merge the independent expenditure data with the candidate financial data using candidate identification numbers. I will keep in mind that the dataset includes candidates who participated in primary elections as well as general elections. This means that the highest spending candidates may not necessarily be the candidates who appeared on the November ballot.

**Ethics and Feasibility**

**Terms of service and robots.txt**

I will collect the data using the Federal Election Commission’s official API. The FEC provides an API that allows users to access campaign finance information through automated requests (Federal Election Commission, n.d.-a). I will follow the API’s applicable usage limits and include a descriptive User-Agent in my candidate data requests. I will also include pauses between requests to avoid sending too many requests within a short period of time. Since I am accessing the data through the official API, I will not be crawling individual webpages. I will credit the Federal Election Commission as the original source of the data and keep my personal API key private.

**Personal information**

The data I will use comes from publicly available federal campaign finance disclosures. Although this information is public, some of the original API responses contain personal information that is unnecessary for my research question. I will exclude unnecessary address information from the cleaned dataset and keep the original raw responses out of my public GitHub repository. I used the Federal Election Commission’s candidate totals endpoint at:

[https\://api.open.fec.gov/v1/candidates/totals/](https://api.open.fec.gov/v1/candidates/totals/)

I set the election cycle to 2026, the office to the U.S. Senate and the states to Iowa, Michigan, Ohio and Texas. After collecting and cleaning the data on November 8, 2026, I had 94 candidate records. The fields I will use include candidate ID, candidate name, political party, state, office, receipts, disbursements, cash on hand, debts owed and financial reporting dates. I will also use the Federal Election Commission’s Schedule E endpoint at:

[https\://api.open.fec.gov/v1/schedules/schedule\_e/by\_candidate/](https://api.open.fec.gov/v1/schedules/schedule_e/by_candidate/)

I will use candidate identification numbers to match financial records with independent expenditure data. This will help prevent incorrectly matching candidates who may have similar names.

**Biggest risk and fallback**

The biggest risk is that campaign finance data can change as candidates and political committees submit additional reports or amend previous filings. Candidates may also have different financial reporting periods, which could affect the accuracy of my comparisons. Another limitation is that independent expenditures may include spending during both primary and general elections. This makes it difficult to determine how much outside spending was directed specifically toward the general election. The independent expenditure requests may also return incomplete results if a candidate has more records than the number included in the initial API response.

If I am unable to collect complete independent expenditure data, I can still compare campaign receipts and disbursements across the four states using my cleaned candidate dataset. I will identify any limitations in the outside spending data and avoid presenting incomplete amounts as final totals. I can compare how much money candidates raised and spent, but I cannot determine whether spending directly influenced election outcomes. There are several other factors that could have affected the results of each election.

**AI disclosure**

I used ChatGPT to help identify relevant data sources, understand the FEC API, troubleshoot Python code, and revise my updated project proposal.

**References**

Federal Election Commission. (n.d.-a). *OpenFEC API documentation.*

[https\://api.open.fec.gov/developers/](https://api.open.fec.gov/developers/)

Federal Election Commission. (n.d.-b). *Independent expenditures.*

[https\://www\.fec.gov/help-candidates-and-committees/making-independent-expenditures/](https://www.fec.gov/help-candidates-and-committees/making-independent-expenditures/)

Federal Election Commission. (n.d.-c). *Campaign finance data.*

[https\://www\.fec.gov/data/](https://www.fec.gov/data/)

