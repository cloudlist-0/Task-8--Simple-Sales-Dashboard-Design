Here is a short `README.md` file content explaining the process.

-----

```markdown
# Power BI Sales Dashboard - Task 8

This project involves creating a simple, interactive sales dashboard in Power BI Desktop as per the requirements outlined in "TASK 8 DA.pdf".

## Project Objective

The goal was to build a dashboard using the "Sample - Superstore.csv" dataset to visualize sales performance by month, region, and product category.

## Steps Taken

1.  **Data Loading:** The "Sample - Superstore.csv" file was imported into Power BI Desktop using the "Get Data (Text/CSV)" connector.

2.  **Data Transformation:** The Power Query Editor was used to perform a necessary transformation.
    * The **Order Date** column was used to create two new columns: one for "Month Name" and one for "Year".
    * These two columns were then merged to create a single **Month-Year** column (e.g., "January 2016") to enable proper chronological sorting and analysis in the line chart.

3.  **Dashboard Visualization:** The following visuals were created on the report canvas as specified by the task:
    * **Line Chart:** To show the trend of **Sales** over **Month-Year**.
    * **Stacked Bar Chart:** To compare **Sales** by **Region**.
    * **Donut Chart:** To show the breakdown of **Sales** by product **Category**.

4.  **Interactivity:**
    * A **Slicer** was added for the **Region** field, allowing the user to filter all visuals on the dashboard by a specific region.
```
