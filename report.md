

**Final Write Up Report: Campaign Fundraising and Spending in Four Notable 2026 U.S. Senate Races**

Fiona Kim

University of Colorado Boulder

INFO 4617

Dr. Brian Keegan

December 7, 2026

## **Introduction**

Campaign financing is an important part of American politics. During an election cycle, candidates raise and spend money on activities such as advertising, campaign events, staffing and voter outreach. Outside organizations can also spend money supporting or opposing candidates independently of their campaigns. With so many different sources of spending, it can be difficult to understand how much money is actually involved in an election.

For my final project, I decided to examine campaign fundraising and spending in four notable U.S. Senate races during the 2026 midterm elections. The four states I selected were Iowa, Michigan, Ohio and Texas. I was interested in comparing how much money candidates raised and spent across these states, as well as how much outside organizations spent supporting or opposing individual candidates.

My research question was, “How did campaign fundraising, spending and independent expenditures differ among candidates in four notable U.S. Senate races during the 2026 midterm elections?”

The intended audience for this project includes voters, journalists, political researchers and anyone interested in understanding campaign finance. Voters may be familiar with political advertisements but may not know whether those advertisements were paid for by a candidate's campaign or an independent organization. Understanding these financial differences can provide additional context about the amount of money involved in political campaigns.

I was particularly interested in whether the candidates who spent the most money through their own campaigns also received the most financial support from outside organizations. I also wanted to understand how much the results would differ when comparing individual candidates with the overall financial activity of candidates within each state.

## **Data Sources and Collection**

For this project, I collected data from the Federal Election Commission, also known as the FEC. The FEC provides publicly available campaign finance information through its OpenFEC application programming interface, or API. I chose the FEC because it provides financial information reported directly through federal campaign finance disclosures. Using the API also allowed me to collect information for multiple states and candidates in a consistent format.

I used Python in a Jupyter Notebook to collect the initial candidate financial data on November 8, 2026\. I imported the requests library to communicate with the API and pandas to organize the information returned by the requests. I used the candidate totals endpoint and filtered my requests by election cycle, state and federal office. I selected the 2026 election cycle, the U.S. Senate and the state abbreviations IA, MI, OH and TX. The API returned the information in JSON format. My collection code requested up to 100 records per page and checked whether additional pages were available. If additional pages were available, the code continued requesting results until it reached the final page.

After collecting the candidate information, I had 94 cleaned candidate records. Iowa contained 12 records, Michigan contained 25, Ohio contained 16 and Texas contained 41\. I also collected independent expenditure data using the FEC Schedule E endpoint. Independent expenditures are expenses made by individuals or organizations for communications that support or oppose a candidate without coordinating those expenditures with the candidate's campaign (Federal Election Commission, n.d.-b). This additional information allowed me to compare the financial activity of individual campaigns with spending from outside organizations.

## **Data Cleaning and Preparation**

After collecting the original data, I used pandas to convert the JSON responses into a DataFrame. The original responses contained several fields that were unnecessary for answering my research question, so I selected the columns that were most relevant to my analysis. The fields I kept included candidate ID, candidate name, political party, state, office, receipts, disbursements, cash on hand, debts owed and financial reporting dates.

I renamed several columns to make the dataset easier to understand. For example, I used candidate\_name for the candidate's name and party\_code for the political party abbreviation. I also converted the financial columns into numeric values so I could calculate and compare the reported amounts. I converted the reporting date columns into date formats and removed records that were missing a candidate ID or candidate name. I also removed duplicate candidate IDs to avoid including the same candidate more than once in the analysis.

After cleaning the data, I checked the number of records, missing values and duplicate candidate IDs. The final dataset contained 94 rows and 13 columns. There were no duplicate candidate IDs and no missing values in the receipts or disbursements columns. However, some candidates were missing reporting dates. I also noticed that several candidates had zero reported receipts or disbursements. This was important because including those records could significantly affect the median financial amounts for each state. I saved the cleaned dataset as a CSV file and created a smaller sample containing three records from each state. Both files are available in my GitHub repository.

## **Methods of Analysis**

I began my analysis by comparing campaign receipts and disbursements across the four states. Campaign receipts represent money received by a campaign, while disbursements represent money spent by a campaign. I decided to use the median because some candidates raised and spent significantly more money than others. Using the mean could make the typical campaign appear more financially active because of a small number of candidates with exceptionally large budgets. I first calculated the median receipts and disbursements using all 94 records. I then repeated the calculations using only records with positive reported amounts. I filtered receipts and disbursements separately so that a candidate with a positive value in one category could still be included in that comparison. I also grouped the data by state and political party to examine differences between candidates.

