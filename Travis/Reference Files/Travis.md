# Travis's Project Plan and To-Do List

Use this checklist to complete the reporting work, coordinate the final merge, and verify the group's deliverables against the Brightspace instructions. Check off items as they are completed and keep calculations, tables, and charts in the final report—not only in working files.

## Project facts and submission rules

- **Team:** Four members; the assignment allows teams of 3–4.
- **Project weight:** 30% of the final grade.
- **Deadline:** December 16, 2026 at 11:59 PM.
- **Graded files:** One completed `project-submission.docx` and one presentation file. Other uploaded files do not count toward the grade.
- **Presentation:** 5–10 minutes and submitted as one file. Follow [SDEV1000 Group Presentations Instructions](./SDEV1000%20Group%20Presentations%20Instructions.docx) for the video and file-submission requirements. Slides may be used as visual aids, but do not submit only a slide deck if the instructions require a recording.

Use the [Brightspace assignment instructions](./assignment-Brightspace-instructions.txt) as the requirements source, the [project-submission template](<./project-submission(1).docx>) as the final report structure, and the [sales workbook](../sales_data%281%29.xlsx) as the analysis source.

> **Data sanity check:** The supplied workbook has 433 sales rows, 150 unique OrderIDs, 10 products, and a 60-day date range from January 28 through March 28, 2025. Verify these against the copy you use. They are useful checks, not substitutes for calculating the results.

## 1. Confirm the inputs and coordinate with the team

- [ ] Confirm everyone is working from the same sales workbook. The dataset has the fields `OrderID`, `Date`, `ProductID`, `ProductName`, `Category`, `Quantity`, `Price`, `DiscountApplied`, and `TotalPrice`.
- [ ] Ask Kaylee, Renson, and Keysean when their sections will be ready for review. Request complete, proofread work—not just a file or a placeholder.
- [ ] Agree on shared names and formatting for product IDs, categories, variable names, money, quantities, and dates.
- [ ] Keep an eye on handoffs: Travis owns final assembly, but each member should verify their own section after it is merged.

## 2. Complete Product Analysis

### Write and check the pseudocode

- [ ] Keep **two separate functions**: one for the top five and one for the bottom five products by total quantity sold.
- [ ] In each function, load the data with `loadSalesData()` as specified; it returns the list of sales records.
- [ ] Group rows by `ProductID`. Add each row's `Quantity` to that product's running total, and keep `ProductName` so the result can be labelled.
- [ ] Sort the product totals in the appropriate direction and return the first five. Use a consistent tie-breaker, such as ProductID ascending, and state the rule.
- [ ] Check that the pseudocode handles repeated sales rows for the same product. Do not rank individual transaction rows or use `TotalPrice` for this quantity-based analysis.

> **Keep the two requirements distinct:** The pseudocode functions explain how to find the results for any input. The separate “identify the top and bottom five” requirement asks for the actual calculated results from the workbook. Do not add a third combined function in place of those results.

### Calculate and present the results

- [ ] In Excel, make a PivotTable with ProductID and ProductName as row fields and **Sum of Quantity** as the value. Sort by the summed quantity.
- [ ] Record the top five and bottom five as labelled ranked lists. Include product name, ProductID, and total units sold.
- [ ] Create a labelled bar chart comparing product totals. A chart of all ten products, sorted by quantity, makes both ends easy to compare.
- [ ] Confirm the numbers in the chart match the lists and the PivotTable.

## 3. Complete Correlation Analysis

- [ ] Define the observations before calculating: a practical choice is each sales row's paired `Price` and `Quantity` values. Explain this choice so the reader knows what is being compared.
- [ ] Calculate the Pearson correlation coefficient, \(r\), using those paired values. In Excel, use `CORREL` on the Price and Quantity ranges.
- [ ] Explain that the sign of \(r\) indicates the direction of the linear relationship and its distance from zero indicates its strength. Describe both direction and strength in the context of these sales rows; correlation does not establish cause and effect.
- [ ] Include a scatter plot with Price and Quantity axes clearly labelled.
- [ ] Check that the reported coefficient, written interpretation, and plotted data agree.

## 4. Complete Probability Analysis

- [ ] State the event being measured. A clear interpretation is: the probability that a product has at least one sale on a randomly selected calendar day in the dataset's date range.
- [ ] For each product, use:

  `Probability = number of dates with at least one sale for that product / total calendar dates in the range`

- [ ] Build the complete inclusive date range, January 28–March 28, 2025 (60 days for this workbook). Add dates missing from the sales rows and count them as no sale for every product.
- [ ] Count a product at most once per date for this probability, even if it has multiple sales rows that day. State this rule.
- [ ] Include a daily product-by-date table or equivalent calculation evidence, plus the probability result for each product. Use a clear table or chart in the report and a visual in the presentation.
- [ ] Verify that each probability is between 0 and 1 (or 0% and 100%) and that all products use the same date-range denominator.

## 5. Complete Trend Analysis

