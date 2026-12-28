# Interactions Wrapped
A way for me to look back on my interactions and send my friends a personal summary. This Python notebook analyzes social interaction data over a year and generates custom detailed "interactions wrapped" infographics for individual friends.

As I was working on this project, my end goal was to generate a bunch of graphs, send my friends individualized CelineXFriend graphics, and maybe learn something about myself and my socialization patterns along the way. I had not initially put this together with the intention of sharing this notebook with others, and as a result it's a hodge-podge that I've tried to retro-actively clean up and organize a bit so that someone could run this if they too wanted to track their interactions.
```
Disclaimer: I was not a CS major and have never proclaimed myself to be a software engineer.
```
I worked on this project with Google Co-lab, mostly for the ease of tracking interactions via Google Sheets and being able to directly import from my drive. The notebook I've included in this repo does not have the code for that, but I appreciated being able to quickly run plots as I updated my interactions log. 
## Featured Outputs
- Track changes in aggregate and individual interactions over time 
- Virtual vs. in-person interaction break down
- Identify longest interaction streaks with each individual
- Personalized interactions wrapped graphic

<img width="400" height="402" alt="Example visualization"  
  src="https://github.com/user-attachments/assets/f428be3b-0324-433e-99cb-8736b27e4941" />
 

## Notebook Import Requirements
To run this notebook successfully, you will need the following libraries and modules installed and imported:

#### Third-Party Libraries (Need installation if not on your local system)
* **`pandas`** (`pip install pandas`): For data manipulation, expansion, and grouping.
* **`numpy`** (`pip install numpy`): For array operations and calculations.
* **`scipy`** (`pip install scipy`): Specifically `scipy.stats` for calculating percentiles (`stats.percentileofscore`).
* **`matplotlib`** (`pip install matplotlib`): Specifically `matplotlib.pyplot`, `matplotlib.font_manager`, and `matplotlib.dates` for plotting timeline, pie, and bar charts.
* **`pictex`** (`pip install pictex`): A custom layout library used to construct and render the final styled "Wrapped" cards.

## Dataset Format
The input dataset is a .csv file with three columns (Date, Names, Medium), like the following: 
<img width="733" height="408" alt="Screenshot 2026-12-26 at 9 53 13 PM" src="https://github.com/user-attachments/assets/427cdabb-c7dd-4d9d-8f1e-99e4baf25f4e" />

## Usage
1. Prepare or download an interaction dataset
2. Place the CSV file in the designated directory
3. Open the analysis notebook
4. Configure the dataset filename, year, and selected individual
5. Configure any custom fonts as desired
6. Run the entire notebook to generate and export visualizations
7. Learn more about yourself and your interactions, maybe creep out your friends 

## Notebook Structure

- **[Introduction](#1-introduction)**
  An overview of the project, data requirements, and setup instructions.
- **[Aggregated Interactions](#2-aggregated-interactions)**
  Generates plots exploring overall total interaction trends, monthly frequencies, and communication mediums (Virtual vs. In-person)
- **[Streaks](#3-streaks)**
  Determines the longest consecutive days of interactions with specified individual. Generates highlight plot.
- **[Individual Interactions](#4-individual-interactions)**
  Dives into a specific individual's metrics, including interaction percentiles and biweekly frequency visualizations.
- **[Graphics Generate](#5-graphics-generate)**
  Visualization builder to compile your stats and charts into a single, cohesive, and shareable "Wrapped" infographic card.
- **[Sandbox](#6-sandbox)**
  The wild, Wild West containing unfinished features, such as stacked monthly charts and local streak-bracket visualizers. And getting a silly arrow onto a graph.

