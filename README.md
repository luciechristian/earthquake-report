1. What is this?
This project generates an automated report analyzing recent earthquake data using R and Quarto.
2. Data source
The data comes from the USGS Earthquake Catalog:
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson
Source: U.S. Geological Survey (USGS)
Update frequency: Updated in real time (feed reflects earthquakes from the past 24 hours)
3. How to run it
Step 1: Clone the repository
git clone <your-repo-url>
cd <your-repo-name>
Step 2: Install required R packages
Open R or RStudio and run:
install.packages(c("tidyverse", "httr2", "quarto"))
Step 3: Render the report
In R, run:
quarto::quarto_render("index.qmd")
Alternatively, click the Render button in RStudio.
4. What it produces
A rendered HTML report:
_site/index.html
The report includes:
Cleaned and processed earthquake data
Summary tables and/or visualizations (depending on your scripts)# earthquake-report
# earthquake-report
# earthquake-report
