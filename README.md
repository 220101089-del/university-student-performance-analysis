# university-student-performance-analysis
PostgreSQL project for university student performance analysis

# University Student Performance Analysis

## 1. About the Project

This project focuses on analyzing university students' academic performance using PostgreSQL.

The main objective is to design a relational database, practice SQL queries, and analyze factors related to students' academic results.

The project demonstrates practical PostgreSQL skills, including database design, data manipulation, joins, aggregate functions, subqueries, set operations, and window functions.

## 2. Project Objectives

- Design a relational database using PostgreSQL.
- Import and organize a real-world student performance dataset.
- Create multiple related tables.
- Analyze students' academic performance and study habits.
- Identify patterns in students' academic results.
- Practice SQL queries from the university course.

## 3. Dataset Description

The project uses a publicly available dataset from Mendeley Data.

- **Dataset Name:** Students Academic Performance Evaluation Dataset
- **Original Dataset Size:** 1,195 records
- **Number of Features:** 31
- **Records Imported into PostgreSQL:** 1,194
- **Format:** CSV

The original dataset contains information about students' academic performance, study habits, learning methods, and educational resources.

## 4. Dataset Source and Credits

**Original Source:** [Mendeley Data – Students Academic Performance Evaluation Dataset](https://data.mendeley.com/datasets/dc3797vf3t/1)

**Authors:**
- Arifa Tur Rahman
- Suhala Lamia
- Arafat Hossain Shishir
- Maria Misty Barsa

**DOI:** 10.17632/dc3797vf3t.1

**Publication Date:** September 16, 2024

**License:** CC BY 4.0

The dataset is used for educational and academic analysis. The original authors and source are credited.

## 5. Database Structure

The database contains four main tables:

| Table Name | Description |
|---|---|
| students | Basic student information |
| academic_performance | Academic results, CGPA, SGPA, and completed credits |
| study_habits | Students' study habits and learning methods |
| student_resources | Educational resources available to students |

The tables are connected using student identifiers.

## 6. SQL Concepts and Techniques

The project demonstrates the following PostgreSQL concepts:

### Data Definition and Manipulation
- CREATE TABLE
- INSERT
- UPDATE
- DELETE

### Basic Queries
- SELECT
- WHERE
- ORDER BY
- DISTINCT
- Aggregate functions (COUNT, SUM, AVG, MIN, MAX)

### Data Analysis
- GROUP BY
- HAVING
- CASE
- Subqueries

### Table Relationships
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN
- CROSS JOIN
- SELF JOIN

### Set Operations
- UNION
- UNION ALL
- INTERSECT
- EXCEPT

### Window Functions
- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- PARTITION BY
- Aggregate window functions

## 7. Key Analysis Areas

The project explores several questions:

- How many students are included in the database?
- What is the average, minimum, and maximum CGPA?
- How do students' academic results differ?
- How many students have a CGPA above a selected threshold?
- How are students distributed across different learning methods?
- What patterns can be identified in students' study habits?
- How can students be ranked according to academic performance?

## 8. Tools Used

- PostgreSQL
- DBeaver
- GitHub
- SQL
- CSV dataset

## 9. How to Run the Project

1. Install PostgreSQL.
2. Open DBeaver and connect to PostgreSQL.
3. Create a database named `university_performance_db`.
4. Import the original CSV dataset.
5. Open the SQL project script.
6. Execute the SQL statements in the specified order.
7. Review the query results.

## 10. Conclusion

This project demonstrates how PostgreSQL can be used to organize, manage, and analyze university student performance data.

By creating multiple related tables and applying different SQL techniques, the project provides practical experience in relational database management and data analysis.

The project also demonstrates the importance of using real-world datasets to answer meaningful analytical questions.
