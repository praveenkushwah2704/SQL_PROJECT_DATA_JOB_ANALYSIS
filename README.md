# SQL Project: Data Job Analysis

An end-to-end SQL analysis of Data Analyst job postings focused on salary, demand, and the skills that provide the strongest career advantage.

## Project Overview

This project answers five practical career questions using a relational job-posting dataset:

1. Which Data Analyst roles currently offer the highest salaries?
2. Which skills are required by the highest-paying roles?
3. Which skills are most in demand?
4. Which skills are associated with the highest average salaries?
5. Which skills combine strong demand with strong pay for remote Data Analyst roles?

The project is designed to move from broad market understanding to targeted career decisions. It starts by finding the highest-paying jobs, then explains the skills behind those roles, compares market demand and salary, and finishes by identifying the most optimal skills to learn.

## Background

The Data Analyst job market is competitive and skills-oriented. A job seeker may see many openings but still need to know:

- Which roles offer the highest compensation?
- Which skills appear repeatedly in premium roles?
- Whether a skill is merely common or also financially valuable?
- Which skills balance high demand with high salary?

This project uses SQL to answer those questions from structured job-posting records rather than relying on anecdotal observations. The analysis is especially useful for students, career-switchers, and analysts deciding which skills to prioritize.

## Dataset and Data Model

The analysis expects the following tables in a PostgreSQL database:

| Table | Purpose |
|---|---|
| `job_postings_fact` | Main job-posting facts, including title, location, work-from-home status, posting date, salary, and company ID |
| `company_dim` | Company details, including company name |
| `skills_dim` | Skill identifiers and skill names |
| `skills_job_dim` | Many-to-many bridge table linking jobs to skills |

The core relationship is:

```text
job_postings_fact
        |
        | company_id
        v
company_dim

job_postings_fact
        |
        | job_id
        v
skills_job_dim
        |
        | skill_id
        v
skills_dim
```

The SQL scripts use `INNER JOIN` for relationships that require a matching record and `LEFT JOIN` when company details are supplementary.

## Tools Used

- **PostgreSQL** - relational database and SQL execution engine
- **SQL** - filtering, joins, CTEs, aggregation, grouping, sorting, and limiting
- **VS Code** - project editing and SQL file management
- **Git and GitHub** - version control and project publication
- **PostgreSQL-compatible dataset** - structured job, company, and skill records
- **PNG visual assets** - summarized salary and skill findings for reporting

## Repository Structure

```text
Project01-SQL/
├── Assets/
│   ├── 1_top_paying_roles.png
│   └── 2_top_paying_roles_skills.png
├── Project/
│   ├── 1_Top_paying_job.sql
│   ├── 2_top_paying_job_skills.sql
│   ├── 3_top_demanded_skill.sql
│   ├── 4_top_paying_skills.sql
│   └── 5_optimal_skills.sql
└── README.md
```

## How the Analysis Works

### 1. Identify the highest-paying roles

[`1_Top_paying_job.sql`](Project01-SQL/Project/1_Top_paying_job.sql) filters for:

- `job_title_short = 'Data Analyst'`
- `job_location = 'Anywhere'`
- A non-null annual salary

It joins `job_postings_fact` to `company_dim`, sorts salaries from highest to lowest, and limits the result to ten roles.

**Purpose:** establish the highest-paying remote opportunities and their employers.

### 2. Find skills required by top-paying roles

[`2_top_paying_job_skills.sql`](Project01-SQL/Project/2_top_paying_job_skills.sql) creates a CTE named `top_paying_jobs` containing the ten highest-paying remote Data Analyst postings. It then joins the bridge table and skill dimension to return the skills attached to those jobs.

**Purpose:** determine whether premium roles consistently require a particular set of skills.

### 3. Measure overall skill demand

[`3_top_demanded_skill.sql`](Project01-SQL/Project/3_top_demanded_skill.sql) joins postings to skills and counts the number of Data Analyst job postings that mention each skill. It orders the result by count and returns the five most demanded skills.

