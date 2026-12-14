# Day 1: Introduction to Power BI

## Learning Source

These notes are based on learning materials created by **Luke Barousse**, including his YouTube tutorial and GitHub resources. Luke is well known in the data analytics community for creating beginner-friendly and career-focused content for aspiring Data Analysts.

**Video Used:** https://youtu.be/FwjaHCVNBWA

---

## What is Power BI?

**Power BI** is Microsoft's Business Intelligence (BI) and Data Visualisation platform that helps organisations transform raw data into meaningful insights through interactive reports and dashboards.

It allows users to:

- Connect to multiple data sources
- Clean and transform data
- Build data models
- Create interactive visualisations
- Share insights with stakeholders

## Why is Power BI Important?

Businesses generate huge amounts of data every day:

- Sales transactions
- Customer information
- Marketing campaigns
- Financial records
- Supply chain data

Raw data alone has little value.

Power BI helps organisations answer questions such as:

- Which products sell best?
- What caused revenue to drop?
- Which customers generate the most profit?
- Where should we invest resources?

---

## What Does Business Intelligence (BI) Mean?

**Business Intelligence (BI)** refers to the process of collecting, analysing, and visualising business data to support decision-making.

### Without BI

A company has:

- Thousands of Excel files
- Multiple databases
- Different departments storing data separately

Decision makers struggle to understand what is happening.

### With BI

All data is:

- Combined
- Analysed
- Visualised

Decision makers can quickly identify:

- Trends
- Problems
- Opportunities
- Risks

### Real-World Example

Imagine you're a manager at Tesco.

Instead of receiving hundreds of spreadsheets daily, Power BI could provide a dashboard showing:

- Daily sales
- Top-selling products
- Underperforming stores
- Profit margins
- Stock levels

All in one place.

This is Business Intelligence in action.

---

## What is the Power BI Ecosystem?

Power BI is not just one application.

It consists of multiple tools that work together.

### 1. Power BI Desktop

The primary development tool used by analysts.

Used for:

- Connecting to data
- Cleaning data
- Building models
- Writing DAX calculations
- Creating reports

**Think of it as the place where you build reports.**

### 2. Power BI Service

Cloud-based platform accessed through a web browser.

Used for:

- Publishing reports
- Sharing dashboards
- Collaboration
- Scheduled refreshes
- Security management

**Think of it as the place where you share and consume reports.**

### 3. Workspaces

A collaborative environment inside Power BI Service.

Used by teams to:

- Store reports
- Manage permissions
- Publish dashboards
- Deploy Power BI Apps

**Think of a Workspace as a team folder for Power BI projects.**

### Simple Analogy

| Tool | Purpose |
|--------|--------|
| Power BI Desktop | Build reports |
| Power BI Service | Share reports |
| Workspace | Organise reports and collaborate |

---

## Why Install Power BI from the Microsoft Store?

### 1. Automatic Updates

- Always receive the latest features
- New functionality is installed automatically
- No manual downloads required

### 2. Efficient Downloads

- Only changed components are downloaded
- Smaller update sizes
- Faster updates

### 3. No Administrator Rights Required

- Easier installation
- Useful in corporate environments
- Reduces IT dependency

### 4. Smart Language and Regional Settings

Power BI automatically recognises:

- System language
- Date formats
- Number formats
- Regional settings

**Example**

UK:

`£1,234.56`

US:

`$1,234.56`

---

## Power BI User Interface (GUI) Overview

### Ribbon

Located at the top of the application.

Contains tabs such as:

- File
- Home
- Insert
- Modelling
- View
- Optimise
- Help

**Think of the Ribbon as the command centre of Power BI.**

### Views (Left Side Panel)

#### Report View

Used to:

- Build reports
- Create dashboards
- Add visualisations

#### Table View (Data View)

Used to:

- Inspect loaded data
- Review columns
- Change formatting
- Check data quality

Examples:

- Currency formatting
- Decimal places
- Data types

#### Model View

Used to:

- Create relationships
- Build data models
- Manage tables

#### DAX Query View

Used to:

- Write DAX queries
- Test calculations
- Troubleshoot measures

#### TMDL View

**TMDL = Tabular Model Definition Language**

Allows Power BI models to be represented as text files for version control and collaboration.

---

## Right-Hand Side Panes

### Filters Pane

Controls filtering.

Filter levels:

- Visual Level
- Page Level
- Report Level

### Visualisations Pane

Used to create charts and visuals.

Examples:

- Bar Chart
- Line Chart
- Pie Chart
- Map
- Matrix
- Table
- KPI Visual

Fields can be dragged into:

- X-Axis
- Y-Axis
- Values
- Legend
- Tooltips

### Data Pane

Displays available:

- Tables
- Columns
- Measures

Acts as the field list for report creation.

---

## Canvas

The main workspace in the centre of Power BI.

This is where reports are designed.

### Key Concept

| Excel | Power BI |
|---------|----------|
| Worksheet | Page |
| Workbook | Report |

---

## Home Tab

### Get Data

Used to connect to different data sources.

Examples:

- Excel Workbook
- CSV Files
- SQL Server
- Dataverse
- SharePoint
- Power BI Semantic Models
- Dataflows

### What is a Power BI Semantic Model?

A **Semantic Model** is a business-ready dataset that has already been prepared and organised.

Benefits:

- Consistent calculations
- Centralised data management
- Reduced duplication
- Faster report development

**Think of it as a trusted company-wide dataset.**

### Enter Data

Allows manual creation of small tables.

Useful for:

- Lookup tables
- Targets
- Parameters
- Small static datasets

---

## Insert Tab

### Visuals

Standard charts and graphics.

### AI Visuals

Examples:

- Key Influencers
- Decomposition Tree
- Q&A Visual

### Power Platform Integration

Integrates with:

- Power Apps
- Power Automate

### Sparklines

Small trend charts displayed inside tables and matrices.

---

## Modelling Tab

One of the most important tabs for Data Analysts.

### Relationships

Connect tables together.

Example:

`Sales Table → Customer Table`

### Measures

Dynamic calculations written using DAX.

Examples:

- Total Sales
- Profit Margin
- Average Sales

### Calendars

Date tables used for time intelligence.

Examples:

- Year-over-Year Growth
- Month-to-Date Sales
- Running Totals

---

## View Tab

Controls report appearance.

Used for:

- Themes
- Colour schemes
- Layout adjustments
- Showing/hiding panes
- Gridlines

---

## Optimise Tab

Used for performance improvements.

Focus areas:

- Query performance
- Report performance
- Refresh performance

Important when working with millions of records.

---

## Help Tab

Provides:

- Documentation
- Training resources
- Community support
- Feedback options

---

## File Menu