For a more detailed comparison, I identified the Democratic and Republican candidates with the highest reported disbursements in each state. This gave me eight candidates to examine individually. I used their candidate identification numbers to collect independent expenditure information. I separated the expenditures into two categories, outside support and outside opposition. I then calculated the reported amounts in each category and merged the results with the candidate financial information. Finally, I used Matplotlib to create two bar charts. The first compares campaign spending between the selected Democratic and Republican candidates. The second compares campaign receipts, campaign spending, outside support and outside opposition.

## **Findings**

### **Comparison of Campaign Finances Across States**

The first part of my analysis showed that the inclusion of candidates with zero reported financial activity had a significant effect on the median values. When I included all candidate records, Michigan and Texas both had median receipts and disbursements of zero dollars. Iowa had median receipts of \$288,489.23 and median disbursements of \$284,417.08. Ohio had median receipts of \$3,803.31 and median disbursements of \$3,707.02. After excluding zero values separately for each financial measure, the results changed considerably.

Iowa had the highest median campaign receipts and disbursements among candidates with positive reported amounts. Michigan had the second highest median amounts, followed by Ohio and Texas. One of the most interesting findings was that Texas had the lowest median receipts and spending despite having the largest number of candidate records. Texas had 41 candidate records, but only 16 reported positive disbursements. In comparison, Iowa had only 12 candidate records, with eight reporting positive disbursements.

This shows how differences in the number of candidates and their reported financial activity can affect comparisons between states. It also shows why it was useful to examine the data both with and without zero values.

### **Campaign Spending by Political Party**

For the second part of my analysis, I compared the Democratic and Republican candidates with the highest reported campaign spending in each state.

**Figure 1**

*Campaign Spending by Top Democratic and Republican Candidates*

![Campaign Spending by Party](party_spending_by_state.png)

*Note. Each bar represents the reported campaign disbursements of the highest spending candidate from each major political party within the selected state. Data was collected from the Federal Election Commission.*

The results showed that the highest spending Democratic candidate reported more campaign spending than the highest spending Republican candidate in each of the four states. In Iowa, Joshua Turek reported approximately \$21.22 million in campaign spending, while Ashley Hinson reported approximately \$13.90 million. In Michigan, Abdul El-Sayed reported approximately \$51.10 million in spending, compared to Michael Rogers at approximately \$19.37 million. In Ohio, Sherrod Brown reported approximately \$63.96 million in spending, while Jon Husted reported approximately \$15.66 million.

Texas had the largest difference between the two selected candidates. James Talarico reported approximately \$136.43 million in campaign spending, compared to Ken Paxton at approximately \$17.54 million. James Talarico also reported the highest campaign receipts among the selected candidates, with approximately \$146.35 million. I thought the results from Texas were particularly interesting because Texas had the lowest median spending among candidates with positive reported amounts, while also having the individual candidate with the highest reported spending.

This comparison shows how much financial activity can vary between candidates within the same state. Looking only at the median would have made it difficult to understand the scale of spending by the largest campaigns.

### **Campaign Finances and Independent Expenditures**

The second visualization includes independent expenditure data alongside campaign receipts and disbursements.

**Figure 2**

*Campaign Fundraising, Campaign Spending and Independent Expenditures by Candidate*

![Campaign and Outside Spending](campaign_outside_comparison.png)

*Note. Financial amounts are displayed in millions of dollars. Outside support and opposition represent the independent expenditure records retrieved through the FEC Schedule E endpoint. These amounts may be incomplete.*

One of the largest differences I observed was in Ohio. Sherrod Brown reported approximately \$68.41 million in campaign receipts and \$63.96 million in campaign spending. However, the independent expenditure records I retrieved showed approximately \$195.10 million in outside opposition spending associated with his candidacy. This means that the retrieved outside opposition spending was more than three times the amount reported by Brown's own campaign in disbursements. Jon Husted reported approximately \$15.66 million in campaign spending and received approximately \$38.02 million in outside support spending according to the retrieved records.

Michigan also showed substantial differences between campaign spending and independent expenditures. Michael Rogers reported approximately \$19.37 million in campaign spending, while the retrieved records showed approximately \$53.48 million in outside support and \$64.18 million in outside opposition. Abdul El-Sayed reported approximately \$51.10 million in campaign spending and faced approximately \$79.07 million in outside opposition spending.

In Texas, Ken Paxton reported approximately \$17.54 million in campaign spending, while the retrieved records showed approximately \$76.24 million in outside support. James Talarico reported significantly higher campaign spending but had approximately \$7.87 million in outside support in the retrieved records.

In Iowa, both selected candidates had more reported outside opposition spending than outside support spending.