**Purpose:** identify the most common skills employers seek across the Data Analyst market.

### 4. Measure average salary by skill

[`4_top_paying_skills.sql`](Project01-SQL/Project/4_top_paying_skills.sql) calculates the average annual salary for Data Analyst postings that mention each skill. It excludes null salaries, rounds the averages, and returns the twenty highest-paying skills.

**Purpose:** reveal which skills are associated with stronger compensation.

### 5. Find optimal skills

[`5_optimal_skills.sql`](Project01-SQL/Project/5_optimal_skills.sql) combines demand and salary for remote Data Analyst roles with known salaries. It:

- Counts postings for each skill
- Calculates average salary for each skill
- Keeps skills with more than ten postings
- Orders the result by demand and salary
- Returns the top twenty-five skills

The file also includes a concise rewrite of the same logic using one grouped query.

**Purpose:** prioritize skills that are both marketable and financially rewarding.

## Key Findings

### Highest-paying role patterns

The top-ten salary visualization shows a wide salary range among premium Data Analyst roles. The highest bars include a general Data Analyst role, Director of Analytics, Associate Director - Data Insights, and several principal or director-level analyst positions.

The key insight is that compensation is not limited to entry-level or standard analyst titles. Leadership, director, principal, and specialized analytics roles can produce substantially higher average salaries. Location flexibility also appears in several top roles, including remote and hybrid roles.

![Average salary distribution for the top ten paying roles](Project01-SQL/Assets/1_top_paying_roles.png)

### Skills most common in top-paying roles

The visualization of top-paying role skills shows that SQL is the most frequent skill, followed by Python and Tableau:

| Skill | Frequency in the top ten roles |
|---|---:|
| SQL | 8 |
| Python | 7 |
| Tableau | 6 |
| R | 5 |
| Snowflake | 4 |
| Pandas | 4 |
| Excel | 4 |
| Azure | 3 |
| Bitbucket | 2 |
| Go | 2 |

![Skill frequency for top-paying roles](Project01-SQL/Assets/2_top_paying_roles_skills.png)

**Interpretation:** SQL is the clearest foundational skill among the highest-paying roles. Python and Tableau provide strong additional value, while R, Snowflake, Pandas, and Excel also appear repeatedly. The mix indicates that premium roles expect both analytical reasoning and practical tooling.

### Most demanded skills across the market

The demand query produces the following top five skill counts from the source dataset:

| Rank | Skill | Job postings |
|---:|---|---:|
| 1 | SQL | 92,628 |
| 2 | Excel | 67,031 |
| 3 | Python | 57,326 |
| 4 | Tableau | 46,554 |
| 5 | Power BI | 39,468 |

SQL dominates demand, while Excel remains a major baseline requirement. Python and Tableau provide a strong analytical and visualization combination, and Power BI demonstrates the continued importance of business intelligence platforms.

### Highest-paying skills

The salary query reveals that the highest average salaries are associated with specialist and infrastructure-oriented tools. In the source dataset, the top results include:

| Skill | Average annual salary |
|---|---:|
| SVN | $400,000 |
| Solidity | $179,000 |
| Couchbase | $160,515 |
| DataRobot | $155,486 |
| Golang | $155,000 |

These figures should be interpreted carefully. A skill can have a very high average because it appears in a small number of unusually well-paid postings. Consequently, salary alone is not enough to decide which skill to learn.

### Optimal skills for remote Data Analyst roles

The optimal-skills query uses both demand and salary, with a minimum demand threshold of more than ten postings. Its highest-demand results include:

| Skill | Demand count | Average salary |
|---|---:|---:|
| SQL | 398 | $97,237 |
| Excel | 256 | $87,288 |
| Python | 236 | $101,397 |
| Tableau | 230 | $99,288 |
| R | 148 | $100,499 |
| SAS | 126 | $98,902 |
| Power BI | 110 | $97,431 |
| Snowflake | 37 | $112,948 |
| Azure | 34 | $111,225 |
| Go | 27 | $115,320 |

