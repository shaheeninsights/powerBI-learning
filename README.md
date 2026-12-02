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
