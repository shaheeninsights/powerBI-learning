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