Contains common file operations.

Examples:

- Open
- Save
- Save As
- Import
- Export
- Share

### Important Tip

⚠️ Power BI Desktop has historically been known to crash occasionally when working with very large datasets.

**Save frequently.**

---

## File Extension

Power BI reports are saved as:

```text
.pbix
```

Think of a PBIX file as the Power BI equivalent of an Excel workbook.

---

## My Key Takeaways from Day 1

1. Power BI is Microsoft's leading Business Intelligence platform.
2. BI helps organisations make better decisions using data.
3. Power BI Desktop is where reports are built.
4. Power BI Service is where reports are published and shared.
5. Workspaces enable collaboration.
6. The Power BI interface consists of:
   - Ribbon
   - Views
   - Panes
   - Canvas
7. Data can be imported from numerous sources through Get Data.
8. Semantic Models provide trusted, reusable datasets.
9. Model View is used to define relationships between tables.
10. DAX powers calculations and business logic.
11. Reports consist of Pages, similar to Worksheets in Excel.
12. PBIX is the default Power BI file format.

---
# Day 2: Grand Tour (Dashboard Build)

## Step 1: Importing Data

### Data Source Types Supported in Power BI

Power BI can import data from a variety of sources:

1. **Files**
   - Excel Workbooks (`.xlsx`, `.xls`)
   - CSV files
   - Text files (`.txt`)
   - JSON files

2. **Databases**
   - SQL Server
   - Oracle
   - MySQL
   - PostgreSQL

3. **Cloud Services**
   - SharePoint
   - Azure Services
   - Salesforce
   - Dynamics 365

4. **Web Sources**
   - Web APIs
   - Web Pages
   - REST Services

### Example Dataset

For this dashboard build, the dataset used was **`job_postings_flat.csv`**, which contains job posting data from **2024**.

### Importing a CSV File into Power BI

1. Open **Power BI Desktop**.
2. Select **Home → Blank Report**.
3. Click **Get Data → Text/CSV**.
4. Select the `job_postings_flat.csv` file.
5. In the **Navigator** window, review the columns and data preview.
6. Click **Load**.

### Verifying the Import

After loading the dataset:

- Open the **Data Pane**.
- Confirm that a table named **`job_postings_flat`** appears.
- This indicates that the data has been successfully imported.

---

## Dashboard EDA (Exploratory Data Analysis)

### Verifying the Data

The **Table View** is the best place to verify that data has loaded correctly.

- Navigate to **Views → Table View**.
- Review the dataset in a rows-and-columns format.
- Check for missing values, incorrect data types, and formatting issues.

### Salary Formatting

To improve readability:

#### Yearly Salary
- Format as **Currency ($)**.
- Set **Decimal Places = 0**.

#### Hourly Salary
- Format as **Currency ($)**.
- Set **Decimal Places = 2**.

### Model View

The **Model View** is used to inspect relationships between tables.

In this project, only **one table** is available, so there are no relationships to configure or validate.

---

## Rough Dashboard Tour (What to Build?)

### Enabling Map Visuals

Before using map-based visuals:

1. Go to **File → Options and Settings → Options**.
2. Under **Global → Security**.
3. Enable:
   - **Map Visuals**
   - **Filled Map Visuals**
4. Click **OK**.

---

## Creating the Dashboard Layout

### Card 1: Total Job Postings

1. In **Report View**, select **Card Visual** from **Build Visual**.
2. Drag **`job_title_short`** into the card.
3. Power BI automatically applies an aggregation.
4. Open the field dropdown and change the aggregation to **Count**.

**Result:** Approximately **478.9K job postings**.

### Card 2: Average Yearly Salary

1. Copy and paste the first card.
2. Replace the field with **Salary Year Average**.
3. Power BI initially uses **Sum**.
4. Change the aggregation to **Average**.

Recommended adjustment:

- In **Table View → Column Tools**, set the salary-year column summarisation to **Average**.

### Card 3: Average Hourly Salary

1. Copy and paste the previous card.
2. Replace the field with **Salary Hourly Average**.
3. Power BI automatically applies the **Average** aggregation.

For consistency:

- In **Column Tools**, ensure that the salary-hourly field summarisation is also set to **Average**.

---

## Key Learning Points

- Learned the major data source categories available in Power BI.
- Imported a CSV dataset using **Get Data → Text/CSV**.
- Verified successful data loading using **Data View**.
- Applied salary formatting for better readability.
- Explored **Model View** and understood its purpose.
- Enabled map visuals for future geographic analysis.
- Built the first dashboard KPI cards:
  - Total Job Postings
  - Average Yearly Salary
  - Average Hourly Salary

# Day 3: Building Charts & Dashboard Formatting in Power BI

## Building Charts

### 1. Clustered Bar Chart
- Added a **Clustered Bar Chart** visual.
- Dragged **job_title_short** to both the X-axis and Y-axis.
- Power BI automatically generated a **Count of Job Titles** on the X-axis.

### 2. Map Visual
- Added a **Map** visual.
- Used **job_country** as the location field.
- Added **job_title_short** to the bubble size field to represent job counts by country.

### 3. Dashboard Title
- Navigated to the **Insert** tab.
- Added a **Text Box**.
- Entered the dashboard title:

> Data Jobs Dashboard

- Applied appropriate formatting to improve visibility and presentation.

---

## Dashboard Cleanup & Formatting

### Formatting the Page

Before formatting the page, ensure **no visual is selected**.

Using the **Format Page** option, explored the following settings:

- Page Information
- Canvas Settings
- Canvas Background
- Wallpaper
- Filter Pane
- Filter Cards

### Page Updates

- Renamed the page to **Data Jobs**.

### Formatting Visuals

Used the **Format Visual** pane to customise different visual elements such as:

- Callouts
- Images
- Cards
- Labels
- Values

### Bar Chart Formatting

#### Visual Settings
- Updated Y-Axis settings.
- Updated X-Axis settings.
- Turned **Gridlines Off**.

#### General Settings
Updated the chart title to:

> What are Top Data Jobs?

### Map Formatting

Updated the map title to:

> Where are Data Jobs?

### Card Visual Improvements

Added more descriptive labels to card visuals by:

1. Selecting the card visual.
2. Navigating to **Build Visual**.
3. Double-clicking the value field.
4. Renaming the field to a more meaningful label.

---

## Dashboard Filters

### Adding Interactive Filters

Added a filter using the **job_title_short** field.

Selected the following job titles:

- Data Analyst
- Data Engineer
- Data Scientist

This allows all dashboard visuals to update dynamically based on the selected roles.

---

## Grand Tour: Power BI Service

### Sharing Power BI Reports

There are two primary methods for sharing Power BI reports:

| Sharing Method | Pros | Cons |
|---------------|------|------|
| `.pbix` File | No account needed | Recipient must have Power BI Desktop installed |
| Power BI Service | Easy report sharing and collaboration | Requires a Power BI account |

---

## Key Learnings

- Created a Clustered Bar Chart to analyse job title distribution.
- Built a Map visual to display job opportunities by country.
- Added and formatted a dashboard title.
- Learned how to format pages and visuals using the Format pane.
- Improved readability by customising chart titles, labels, and card visuals.
- Implemented dashboard-wide filtering using job titles.
- Explored different methods of sharing Power BI reports through `.pbix` files and the Power BI Service.

# Day 4 - Visualizations

## Introduction

Today I explored the different visualizations available in Power BI and learned how they can be used to present data effectively.

The report is designed as an interactive learning guide:

- The first page acts as a navigation hub.
- Buttons are used to navigate between different visualization lessons.
- Pressing **Ctrl + Enter** on a button opens the corresponding lesson page.
- A **Home** button is available on each page to return to the main page using **Ctrl + Click** or **Ctrl + Enter**.

The report contains the following lessons:

1. **Column & Bar Charts** - Understanding the differences between column and bar charts.
2. **Line & Area Charts** - Visualizing trends over time.
3. **Common Charts** - Pie Charts, Donut Charts, Tree Maps, and other frequently used visuals.
4. **Map Charts** - Exploring the three map visualization options available in Power BI.
5. **Uncommon Charts** - Less commonly used visualizations and their use cases.
6. **Tables & Matrix** - Creating and formatting tabular reports.
7. **Cards** - Displaying key metrics and KPIs.
8. **Slicers** - Adding interactive filters for report users.
9. **Buttons & Bookmarks** - Creating navigation and interactive report experiences.

---

## Column vs Bar Chart

### Business Question

To understand the difference between a Column Chart and a Bar Chart, the following question was used:

> What is the highest paying job in data?

The dataset contains 10 distinct job titles, but this exercise focuses on data-related positions such as:

- Data Analyst
- Senior Data Analyst
- Data Scientist
- Senior Data Scientist
- Data Engineer
- Senior Data Engineer

---

### Step 1: Create a New Report

1. Open **Power BI Desktop**.
2. Create a **Blank Report**.

---

### Step 2: Import the Dataset

1. Go to **Home → Get Data**.
2. Select **Text/CSV**.
3. Browse to the dataset location.
4. Select **job_postings_flat.csv**.
5. Click **Open**.

---

### Step 3: Load the Data

1. Review the dataset in the **Navigator** window.
2. Ensure everything looks correct.
3. Click **Load**.

---

### Step 4: Review the Data

1. Select **job_postings_flat** from the Data Pane.
2. Open **Table View** from the Views Pane.
3. Check the imported data.
4. Format salary columns as:
   - Currency
   - 2 decimal places
5. Verify that all values appear correctly.

---

### Step 5: Create a Stacked Bar Chart

1. Return to **Report View**.
2. Add a **Stacked Bar Chart** visual.
3. Drag **Job Title** to the **Y-axis**.
4. Drag **Median Salary** to the **X-axis**.
5. Power BI automatically applies the **Sum** aggregation.
6. Change the aggregation from **Sum** to **Median**.

#### Why It Is a Bar Chart

- Data is displayed horizontally.
- Categories appear on the Y-axis.
- Values appear on the X-axis.

---

### Step 6: Format the Visual

#### Title Settings

- Title: **What is the highest paying job in data?**
- Font Size: **20.5**
- Alignment: **Centre**

#### Axis Settings

**Y-axis**
- No title required because the job titles are self-explanatory.

**X-axis**
- Title: **Median Yearly Salary ($USD)**

Formatting can be applied through:

**Format Visual → General → Title**

and

**Format Visual → X-axis**

---

### Step 7: Apply Filters

To focus only on data-related roles:

1. Open the **Filters Pane**.
2. Select the **Job Title** field.
3. Change **Filter Type** to **Advanced Filtering**.
4. Configure the filter as:

   - Show items when the value contains **"Data"**

5. Click **Apply Filter**.

---

### Filter Results

After applying the filter, the chart displays:

- Senior Data Scientist
- Senior Data Engineer
- Data Engineer
- Data Scientist
- Senior Data Analyst
- Data Analyst

This makes it easier to compare salaries across data-focused roles.

---

## Bar Chart vs Column Chart

| Bar Chart | Column Chart |
|------------|-------------|
| Horizontal orientation | Vertical orientation |
| Categories on Y-axis | Categories on X-axis |
| Values on X-axis | Values on Y-axis |
| Better for long category names | Better for quick visual comparisons |

### Key Takeaway

A **Bar Chart** was the better choice for this analysis because job titles are descriptive and easier to read when displayed horizontally.

# Day 5 - Power BI Visualisations (Column, Bar, Line & Area Charts)

## Clustered Column Chart

### Question
**What is the highest paying job globally considering the same six job titles, but looking at the top four countries for these job titles?**

### Steps Performed

1. Copied an existing visual and pasted it below the first chart.
2. Updated the chart title to the question above.
3. Changed the visual type to **Clustered Column Chart**.
4. Power BI automatically swapped the X-axis and Y-axis values, but the axis titles remained unchanged.
5. Opened **Focus Mode**.
6. Added:
   - **Job Country** to the X-axis.
   - **Job Title** to the Legend field.
7. Applied a **Top N Filter**:
   - Selected **Top N**.
   - Set it to show the **Top 4 Countries**.
   - Used **Job Country Count** as the "By Value" field.
   - Applied the filter.
8. Removed unnecessary individual visual filters from both visuals.

### Key Learning

Clustered Column Charts are useful for comparing values across categories while also comparing groups through legends.

---

## Stacked Column Chart

### Question
**What number of jobs mention a degree (for the top 6 jobs)?**

### Steps Performed

1. Copied the first visual instead of creating one from scratch.
2. Moved it to the top-right section of the report page.
3. Converted it into a **Stacked Column Chart**.
4. Added:
   - **Job Title Count** to the Y-axis.
   - **Job No Degree Mention** to the Legend field.
5. Updated the Y-axis title during cleanup.

### Key Learning

Stacked Column Charts help show both total values and how individual segments contribute to those totals.

---

## 100% Stacked Bar Chart

### Question
**What portion of jobs mention a degree?**

### Steps Performed

1. Copied the previous chart.
2. Converted it into a **100% Stacked Bar Chart**.
3. Opened **Focus Mode**.
4. Updated the chart title:
   - **Format Visual → General → Title**