The strongest overall portfolio is built around SQL, Python, Tableau, and a BI tool such as Power BI. Snowflake and Azure add cloud and data-platform value, while Go and other specialist skills can provide higher salary upside but lower market breadth.

## Analysis and Interpretation

### Demand is not the same as salary

SQL, Excel, Python, Tableau, and Power BI are highly demanded because they support routine analytical work. Specialist skills may have higher average salaries because they appear in rare, specialized, or senior roles. The project therefore treats demand and salary as separate dimensions.

### A balanced portfolio is more reliable

The most defensible career strategy is to build:

- A strong foundational skill: SQL
- A programming skill: Python or R
- A visualization or BI skill: Tableau or Power BI
- A spreadsheet skill: Excel
- A cloud or data-platform skill: Snowflake, Azure, or AWS

This combination improves both job eligibility and career flexibility.

### High salary can be influenced by role level

Some high-paying skills may be associated with leadership, engineering, or highly specialized positions rather than ordinary Data Analyst roles. The project does not assume that learning one skill automatically produces a particular salary. It shows an association between skill and salary within the available postings.

### Remote filtering changes the result

The optimal-skills query filters for `job_work_from_home = TRUE`. This makes the result more relevant to remote job seekers but excludes office-based roles. The demand and salary queries intentionally use broader filters, allowing the project to compare the general market with remote opportunities.

## Key Learnings

- SQL is the central skill in this analysis: it is highly demanded, appears frequently in top-paying roles, and remains a strong part of the optimal-skill set.
- Python offers a useful balance of demand and salary and is especially valuable for automation, data manipulation, and analysis.
- Tableau and Power BI are important for communicating findings to business stakeholders.
- Excel continues to be a practical baseline requirement despite the growth of programming and BI tools.
- Cloud and data-platform skills such as Snowflake and Azure can increase salary potential.
- High average salary alone is not a safe career decision metric because rare skills can be influenced by small samples.
- CTEs make complex SQL easier to understand and maintain.
- Joining normalized tables is essential for converting a job-posting fact table into skill-level insights.
- Filtering before aggregation prevents null salaries and irrelevant roles from distorting results.
- A career strategy should prioritize a balanced skill portfolio rather than one isolated tool.

## How to Run the Project

1. Create a PostgreSQL database.
2. Load the job postings, company, skill, and bridge tables into the expected schema.
3. Confirm that the table names and columns match the SQL scripts.
4. Open each file in `Project/` in numerical order.
5. Run the scripts in a PostgreSQL-compatible SQL editor.
6. Review the result sets and compare them with the visual assets in `Assets/`.

Example execution order:

```text
1_Top_paying_job.sql
2_top_paying_job_skills.sql
3_top_demanded_skill.sql
4_top_paying_skills.sql
5_optimal_skills.sql
```

## Limitations

- The dataset represents the available postings and does not guarantee future salaries or demand.
- Average salary values can be affected by a small number of postings.
- Some job titles are highly specialized and may not represent the typical Data Analyst role.
- The project measures skill associations, not causation.
- A skill appearing in a posting does not prove that it is the only reason for a higher salary.
- Results depend on the quality and completeness of the source data.

## Conclusion

This SQL project transforms raw job-posting records into actionable career insights. It demonstrates that SQL is the most consistently important skill, Python and Tableau provide strong analytical value, and BI tools such as Power BI remain highly marketable. Cloud and specialist tools can increase salary potential, but demand and role-level context should also be considered.

The project recommends a practical, balanced learning path: begin with SQL and Excel, add Python or R, develop Tableau or Power BI reporting skills, and then add cloud or platform knowledge such as Snowflake or Azure. This approach creates a strong foundation for Data Analyst roles while leaving room for specialization.

The SQL scripts also demonstrate a complete analytical workflow: filter relevant records, join normalized tables, aggregate meaningful metrics, rank results, and use CTEs to make the logic clear.
