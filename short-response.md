# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

A data type determines _what kind of data will be in the column_ for Postgres to read. For example, if you give a price column the `NUMERIC` type, Postgres **will not accept** any inputs other than a number, and will fail to execute the command. If, you used a `TEXT` data type for price instead of `INTEGER` or `NUMERIC`, then when you tried to do `SUM(price)`, you would encounter an error, because your _price values would be strings_ and not numbers.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

Constraints are the **rules** that _determine the properties_ of the values being input into a column. They make sure that the data that we put in our tables **follow strict guidelines**, and are important to plan out before you start a project. For example, if one of our columns needs to _only accept strings_, we can use the `TEXT` constraint, and if we need to make sure all rows in the table under a specific column _has unique values_, we use `UNIQUE`.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

`WHERE` is a filter that executes **before data is grouped** in a query, whereas `HAVING` is a filter that runs **after data has been grouped**. Though you can use both clauses in the same query, you need to make sure that the `WHERE` clause is _before_ the `HAVING` clause and that it's _filtering data before the data is being grouped_, and then you can use the `HAVING` clause.

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

A seed file is a file that _runs commands to build a database and create and populate tables_ for that database. Seeding is important because it **creates the data** that developers will use throughout the application. The schema of our data is _like a contract_ of what format our data will be retrieved in, so it's important to have a seed file to inform your team of the schema.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT customer_name, SUM(total)
FROM orders AS total
GROUP BY customer_name
HAVING SUM(total) > 100;
```