5. Turned off the subtitle.
6. Updated the X-axis title to **Job Count**.
7. Moved the legend to the top-left.
8. Renamed the report page to **Column & Bar**.

### Key Learning

100% Stacked Charts focus on proportions and percentages rather than actual counts.

---

# Line & Area Charts

## Question

**What is the trend of jobs in 2024?**

### Steps Performed

1. Created a new report page.
2. Renamed it to **Line & Area**.
3. Inserted a **Line Chart**.
4. Added:
   - **Job Posted Date** to the X-axis.
   - **Job Title Short** to the Y-axis as Count.
5. Initially, only one point appeared because all records belonged to 2024.
6. Used the Date Hierarchy and kept only the **Month** level.
7. Updated the chart title to:

   > What is trend of jobs in 2024?

8. Turned off the subtitle.
9. Removed the X-axis title because the timeline was self-explanatory.
10. Updated the Y-axis title to **Job Count**.

### Analytics & Drill Down Exploration

1. Opened the **Analytics Pane**.
2. Attempted to add a Trend Line but the option was unavailable.
3. Added back all levels of the Date Hierarchy.
4. Drill controls became available:

   - ⬇ Drill Down
   - ⬆ Drill Up

5. Returned to Analytics.
6. Enabled the **Trend Line**.
7. Changed the Trend Line colour to light blue.
8. Explored Drill Down functionality across different hierarchy levels.

### Key Learning

Trend Lines often require continuous date fields or complete date hierarchies. Drill Down enables deeper analysis within a visual.

---

# Area Charts

## Stacked Area Chart

### Question

**What is the trend of data jobs in 2024?**

### Steps Performed

1. Copied the previous Line Chart.
2. Converted it into a **Stacked Area Chart**.
3. Updated the title.
4. Added **Job Title Short** to the Legend.
5. Renamed the field display name to **Job Title**.
6. Enabled the **Zoom Slider** for deeper exploration.

### Key Learning

Stacked Area Charts display trends over time while also highlighting category contributions.

---

## 100% Stacked Area Chart

### Question

**What is the proportion of data jobs in 2024?**

### Steps Performed

1. Copied the Stacked Area Chart.
2. Placed it in the bottom-right quadrant.
3. Updated the title.
4. Converted it to a **100% Stacked Area Chart**.

### Key Learning

100% Stacked Area Charts emphasise category share rather than actual values.

---

# Line & Column Chart

## Question

**Salary vs Hourly Pay of Data Jobs**

### Steps Performed

1. Copied a previous visual.
2. Updated the title.
3. Updated the Y-axis title.
4. Added:
   - **Salary Year Average**
   - **Salary Hour Average**
5. Changed aggregation from **Sum** to **Median** where appropriate.

### Key Learning

Line & Column Charts allow two related measures to be compared within a single visual.

---

# Day 5 Summary

## Charts Covered

- Clustered Column Chart
- Stacked Column Chart
- 100% Stacked Bar Chart
- Line Chart
- Stacked Area Chart
- 100% Stacked Area Chart
- Line & Column Chart

## New Concepts Learned

- Top N Filters
- Focus Mode
- Advanced Filters
- Legends
- Date Hierarchies
- Drill Down
- Drill Up
- Analytics Pane
- Trend Lines
- Zoom Slider
- Median Aggregation

## Key Takeaway

Day 5 focused on learning how different visualisations answer different business questions. I explored comparison charts, proportion charts, trend analysis charts, and combination charts while gaining hands-on experience with Drill Down, Trend Lines, the Analytics Pane, and Top N Filtering in Power BI.

# Day 6: Common Charts in Power BI

Today focused on some of the most commonly used visualisations in Power BI: **Pie Charts, Donut Charts, Treemaps, and Scatter Plots**. Each chart serves a different purpose and helps answer specific business questions using data visualisation.

---

# 🥧 Pie Chart

## Business Question
**What portion of job postings do not mention a degree requirement?**

### Purpose
A Pie Chart is useful when you want to visualise how a whole is divided into different categories. It works best when there are only a few categories and the goal is to compare proportions.

### Steps

1. Added a new report page and renamed it **Common Charts**.
2. Inserted a **Pie Chart** visual.
3. Entered **Focus Mode** for easier editing.
4. Dragged **job_no_degree_mention** into the **Legend** field.
5. Initially, no values appeared because the field also needed to be placed in **Values**.
6. Added **job_no_degree_mention** to **Values**.
7. Updated the chart title:
   - **Format Visual → General → Title**
8. Configured detail labels:
   - **Format Visual → Detail Labels**
   - **Label Contents → Category, Percentage of Total**
   - Set **Decimal Places = 0**
9. Turned **Legend Off** to reduce unnecessary clutter.

### Key Learning

- Pie charts are ideal for displaying parts of a whole.
- Keep the number of categories small to maintain readability.
- Displaying percentages directly on slices often removes the need for a legend.

### Best Practice

Avoid using pie charts when many categories exist, as differences become difficult to compare accurately. For datasets with multiple categories, a bar chart or treemap is often more effective.

---

# 🍩 Donut Chart

## Business Question
**What portion of job postings are Work From Home (WFH)?**

### Purpose

A Donut Chart is essentially a Pie Chart with a hollow centre. It offers similar insights while providing additional space for labels or key metrics.

### Steps

1. Copied the Pie Chart and pasted it in the top-right section of the report.
2. Changed the visual type from **Pie Chart** to **Donut Chart**.
3. Replaced the previous field with:
   - **job_work_from_home** in **Legend**
4. Added **job_work_from_home** to **Values**.
5. Removed the previous **job_no_degree_mention** field.
6. Turned off the centre label:
   - **Format Visual → Central Value → Off**
7. Updated the title to reflect the business question.
8. Modified the legend labels in **Build Visual** for improved readability.

### Key Learning

- Donut charts provide the same proportional comparison as pie charts while often appearing cleaner.
- They can be useful when comparing simple Yes/No style distributions.

---

# 🌳 Treemap

## Business Question
**What are the different types of data jobs based on schedule type?**

Examples:
- Full Time
- Part Time
- Temporary
- Volunteer
- Contract

### Purpose

Treemaps display hierarchical or categorical data using rectangles, where the size of each rectangle represents its value.

### Steps

1. Added a **Treemap** visual.
2. Added **job_schedule_type** to both **Category** and **Values**.
3. Updated the title.
4. Applied filters where required.
5. Applied gradient conditional formatting:
   - Minimum Value = Light Colour
   - Maximum Value = Dark Colour
6. Updated tooltips.
7. Renamed values to **Job Count**.
8. Displayed values as **Percentage of Grand Total**.

### Best Practice

Use darker colours for larger values and lighter colours for smaller values to create a clear visual hierarchy.

---

