# Task 22 - SQL Filtering Practice

## Objective
Practice filtering records in SQL using WHERE, IN, BETWEEN, LIKE, AND, OR, NOT IN.

## Tools Used
- Google Colab
- SQLite (Python)
- GitHub

## Dataset - Orders Table
Columns: OrderID, Customer, City, Category, Sales, Quantity, OrderDate
Total Rows: 8

## Queries Practiced (12)

1. WHERE - City = 'Vizag'
2. WHERE - Sales > 10000
3. IN - Category IN ('Furniture','Technology')
4. IN - City IN ('Vizag','Hyderabad')
5. BETWEEN - Sales BETWEEN 5000 AND 20000
6. BETWEEN - OrderDate BETWEEN '2024-02-01' AND '2024-03-31'
7. LIKE - Customer LIKE 'R%'
8. LIKE - City LIKE '%a%'
9. LIKE - Customer LIKE '%i'
10. AND - City='Vizag' AND Sales > 1000
11. OR - Category='Furniture' OR Sales > 20000
12. NOT IN + BETWEEN - Category NOT IN ('Office Supplies') AND Sales BETWEEN 2000 AND 20000

## Key Learnings
- WHERE filters rows based on condition
- IN is shortcut for multiple OR conditions
- BETWEEN is inclusive range
- LIKE uses % for any characters and _ for single character

## Files
- Task-22-SQL-Filtering.pdf - Colab output with all queries
- Task-22-SQL-Filtering.ipynb - Colab notebook code

## Outcome
Successfully filtered Orders data using all SQL filtering operators.
