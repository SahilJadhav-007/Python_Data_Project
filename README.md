## 1. What are the most demanded skills for the top 3 data roles in India?

To identify the most in-demand skills for the top 3 data-related roles in India, I filtered job postings specific to India and analyzed the skills required for the most popular positions. 

The analysis focused on identifying the top technical skills requested for roles such as Data Analyst, Data Engineer, and Data Scientist. By grouping and comparing skill frequencies, this project highlights which skills are most valuable for different career paths in the data industry.

The visualization also compares skill demand percentages across job roles, helping understand which technologies are consistently required in the Indian job market.

View the notebook with detailed analysis here: [2_Skills_Demand](Project/2_Skills_Demand.ipynb)

## Top Skills for Data Roles in India

This visualization compares the most demanded technical skills across top data-related roles in India.

![Skill Demand Chart](Project/Images/Top_Skills_For_Top_Roles.png)

### Insights

- Python and SQL emerged as the most consistently demanded skills across major data-related roles in India.

- Data Analysts showed higher demand for visualization and reporting tools, while Data Engineers required more specialized technical and cloud-related skills.

- Data Scientists demonstrated a balanced demand for programming, database, and analytical skills.

- Skill demand percentages provided a clearer understanding of market requirements compared to raw job posting counts alone.

- Certain core skills appeared repeatedly across multiple job categories, highlighting their importance for building a strong foundation in data careers.

### Key Code Snippet

```python
df_skills_count = df_skills.groupby(
    ['job_skills', 'job_title_short']
).size().reset_index(name='skill_count')

df_job_title_count = df_India['job_title_short'].value_counts().reset_index(name='jobs_total')

df_skills_perc = pd.merge(
    df_skills_count,
    df_job_title_count,
    how='left',
    on='job_title_short'
)

df_skills_perc['skill_percent'] = (
    100 * df_skills_perc['skill_count']
    / df_skills_perc['jobs_total']
)

sns.barplot(
    data=df_plot,
    x='skill_percent',
    y='job_skills',
    hue='skill_count',
    palette='dark:b_r'
)
```

## 2. How did the demand for Data Analyst skills change throughout the year in India?

To analyze how skill demand evolved over time for Data Analyst roles in India, I filtered job postings specific to Indian Data Analyst positions and tracked the frequency of required skills across different months of the year.

The analysis focused on identifying trends in the most requested technical skills by calculating monthly skill demand percentages. A pivot table was used to organize skill frequencies month-wise, allowing better comparison of changing demand patterns throughout the year.

The visualization highlights how consistently certain skills appeared in job postings and helps identify the technologies that remained important for Data Analyst roles over time.

View the notebook with detailed analysis here: [Skill Trend Analysis Notebook](Project/3_Skills_Trend.ipynb)

---

## Trending Skills for Data Analysts in India

This visualization shows the monthly trend of the most demanded technical skills for Data Analyst roles in India during the year.

![Trending Skills Chart](Project/Images/Skills_demand_DataAnalysis_India.png)

---

### Insights

- Python and SQL remained consistently in demand throughout the year, indicating their importance as core Data Analyst skills.

- Certain visualization and reporting tools maintained stable demand across multiple months, highlighting the continued importance of data communication skills.

- The percentage-based analysis helped normalize monthly job posting fluctuations, providing a more accurate comparison of skill demand trends.

- Some technical skills showed noticeable increases during specific periods of the year, suggesting changing hiring priorities in the Indian job market.

- Core analytical and database-related skills consistently appeared across job postings, reinforcing their importance for aspiring Data Analysts.

---

### Key Code Snippet

```python
df_DA_India_pivot = df_DA_India_explode.pivot_table(
    index='job_posted_month_no',
    columns='job_skills',
    aggfunc='size',
    fill_value=0
)

df_DA_India_pivot.loc['Total'] = df_DA_India_pivot.sum()

df_DA_India_pivot = df_DA_India_pivot[
    df_DA_India_pivot.loc['Total']
    .sort_values(ascending=False).index
]

df_DA_India_Percent = df_DA_India_pivot.div(
    DA_totals / 100,
    axis=0
)

sns.lineplot(
    data=df_plot,
    dashes=False,
    palette='tab10'
)
```