# 📊 Scatter Plot

## Business Question
**What is the relationship between Hourly Salary and Yearly Salary for Data Jobs?**

### Purpose

Scatter plots reveal relationships between two numerical variables and help identify trends, clusters, and outliers.

### Steps

1. Inserted a **Scatter Chart**.
2. Added:
   - **Yearly Salary** to X-axis
   - **Hourly Salary** to Y-axis
3. Set both aggregations to **Median**.
4. Added **job_title_short** to the Legend.
5. Updated the chart title.
6. Formatted markers:
   - Transparency = 10%
   - Border = On
   - Border Colour = Dark Blue
   - Border Width = 2 px
7. Turned off the legend.
8. Added a trend line from the Analytics pane.

### Why Use Median?

Median reduces the influence of salary outliers and provides a more representative measure of pay across job titles.

---

# Key Takeaways from Day 6

✅ Pie Charts show proportions of a whole.

✅ Donut Charts provide similar insights with a cleaner layout.

✅ Treemaps efficiently visualise category composition and relative importance.

✅ Scatter Plots reveal relationships between two numerical measures.

✅ Conditional formatting helps direct user attention.

✅ Median is often more reliable than the average when analysing salary data.

✅ Effective dashboards guide user focus towards the most important insights.

# Day 7 - Edit Interactions And Map Charts

## Edit Interactions

**Edit Interactions** is a Power BI feature used to control how one visual interacts with other visuals on a report page.

### Key Concept: Cross Filtering

When a visual is selected and **Edit Interactions** is enabled, different interaction icons appear on the other visuals on the page. These icons allow you to control how the selected visual affects other visuals.

### Example

- Selected the **Treemap** visual.
- For the **Pie Chart** and **Donut Chart**, changed the interaction to **Filter**.
- This allows the selected Treemap category to filter the other visuals rather than simply highlight them.

### Why Use Edit Interactions?

- Improves report readability.
- Gives better control over visual relationships.
- Allows choosing the most meaningful interaction between visuals.
- Helps reduce confusion when multiple charts are placed on the same report page.

---

# Visualisations - Map Charts

Power BI provides three built-in map visualisations:

1. **Map**
2. **Filled Map**
3. **ArcGIS Maps for Power BI**

---

## Enabling Map Visuals

### Steps

1. Created a new report page named **Map Charts**.
2. Navigated to:

   ```
   File → Options and Settings → Options → Global → Security
   ```

3. Confirmed that map and custom visual features were enabled.

---

# Map Chart

### Business Question

**Which countries do not mention degrees in their job postings?**

### Steps

1. Selected the **Map** visual from **Build Visual**.
2. Opened the visual in **Focus Mode**.
3. Added **Job Country** to the **Location** field.
4. Added **Count of Job Title Short** to **Bubble Size**.
5. Ensured country and job count fields were mapped correctly.
6. Added **Job No Degree Mention** to the **Legend** field.
7. Renamed the legend category to **No Degree Mentioned**.
8. Updated the chart title:

   ```
   Format Visual → General → Title
   ```

9. Enhanced the tooltip by adding **Median Salary**.

### Key Learning

- Bubble size represents the number of job postings.
- Legend helps distinguish postings that do not mention degree requirements.
- Tooltips provide additional context without cluttering the visual.

---

# Filled Map

### Business Question

**Where are job postings located globally?**

### Steps

1. Copied the existing Map chart and pasted it.
2. Changed the visual type to **Filled Map**.
3. Added **Country** to the **Legend** field.
4. Viewed the visual in **Focus Mode**.
5. Updated the chart title:

   ```
   Format Visual → General → Title
   ```

### Key Learning

- Filled Maps colour entire geographic regions rather than displaying bubbles.
- Useful for identifying geographical concentration and distribution patterns.

---

# ArcGIS Maps for Power BI

### Steps

1. Inserted the **ArcGIS Maps for Power BI** visual.
2. When prompted for sign-in, selected **Continue as Guest**.
3. Added **Job Country** to the **Location** field and renamed it to **Country**.
4. Added **Salary Year Avg** to the **Size** field.
5. Added:
   - **Salary Year Avg** to **Colour**
   - **Job Country** to **Tooltip**
6. Modified the colour gradient:
   
   ```
   Layers → Style Options → Colour Map Blues → Blue 3
   ```

7. Updated the chart title.

### Key Learning

- ArcGIS provides more advanced mapping capabilities than standard Map visuals.
- Visual size can represent salary values.
- Colour gradients help identify salary trends across countries.
- Tooltips provide additional details for deeper analysis.

---

## Day 7 Summary

### Concepts Covered

- Edit Interactions
- Cross Filtering
- Map Visuals in Power BI
- Enabling Map Features
- Map Chart Visual
- Filled Map Visual
- ArcGIS Maps for Power BI
- Tooltips and Formatting
- Colour Gradients in ArcGIS

### Key Takeaway

Understanding **Edit Interactions** helps create cleaner and more meaningful report experiences. Power BI's **Map**, **Filled Map**, and **ArcGIS** visuals each serve different geographical analysis needs, allowing data to be represented effectively based on the business question being answered.

# Day 8 – Uncommon Charts in Power BI

## Overview

Today I explored **Uncommon Charts** in Power BI, focusing on three main visualisations:

- Ribbon Chart
- Waterfall Chart
- Funnel Chart

I also looked at some additional visualisation options available in Power BI:

### AI Visuals
- Q&A
- Key Influencers
- Decomposition Tree
- Smart Narrative

### Power Platform & Advanced Visuals
- Paginated Reports
- Power Apps
- Power Automate
- Python Visuals
- R Visuals

These visuals can provide deeper insights and support more advanced reporting and analysis scenarios.

---

## Ribbon Charts

### Purpose

Ribbon Charts are used to show how values change over time while also highlighting changes in ranking between categories. They are particularly useful for identifying trends and comparing performance across multiple groups over a time series.

### Steps Completed

1. Created a new report page and named it **Uncommon Charts**.
2. Inserted a **Ribbon Chart** into the first quadrant of the report page.
3. Added **Job Posted Date** to the X-axis and displayed the data by **Quarter**.
4. Added **Median Yearly Salary** as the value.
5. Added **Job Title** to the **Legend** field to compare salaries across different roles.
6. Enabled the chart's line display to improve readability and make salary trends easier to follow over time.

### What I Learned

Ribbon Charts help visualise both value changes and ranking changes simultaneously. They are useful when analysing how different categories move up or down in performance over a period of time.

---

## Waterfall Charts

### Why and When to Use Them

A Waterfall Chart displays how individual increases and decreases contribute to a final total value. The visual resembles a waterfall because each step builds upon the previous one.