These findings helped answer my research question by showing that candidates with larger campaign budgets did not always have the largest amounts of outside support. They also showed how much financial activity would be excluded if I only examined candidate campaign accounts. It is important to distinguish outside spending from money received directly by a campaign. Independent expenditures are made separately from candidate campaigns. Therefore, adding outside support to campaign receipts would misrepresent how much money a candidate's campaign actually received.

## **Discussion and Limitations**

One of the main things I learned from this project was how much the interpretation of campaign finance data depends on the measurements being used. When I compared median financial amounts, Iowa appeared to have the highest level of typical campaign spending among candidates with positive reported amounts. However, when I compared individual candidates, Texas had the candidate with the highest reported spending. Both findings are useful because they answer different questions about campaign financial activity.

Another important finding was the amount of spending associated with outside organizations. Before comparing independent expenditures with campaign financial totals, it was difficult to understand how much money was being spent supporting or opposing individual candidates outside their own campaigns.

**Limitations**

However, there were several limitations to my analysis.

The first limitation was the timing of data collection. Although I collected the initial candidate data on November 8, 2026, the financial reporting periods differed across candidates. Some candidates may have submitted additional reports or amendments after I collected the data. Additionally, 45 candidate records were missing a financial coverage end date. This made it difficult to determine whether all financial amounts covered comparable periods.

The second limitation was that my dataset included both primary and general election candidates. Selecting the highest spending candidate from each political party did not necessarily identify the final general election candidates. The independent expenditure data also included spending associated with different stages of the election cycle. An expenditure opposing a candidate during a primary election could benefit another candidate within the same political party.

Another limitation was that my independent expenditure collection code requested up to 100 records per candidate without retrieving additional pages. Consequently, some outside spending amounts may be incomplete. My findings involving independent expenditures are based on the records retrieved by my notebook.

Finally, I only examined four states. Ohio also held a special Senate election, which makes its circumstances different from the other three states. These differences limit how broadly I can apply my findings to other Senate races. If I continued this project, I would collect updated financial records, retrieve every available page of independent expenditure results and separate spending associated with primary and general elections. I would also consider including additional states and election results to explore relationships between campaign financing and electoral performance.

## **Ethics and Responsible Data Collection**

Throughout this project, I considered how to collect and share publicly available political information responsibly. I used the Federal Election Commission's official API to collect data. This allowed me to access structured financial information without crawling individual candidate webpages. My candidate collection code included an identifying User-Agent and pauses between requests. I used an API key for the independent expenditure requests and kept my personal credentials out of the public repository.

Although campaign finance disclosures are publicly available, some of the original API responses contained personal information that was unnecessary for my analysis. I excluded address information and withheld the complete raw API responses from my GitHub repository. I retained candidate names and identification numbers because they were necessary for comparing campaigns and matching independent expenditure records. I also included a sample dataset, a data dictionary and instructions explaining how to reproduce my analysis. These materials allow other users to understand how I collected, cleaned and analyzed the information.

## **Conclusion**

The purpose of this project was to examine differences in campaign fundraising, spending and independent expenditures across four notable U.S. Senate races during the 2026 midterm elections. My findings showed considerable differences in financial activity across candidates and states. Iowa had the highest median campaign receipts and disbursements among candidates with positive reported amounts, while Texas had the individual candidate with the highest reported campaign spending.

I also found that the highest spending Democratic candidate reported more campaign spending than the highest spending Republican candidate in each of the four states examined. The independent expenditure analysis provided additional information about the amount of money spent supporting and opposing individual candidates. In several cases, the retrieved outside spending amounts exceeded the financial expenditures reported by the candidates' own campaigns.

Overall, this project helped me better understand how campaign finance information can be collected and analyzed using publicly available web data. It also demonstrated the importance of examining multiple financial measurements, understanding how data was collected and recognizing limitations before drawing conclusions. Although my analysis cannot determine whether campaign spending caused specific election outcomes, it provides a clearer understanding of how campaign financial activity differed across these four races.

## **AI Disclosure**

I used ChatGPT to help understand the Federal Election Commission's API, troubleshoot Python code,  and revise portions of this written report and revised proposal.

## **References**

Federal Election Commission. (n.d.-a). *OpenFEC API documentation.*

[https\://api.open.fec.gov/developers/](https://api.open.fec.gov/developers/)

Federal Election Commission. (n.d.-b). *Making independent expenditures.*

[https\://www\.fec.gov/help-candidates-and-committees/making-independent-expenditures/](https://www.fec.gov/help-candidates-and-committees/making-independent-expenditures/?utm_source=chatgpt.com)

Federal Election Commission. (n.d.-c). *Campaign finance data.*

[https\://www\.fec.gov/data/](https://www.fec.gov/data/)