## 3.1 What are the salary trends for top data-related roles in India?

This analysis explores salary distributions across the most popular data-related job roles in India using salary information from job postings.

The project focuses on comparing yearly salary ranges between different data careers such as Data Analyst, Data Scientist, Data Engineer, Machine Learning Engineer, and Software Engineer. By using boxplot visualizations, the analysis highlights salary spread, median salary levels, and high-paying outlier opportunities within each role.

The visualization helps understand:
- Which data roles generally offer higher salaries
- Salary variability across different job categories
- The presence of exceptionally high-paying positions
- How specialized technical roles compare with analytical roles in terms of compensation

View the notebook with detailed analysis here: [Salary Trend Analysis Notebook](Project/4_Salary_Analysis.ipynb)

---

## Salary Distribution Across Data Roles in India

This boxplot visualization compares yearly salary distributions for the top data-related job roles in India.

![Salary Distribution Chart](Project/Images/Top_Data_Jobs_Salary_Distribution_India.png)

---

### Insights

- Machine Learning Engineers and Data Engineers showed some of the highest salary ranges among data-related roles in India.

- Data Analyst positions generally displayed lower median salary ranges compared to engineering-focused and highly specialized technical roles.

- Several job categories contained salary outliers, indicating the existence of exceptionally high-paying opportunities within the Indian data job market.

- Data Scientist and Machine Learning Engineer roles demonstrated wider salary distributions, suggesting greater variation in experience levels, technical expertise, and specialization.

- Specialized technical roles generally showed stronger salary growth potential compared to more general analytical positions.

---

### Key Code Snippet

```python
job_order = df_India_top6.groupby(
    'job_title_short'
)['salary_year_avg'].median().sort_values(
    ascending=False
).index

sns.boxplot(
    data=df_India_top6,
    x='salary_year_avg',
    y='job_title_short',
    order=job_order
)

plt.title('Salary Distribution in India')
plt.xlabel('Yearly Salary')

plt.xlim(0, 350000)

ticks_x = plt.FuncFormatter(
    lambda y, pos: f'{int(y/1000)}K'
)

plt.gca().xaxis.set_major_formatter(ticks_x)
```

## 3.2 What are the highest-paying vs most in-demand skills for Data Analysts in India?

This analysis compares the highest-paying technical skills with the most frequently requested skills for Data Analyst roles in India.

The project focuses on understanding the relationship between salary value and market demand by analyzing skill-specific salary trends from job postings. The comparison helps identify whether the most demanded skills also correspond to the highest-paying opportunities in the Indian data job market.

The visualization highlights:
- Skills associated with higher median salaries
- The most frequently requested Data Analyst skills
- Differences between demand-based and salary-based skill value
- Technologies that provide strong earning potential

View the notebook with detailed analysis here: [Highest Paying vs In-Demand Skills Notebook](Project/4_Salary_Analysis.ipynb)

---

## Highest-Paying vs Most In-Demand Skills for Data Analysts

This visualization compares the top highest-paying technical skills with the most in-demand skills for Data Analyst roles in India.

![Skills Salary Comparison](Project/Images/Top_Highest_Paid_Skills_VS_Top_Indemand_Skills_Data_Analyst_India.png)

---

### Insights

- The highest-paying skills for Data Analysts in India were often highly specialized technologies such as PySpark, Databricks, Scala, Neo4j, PostgreSQL, and MongoDB.

- Many of the top-paying skills appeared in very few job postings, indicating that niche technical expertise can command significantly higher salaries despite lower market demand.

- Core technologies like SQL, Python, Excel, Tableau, and Power BI remained the most consistently requested skills across Data Analyst job postings in India.