This chart type is commonly used in financial reporting to show how different factors contribute positively or negatively to a final result, such as revenue, profit, costs, or salary components.

For this exercise, the chart was used to show a breakdown of a Data Analyst salary.

### Steps Completed

1. Inserted a **Waterfall Chart**.
2. Added **Compensation Components (Comp)** to the **Category** field.
3. Added **Amount** to the **Y-axis** field.
4. Activated **Focus Mode** for a clearer view of the visual.
5. Updated the colour formatting to improve readability:
   - Increased visibility of the **Light Blue** colour for positive values.
   - Changed decreases to **Dark Grey**.
   - Set the **Total** value colour to **Dark Blue**.

### What I Learned

Waterfall Charts clearly show how different elements contribute to a final value. They are widely used in finance and business reporting because they make it easy to understand gains, losses, and overall totals.

---

## Funnel Charts

### Purpose

Funnel Charts are used to visualise stages within a process and show how values decrease as they move through each stage. They are commonly used to track sales pipelines, recruitment processes, and application workflows.

For this exercise, the chart was used to analyse **Job Applications per Stage**.

### Steps Completed

1. Inserted a **Funnel Chart** and viewed it in **Focus Mode**.
2. Entered the required data.
3. Added **Stage** to the **Category** field.
4. Added **Applicants** to the **Values** field.
5. Improved readability by changing the value formatting:
   - Opened **Format Visual**.
   - Set **Decimal Places** to **1**.

### What I Learned

Funnel Charts make it easy to identify where the largest drop-offs occur within a process. They are particularly useful for monitoring recruitment pipelines, customer journeys, and sales conversions.

---

## Key Takeaways

- Learned how to create and configure Ribbon, Waterfall, and Funnel Charts.
- Explored several AI-powered visuals available in Power BI.
- Learned how Ribbon Charts display changes in ranking over time.
- Understood how Waterfall Charts explain the positive and negative contributions that make up a final total.
- Used Funnel Charts to analyse progression through different stages of a process.
- Practised formatting visuals to improve report readability and presentation quality.

# Day 9 - Tables, Quick Measures, Matrix, Conditional Formatting and Sparklines

## Tables

Today I learned how to create and customise **Table visuals** in Power BI to display detailed row-level information from a dataset.

### Creating a Table Visual

1. Created a new blank page and renamed it **Tables**.
2. Added a **Table** visual from **Build Visual**.
3. Added the following fields as columns:
   - `job_title_short`
   - `job_title`
   - `company_name`
   - `salary_year_avg`
   - `job_schedule_type`

### Understanding Aggregation

When I added `salary_year_avg` to the table, Power BI automatically applied **Sum** aggregation.

#### What does "Sum" mean?

Power BI treats numeric columns as values that can be mathematically aggregated. When **Sum** is selected, Power BI adds together all values in that column.

For example:

| Salary |
|----------|
| £50,000 |
| £60,000 |
| £70,000 |

Using **Sum** would produce:

**£180,000**

This is useful when analysing figures such as:

- Total sales
- Total revenue
- Total profit
- Total quantity sold

However, for salary analysis, summing salaries often creates unrealistic totals because salaries are individual values rather than figures that should be added together.

Other common aggregation methods include:

- **Average** - Calculates the mean value.
- **Median** - Finds the middle value after sorting.
- **Minimum** - Shows the lowest value.
- **Maximum** - Shows the highest value.
- **Don't Summarise** - Displays the original value without performing any calculation.

For salary data, **Median** is often preferred because it is less affected by extremely high or low salaries and gives a better representation of a typical salary.

### Applying Filters

Applied a filter to `salary_year_avg`:

- Selected **salary_year_avg**
- Changed filter condition to:
  - **Show items when value is not blank**

This removed records where salary information was missing and improved data quality within the visual.

---

# Quick Measures

Today I also explored **Quick Measures**, which allow Power BI to automatically generate DAX calculations.

### What are Quick Measures?

Quick Measures provide a guided interface for creating calculations without manually writing DAX from scratch. Power BI generates the underlying DAX formula based on the options selected.

### Creating a Salary Star Rating Measure

1. Selected **Modeling → Quick Measure**.
2. Chose:
   - **Text**
   - **Star Rating**
3. Selected:
   - Base Value: `salary_year_avg`
   - Aggregation: **Median**
4. Set star rating thresholds:
   - Lowest salary rating: **75,000**
   - Highest salary rating: **150,000**
   - Number of stars: **5**
5. Power BI generated the DAX calculation automatically.
6. Updated:
   - Measure Name: `Salary Star Rating`
   - Home Table: `job_postings_fact`
7. The new measure appeared in the Fields pane with a **calculator icon**, indicating that it is a measure.

### Why use Median for the Star Rating?

Using the **Median salary** provides a more reliable comparison because extremely high salaries do not distort the rating calculation as much as they would when using an Average.

The result was a visual salary rating system where jobs receive between **1 and 5 stars** depending on their median salary range.

---

# Matrix Visual

Today I learned how to use the **Matrix** visual, which is similar to a Pivot Table in Excel.

### Creating the Matrix

1. Added a **Matrix** visual below the table.
2. Added:
   - `job_title_short` to **Rows**
   - `job_country` to **Columns**

### Counting Jobs

1. Added `job_title_short` to **Values**.
2. Changed aggregation from **First** to **Count**.

#### Why Count?

The **Count** aggregation counts how many records exist for each category.

For example:

| Job Title |
|------------|
| Data Analyst |
| Data Analyst |
| Data Scientist |

Power BI would display:

- Data Analyst = 2
- Data Scientist = 1

This helps measure job demand across categories.

### Simplifying the Matrix

The matrix contained too much information, so I removed:

- `job_country`

This made the visual easier to read.

### Adding Salary Metrics

Added:

- `salary_year_avg`
- `salary_hour_avg`

Changed both aggregations to:

- **Median**

This enabled salary comparisons across different job roles.

### Creating Hierarchies

To introduce drill-down functionality:

1. Added **Quarter** from the `job_posted_date` hierarchy under the Rows section.
2. Created a hierarchy where data could be explored at multiple levels.

This allows users to expand and collapse categories to see more detailed information.

### Formatting the Matrix

Used **Format Visual** to improve readability:

- Display units set to thousands (**K**)
- Reduced unnecessary decimal places
- Improved the appearance of salary values

This made large salary figures easier to read and compare.

---

# Conditional Formatting

Conditional formatting allows visual cues to be applied based on values, helping important patterns stand out immediately.

## Matrix Conditional Formatting

### Job Count Background Colour

1. Selected the Job Count field.
2. Opened:
   - Down Arrow → Conditional Formatting → Background Colour