- [ ] Sum `Quantity` by date to find sales-volume peaks, declines, and meaningful changes over time. Include no-sale dates as zero if they fall within the date range.
- [ ] Sum `Quantity` by Category and rank categories by units sold. Describe which categories perform best.
- [ ] Create a labelled line chart for the date trend and a labelled bar chart for category totals.
- [ ] Compare the findings in complete sentences. Identify specific peaks or declines and compare category totals; do not rely on charts without explaining what they show.
- [ ] Be precise that these charts compare **quantity sold**, not revenue, unless a separate revenue analysis is explicitly labelled.

## 6. Recommend system optimizations

- [ ] Describe at least two efficiency improvements for the inventory/sales system. For each, explain the current inefficiency, the proposed change, its expected benefit, and a trade-off.
- [ ] Keep recommendations consistent with the required search and sort algorithms. For example:
  - Maintain a ProductID lookup index for frequent searches. This can speed up lookups but requires extra memory and must be kept synchronized when products are added or removed.
  - Reuse a sorted product list for repeated name searches instead of sorting before every search. This saves repeated work but the ordering must be refreshed when inventory changes.
- [ ] Treat these as additional design recommendations; do not omit the required Binary Search, Linear Search, Merge Sort, or Bubble Sort pseudocode.
- [ ] If an optimization is already part of the design, explain why it is suitable and what benefit it provides.

## 7. Check the other members' sections against the brief

Use this as a handoff check before assembling the document:

- [ ] **Kaylee — Inventory structure and CRUD:** Problem analysis/decomposition; add, update, and remove functionality and pseudocode; validation; and a clear flowchart of the inventory process.
- [ ] **Renson — Search, sort, and algorithms:** ProductName Binary Search returns one product and operates on data sorted by ProductName; Category Linear Search returns **all** matching products; ProductID search returns one product and has a justification. Include the required name/category/price sorts, examples, time complexities, and benefits/drawbacks.
- [ ] **Keysean — Sales processing and statistics:** Problem analysis/decomposition; transaction flow with multiple items, stock checks and updates, insufficient-stock messages, payment prompt, per-product 5% discount for quantity 8 or more, and detailed receipt. Include total-revenue and average-transaction-value pseudocode, explanations, and calculated answers.
- [ ] **Travis — Product and remaining reporting:** Complete the Product, Correlation, Probability, Trend, and Optimization requirements in this checklist.
- [ ] **All members:** Make sure analysis uses complete sentences, pseudocode is readable, and charts/tables have titles, labels, units, and matching results.

> **Calculation check for Keysean:** `TotalPrice` is the line-item total including any discount, so sum it for total revenue. For average transaction value, first sum line-item `TotalPrice` by OrderID, then average the order totals. Do not average individual rows when an order can contain multiple line items.

## 8. Assemble and review the final report

- [ ] Start from the provided project-submission template and fill in the four actual team-member names. The template's fifth member slot is generic; do not invent a fifth member.
- [ ] Merge every required section into one `project-submission.docx`, in the template's order. Do not rely on separate member files to satisfy requirements because only the final report and presentation are graded.
- [ ] Check that the report contains the required problem analyses, flowcharts, modular pseudocode, statistical answers, labelled product lists, correlation/probability/trend explanations and visuals, algorithm justifications, and optimizations.
- [ ] Include the calculations and supporting tables/charts in the report itself. Add Excel chart screenshots for Correlation, Probability, and Trend Analysis, as requested by the project template.
- [ ] Check page breaks, headings, numbering, spelling, chart readability, units, formulas, and consistency of product/category names.
- [ ] Save the final report with the required filename: `project-submission.docx`.

## 9. Prepare and review the single presentation file

- [ ] Plan for a total of 5–10 minutes. A workable target is roughly 90 seconds each for Kaylee, Renson, and Keysean, and up to 2 minutes for Travis; rehearse and adjust to stay within the limit.
- [ ] Include every required presentation portion:
  - Inventory and sales-process analysis, flowcharts, and pseudocode summaries.
  - Total revenue and average transaction value, how they were calculated, and a suitable revenue or transaction-value visual.
  - Top and bottom five products, how the totals were calculated, and a product-comparison bar chart.
  - Correlation value, explanation, and scatter plot; probability results for each product, how they were calculated, and a visual.
  - Search/sort algorithm explanations, benefits, and drawbacks.
  - Implemented or proposed optimizations.
- [ ] Give each member a speaking part and a visual or example. Rehearse handoffs and check that all key text and charts are legible.
- [ ] Follow the separate presentation-instructions document for recording and export. Combine the sections into **one** final presentation file and attach the file directly to Brightspace as instructed.

## Final sign-off

- [ ] Every reported number can be traced to the supplied workbook and a stated calculation.
- [ ] Product quantities, revenue, order counts, probabilities, and date ranges use consistent definitions.
- [ ] All required sections are present in the two graded deliverables.
- [ ] Every member has reviewed their contribution in the merged report and final presentation.
- [ ] The final `project-submission.docx` and single presentation file are ready to submit before **December 16, 2026 at 11:59 PM**.