- Frequently demanded skills generally provided stable salary opportunities, while advanced big-data and cloud-related technologies showed stronger earning potential.

- The analysis highlights a clear distinction between “high-demand” skills and “high-value” skills in the Indian data job market.

- Skills related to distributed computing, data engineering, and advanced data infrastructure appeared to offer premium compensation for candidates with specialized expertise.

---

### Key Code Snippet

```python
df_DA_top_pay = df_DA_India.groupby(
    'job_skills'
)['salary_year_avg'].agg(
    ['count', 'median']
).sort_values(
    by='median',
    ascending=False
)

df_DA_top_pay = df_DA_top_pay.head(10)

df_DA_skills = df_DA_India.groupby(
    'job_skills'
)['salary_year_avg'].agg(
    ['count', 'median']
).sort_values(
    by='count',
    ascending=False
)

df_DA_skills = df_DA_skills.head(10).sort_values(
    by='median',
    ascending=False
)

sns.barplot(
    data=df_DA_top_pay,
    x='median',
    y=df_DA_top_pay.index,
    palette='viridis'
)

sns.barplot(
    data=df_DA_skills,
    x='median',
    y=df_DA_skills.index,
    palette='viridis'
)
```

## 4. What are the most optimal skills to learn for Data Analysts in India?

This analysis identifies the most optimal technical skills for Data Analysts in India by combining both job demand and salary trends into a single visualization.

Instead of focusing only on the highest-paying skills or the most frequently requested technologies, this project analyzes which skills provide the best balance between:
- High market demand
- Strong salary potential
- Long-term career value

The analysis also categorizes skills into technology groups such as programming, databases, cloud, analyst tools, and libraries to better understand how different technology domains influence salary and demand.

View the notebook with detailed analysis here: [Optimal Skills Analysis Notebook](Project/5_Optimal_Skills.ipynb)

---

## Most Optimal Skills for Data Analysts in India

This scatterplot visualization compares skill demand percentages with median yearly salaries for Data Analyst roles in India.

Skills positioned toward the upper-right area of the chart generally represent stronger combinations of demand and salary potential.

![Optimal Skills Scatterplot](Project/Images/Most_Optimal_Skill_For_Data_Analyst_In_India.png)

---

### Insights

- SQL, Python, and Excel emerged as some of the most optimal skills due to their combination of strong market demand and competitive salary levels.

- SQL appeared in nearly half of the job postings, making it one of the most valuable foundational skills for aspiring Data Analysts in India.

- Python demonstrated both high demand and solid salary potential, reinforcing its importance for analytical and data-processing tasks.

- MongoDB showed the highest salary level among the displayed skills, but appeared in relatively few job postings, indicating strong niche value but lower overall demand.

- Visualization and reporting tools such as Power BI, Tableau, and Looker maintained balanced demand and salary potential, highlighting the importance of business intelligence and reporting capabilities.

- Cloud and database technologies such as Azure, Oracle, and SQL Server provided moderate demand with stable salary opportunities, suggesting additional specialization pathways for Data Analysts.

- The analysis highlights that the “best” skill is not necessarily the highest-paying one, but rather the skill that balances salary value, industry demand, and long-term applicability.

---

### Key Code Snippet

```python
df_DA_skills = df_DA_India_exploded.groupby(
    'job_skills'
)['salary_year_avg'].agg(
    ['count', 'median']
).sort_values(
    by='count',
    ascending=False
)

df_DA_skills = df_DA_skills.rename(
    columns={
        'count': 'skill_count',
        'median': 'median_salary'
    }
)

df_DA_skills['skill_percent'] = (
    df_DA_skills['skill_count']
    / DA_job_count * 100
)

df_DA_skills_high_demand = df_DA_skills[
    df_DA_skills['skill_percent'] > 5
]

sns.scatterplot(
    data=df_plot,
    x='skill_percent',
    y='median_salary',
    hue='technology'
)
```