3. Chose:
   - Format Style: **Gradient**
   - Lowest Value: Light Blue
   - Highest Value: Dark Blue

#### Result

Jobs with higher counts appeared darker, making high-demand positions easier to identify.

### Salary Data Bars

Applied conditional formatting to yearly salary values:

1. Conditional Formatting → Data Bars
2. Selected:
   - Format Style: Data Bar
   - Positive Bar: Light Blue
   - Negative Bar: Red
   - Axis: Black

#### Result

Power BI displayed salary values alongside proportional bars, making comparisons much quicker than reading numbers alone.

### Hourly Salary Data Bars

Applied the same formatting approach to hourly salary values to create consistent visual comparisons.

---

## Table Conditional Formatting

### Salary Data Bars

Using Focus Mode:

1. Selected Yearly Salary.
2. Applied:
   - Conditional Formatting → Data Bars
3. Configured:
   - Positive Bar: Light Blue
   - Negative Bar: Lightest Blue

This created a visual representation of salary size while still displaying the underlying value.

### Job Type Icons

Applied icon-based conditional formatting to `job_schedule_type`.

1. Opened:
   - Conditional Formatting → Icons
2. Selected:
   - Format: Rules

Configured rules such as:

- Full Time = Green Icon
- Part Time = Yellow Icon
- Contractor = Green Icon

#### Benefit

Icons provide an immediate visual indication of job schedule type without requiring users to read every value.

---

# Sparklines

Today I learned how to add **Sparklines** to a Matrix visual.

### Creating a Sparkline

Using Matrix Focus Mode:

1. Selected **Add Sparkline**.
2. Configured:
   - Y-Axis: `job_title_short`
   - Summarisation: **Count**
3. Added the sparkline to the matrix.
4. Opened **Edit Sparkline**.
5. Changed the X-Axis to:
   - Month from the `job_posted_date` hierarchy.
6. Renamed the generated field to:
   - **Job Trends**

### What are Sparklines?

Sparklines are miniature charts that appear inside a table or matrix cell.

They help show trends over time while using very little space.

### Benefits of Sparklines

- Display trends directly within a table or matrix.
- Reduce the need for separate charts.
- Make it easier to identify growth or decline patterns.
- Improve dashboard readability and analytical insight.

### Key Learning

Today I learned how Power BI tables and matrices can be enhanced through aggregations, quick measures, conditional formatting, and sparklines. I also learned how Quick Measures generate DAX automatically, how Median provides better salary analysis than Sum for salary datasets, and how visual enhancements can make large datasets easier to interpret and analyse.

# Day 10 – Cards in Power BI

## Cards

Cards are one of the most important visualisations in Power BI because they display key metrics and summary information at a glance. They help users quickly understand the most important data points without needing to analyse detailed tables or charts.

Cards are typically placed at the top of a report or dashboard because they highlight the key information that users need to see first.

Power BI provides several card-style visuals, including:

1. Card
2. Multi-Row Card
3. KPI Card
4. Gauge Card
5. New Card (Enhanced Card)

These visuals are commonly used to display KPIs (Key Performance Indicators), totals, averages, percentages, targets, and other important business metrics.

---

## Building Cards

### Steps Completed

1. Created a new report page and named it **Cards**.
2. Added a **Card** visual from the Visualisations pane.
3. Dragged **salary_year_avg** into the Fields section.
4. Changed the aggregation from **Sum** to **Median**.
5. Updated the card title/caption to:

   **Median Yearly Salary ($USD)**

6. Applied formatting through:

   **Format Visual → Callout Value**

   - Adjusted the font size
   - Changed text formatting
   - Updated alignment settings

7. Formatted the label and value separately to improve readability.

---

### Using Categories in a Card

A card can also display category information alongside a value.

For example:

- **Value:** Median Yearly Salary
- **Category:** Job Title

Adding a category provides additional context to the displayed metric, helping users understand what the number represents.

---

## Gauge Card

A Gauge Card is used to measure progress towards a goal or target. It provides a visual indication of how close a value is to a desired result.

### Steps Completed

1. Inserted a **Gauge Card** in the top-right corner of the report page.
2. Added **salary_year_avg** as the Value field.
3. Power BI automatically generated a gauge with a default scale.

Initially:

- Minimum value was automatically set.
- The gauge positioned the indicator around the middle of the visual based on the data range.

4. Additional fields can be configured:

   - **Minimum Value**
   - **Maximum Value**
   - **Target Value**

5. Dragged salary values into the Minimum and Maximum fields to define the range.
6. Used the **Average Salary** as the Target Value.

---

### Why Use a Gauge?

Gauge visuals are useful when comparing current performance against a target.

Examples include:

- Sales achieved versus sales target
- Budget spent versus allocated budget
- Current salary versus average market salary

A gauge allows users to instantly understand whether a metric is below, meeting, or exceeding expectations.

---

## KPI Card

A KPI (Key Performance Indicator) Card is designed to show a key metric together with its performance trend over time.

### What is a Callout?

The **Callout Value** is the large, prominent number displayed on a KPI or Card visual.

Its purpose is to draw the user's attention to the most important metric being reported.

For example:

- £55,000 Median Salary
- £1.2M Total Sales
- 85% Customer Satisfaction

The callout value is the primary figure users should notice immediately when viewing the report.

---

### Steps Completed

1. Copied the original Card visual.
2. Pasted it underneath the Gauge Card.
3. Changed the visual type from **Card** to **KPI**.
4. Kept **Median Yearly Salary** as the Value field.
5. Added **job_posted_date** to the Trend Axis.
6. Changed the Trend Axis to display data by month.
7. Opened the visual in **Focus Mode** to view it in greater detail.

---

### Understanding the KPI Visual

The KPI visual displays:

- A large callout value showing the current metric.
- A trend line in the background showing how the metric changes over time.

In this example:

- The callout displays the **Median Yearly Salary**.
- The trend line shows how median salaries vary across different months based on the job posting date.

This combination allows users to see both the current value and its historical trend in a single visual.

---

### What is a Target Value?

A **Target Value** represents the goal or benchmark that the current metric should achieve.

Examples:

| Metric | Current Value | Target Value |
|----------|----------|----------|
| Sales Revenue | £95,000 | £100,000 |
| Customer Satisfaction | 88% | 90% |
| Average Salary | £65,000 | £70,000 |

The KPI visual compares the current value against the target and indicates whether performance is:

- Above target
- Meeting target
- Below target

---

### Target Value in This Exercise

The dataset did not contain a dedicated target value.

To understand how KPI targets work, I used **Median Yearly Salary** as the Target Value.

Although this is not a real business target, it demonstrates how KPI visuals compare actual performance against a benchmark and how target indicators appear within the visual.

