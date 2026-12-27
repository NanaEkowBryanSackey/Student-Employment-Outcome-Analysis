# Student Employment Outcome Analysis (Excel)

An Excel analysis of jobs and earnings for recent graduates across 172 college majors.
The main finding: the major you choose makes a big difference. Median earnings range from
$22,000 to $110,000, and 103 of the 172 majors have unemployment above 6%.

**Author:** Nana Ekow Bryan Sackey | **Tool:** Microsoft Excel | **Workbook:** [Student_Employment_Analysis.xlsx](Student_Employment_Analysis.xlsx)

<p>
  <a href="images/most_popular_majors.png"><img src="images/most_popular_majors.png" width="49%" alt="Psychology is the most popular major among the top 5"></a>
  <a href="images/highest_lowest_earnings.png"><img src="images/highest_lowest_earnings.png" width="49%" alt="Petroleum Engineering earns 5 times as much as Library Science"></a>
  <a href="images/earnings_by_gender_split.png"><img src="images/earnings_by_gender_split.png" width="49%" alt="Male-dominated majors have higher median earnings"></a>
  <a href="images/largest_earnings_spread.png"><img src="images/largest_earnings_spread.png" width="49%" alt="Astronomy and Astrophysics has the largest earnings spread"></a>
</p>

## Business Problem

College leaders and career advisers want to know which majors lead to jobs and good pay,
and where graduates struggle the most. The goal is to find where career support and
employer partnerships would help students most. Completed as a Data in Motion milestone project.

## Dataset

Source: [FiveThirtyEight - College Majors](https://github.com/fivethirtyeight/data/blob/master/college-majors/readme.md)
(`recent-grads.csv`), based on the American Community Survey 2010-2012. It covers recent
graduates under 28.

- 173 majors in 16 major categories. Each row is a major, not a single student.
- Columns include graduate counts by gender, employment, full-time and part-time work,
  unemployment rate, median earnings, and jobs that do or don't need a degree.
- Food Science was removed because its graduate count and gender fields are blank,
  which leaves 172 majors.

## What I Did

- Kept the raw data on its own sheet and built a separate clean sheet as an Excel table.
- Added calculated columns:

| Column | How it's calculated |
|---|---|
| Gender Dominance | Predominantly Female if women are over 70%, Predominantly Male if under 30%, otherwise Mixed |
| Full-Time Year-Round Rate | Full-time, year-round workers / total graduates |
| Part-Time Rate | Part-time workers / total graduates |
| Above 6% Unemployed | Flags majors with unemployment above 6% |
| Earnings Spread | 75th percentile earnings - 25th percentile earnings |
| College Job Rate | Jobs that need a degree / employed graduates (blank if no one is employed) |

- Built 11 PivotTables and 12 charts, one analysis sheet per question, and a Recommendation sheet.

## Key Findings

### 1. Earnings depend heavily on the major

Petroleum Engineering has the highest median earnings at $110,000, five times Library
Science at $22,000. Astronomy and Astrophysics has the widest range between its 25th and
75th percentile earners ($77,500).

### 2. Some fields have much higher unemployment

Social Science has the highest average unemployment rate at 9.6%, about twice Physical
Sciences at 4.7%. Law & Public Policy (9.1%) and Arts (9.0%) are close behind. 103 of the
172 majors are above 6%.

### 3. Male-dominated majors pay more

Majors where over 70% of graduates are men average $52,094 in median earnings, compared
with $33,162 for majors where over 70% are women. This compares majors, not people in
the same job.

### 4. Popular majors don't guarantee better outcomes

Psychology has the most graduates (393,735), but a major's popularity shows little
connection to how many of its graduates get full-time, year-round work.

### 5. Some majors lead more directly to degree-level jobs

Nursing has the highest share of employed graduates in jobs that need a degree (83.8%).
Communications & Journalism has the highest average number of graduates in low-wage jobs,
about 15 times Agriculture & Natural Resources.

## Recommendations

1. Focus career support on the fields with the highest unemployment (Social Science, Law & Public Policy, Arts): internships, employer partnerships and job-placement help.
2. Add practical, in-demand skills and certifications to lower-earning programs to widen graduates' options.
3. Use salary and employment data in career advising so students can compare majors before they choose.

## Notes

- Category unemployment rates and the gender earnings comparison are averages of each major's figures, not totals across all graduates.
- The data is from 2010-2012, so it shows patterns between majors rather than today's job market.