---

## Key Learning Points

- Cards are used to display important summary metrics that users should notice immediately.
- Card visuals are commonly positioned at the top of dashboards and reports.
- Aggregations such as Sum, Average, and Median can be used depending on the analysis requirement.
- Categories can be added to provide additional context to a card.
- Gauge Cards help compare current values against targets and show progress visually.
- KPI Cards combine a callout value with a trend line to display both current performance and historical trends.
- A callout value is the main figure highlighted within a card visual.
- Target values provide benchmarks that allow users to evaluate performance quickly.
- Focus Mode can be used to analyse visuals in greater detail.

# Day 11 – Slicers in Power BI

## Overview

Today I learned about **Slicers**, one of the most useful interactive features in Power BI. Slicers allow report users to filter data visually, making it easier to explore information, focus on specific categories, and uncover deeper insights without modifying the underlying report.

Slicers enhance user experience by providing a simple way to interact with report data and dynamically update visuals based on selections.

---

# Major Types of Slicers

Power BI provides three primary styles of slicers:

### 1. Vertical List
- Displays values in a traditional list format.
- Suitable when there are many options available.
- Users can select one or multiple values based on slicer settings.

### 2. Tile
- Displays values as clickable buttons or tiles.
- Creates a more visually appealing and user-friendly experience.
- Useful for categorical data with a smaller number of options.

### 3. Dropdown
- Displays values in a dropdown menu.
- Saves report space while still allowing filtering functionality.
- Ideal when reports contain numerous slicers or limited canvas space.

---

# Creating a Slicer

To explore slicers, I created a dedicated report page called **Slicers**.

### Steps Completed

1. Created a new report page and named it **Slicers**.
2. Inserted a slicer visual onto the report canvas.
3. Entered Focus Mode to examine the slicer more closely.
4. Added the **job_title_short** field to the slicer.

By default, the slicer allowed a single selection at a time, enabling users to filter report visuals based on one job title.

---

# Exploring Slicer Settings

Under **Format Visual → Slicer Settings**, I explored the available slicer styles:

- Vertical List
- Tile
- Dropdown

To test the interaction with report visuals, I copied an existing report page containing column and bar charts and used the slicer to filter the displayed data.

### Additional Features Explored

#### Clear Selections
- Allows users to quickly remove current selections.
- Resets the slicer filter.

#### Search Option
- Helps users find values quickly within long lists.
- Particularly useful when working with large datasets.

#### Multi-Select Functionality

Under:

**Format Visual → Selection**

I explored:

- Select Multiple With CTRL
- Show "Select All"

These settings allow users greater flexibility when applying filters.

---

# Tile Slicer

I changed the slicer style from a Vertical List to a **Tile**.

### Observations

- Functionality remained the same.
- Filtering behaviour was unchanged.
- The interface became more visually engaging.
- Multiple categories could still be selected depending on slicer settings.

This style is especially useful for dashboards where user experience and ease of interaction are important.

---

# Numerical and Date Slicers

Power BI also supports slicers for dates and numeric values.

## Date Slicer

### Steps Completed

1. Inserted a new slicer visual.
2. Added the **job_posted_date** field.
3. Power BI automatically selected the **Date Picker** slicer style.

Under:

**Format Visual → Visual → Options**

I explored several date filtering methods:

- Between
- Before
- After
- Relative Date
- Relative Time

### Understanding Date Slicer Types

| Type | Purpose |
|--------|----------|
| Between | Filter data within a selected date range |
| Before | Show records before a specific date |
| After | Show records after a specific date |
| Relative Date | Filter using periods such as last 30 days, last month, or this year |
| Relative Time | Filter using dynamic time ranges based on the current date and time |

Relative date filtering is particularly useful for reports that are refreshed regularly and need to always show recent data.

---

## Numerical Slicer

### Steps Completed

1. Copied and pasted the date slicer.
2. Replaced the field with **salary_year_avg**.
3. Changed the slicer type to **Between**.

This created a salary range selector that allows users to define minimum and maximum salary values.

### Benefits

- Helps focus on specific salary bands.
- Makes trend analysis easier.
- Allows users to interactively filter high- and low-paying roles.

I also gave meaningful names to each slicer to improve report usability and organisation.

---

# Syncing Slicers

Sometimes the same filter is needed across multiple report pages. Instead of creating separate slicers on every page, Power BI provides a **Sync Slicers** feature.

### Steps Completed

1. Copied the **job_title_short Tile Slicer**.
2. Pasted it onto the **Column & Bar** report page.
3. A dialogue box appeared with the options:
   - Sync
   - Sync and Link
   - Don't Sync

For more advanced control, I opened:

**View → Sync Slicers**

This opened the **Sync Slicers Pane**.

### Features of Sync Slicers

- Displays all report pages.
- Allows slicers to be synchronised across pages.
- Makes slicers visible or hidden on selected pages.
- Ensures users maintain the same filter selections while navigating through reports.

### Benefit

Syncing slicers improves consistency across reports and provides a smoother user experience by preventing users from repeatedly selecting the same filters on different pages.

---

# Clear Slicer Button

Although slicers include a built-in **Clear Selections** option, it may not always be obvious to report users.

To improve usability, Power BI provides a dedicated button for clearing all slicers.

### Steps Completed

1. Navigated to:

   **Insert → Elements → Buttons → Clear All Slicers**

2. Added the button to the top of the report page.
3. Applied some formatting to improve its appearance.

### Testing

The button successfully cleared all active slicer selections.

In Power BI Desktop, the action can be tested using **Ctrl + Click**.

### Benefits

- Easier for users to discover than the default slicer clear option.
- Improves report navigation.
- Provides a better overall user experience.

---

# Apply All Slicers Button

I also learned about the **Apply All Slicers** button.

### Purpose

Instead of refreshing report visuals every time a slicer selection changes, Power BI can wait until users finish making their selections and then apply them all at once.

### Benefits

- Reduces unnecessary visual refreshes.
- Improves report performance.
- Particularly useful when working with large datasets, complex calculations, or reports containing many visuals.

This feature can provide a smoother experience for users when multiple filters need to be applied simultaneously.

---

# Key Takeaways

- Slicers provide an intuitive way for users to interact with report data.
- Power BI supports Vertical List, Tile, and Dropdown slicers.
- Date and numerical slicers allow filtering using ranges and dynamic criteria.
- Search and multi-select options improve slicer usability.
- Sync Slicers enables consistent filtering across multiple report pages.
- Clear All Slicers buttons make reports more user-friendly.
- Apply All Slicers can improve performance when working with larger datasets.
- Effective use of slicers turns static reports into interactive analytical dashboards that help users explore data and discover insights more efficiently.
