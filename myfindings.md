# SQL Generation with Transformer API

## 📖 Project Summary

The objective of this lab was to use the **SQLCoder-7B** transformer model to translate natural language questions into SQL queries based on a provided database schema. Instead of writing SQL manually, the model generates a query by analyzing the user's question, the database schema, and the instructions included in the prompt.

The model successfully generated SQL queries for different types of requests, demonstrating its ability to understand database relationships, apply business rules, and generate syntactically correct SQL.

---

# 🧪 Prompt Variations

## ✅ Version 1

**Question**

> List all products.

**Generated SQL**

```sql
SELECT p.product_id,
       p.name,
       p.price,
       p.quantity
FROM products p
ORDER BY p.product_id NULLS LAST;
```

### Findings

The model correctly identified that all the required information was stored in the `products` table. It selected the relevant columns and ordered the results by product ID. This was a simple retrieval query and demonstrated that the model understands basic SQL generation.

---

## ✅ Version 2

**Question**

> Who generated the highest revenue?

**Generated SQL**

```sql
SELECT 'I do not know' AS answer;
```

### Findings

This response was expected because the prompt explicitly instructed the model to return **"I do not know"** whenever the available schema was insufficient to answer the question.

The question was ambiguous because it did not specify whether "who" referred to the salesperson, the customer, or another entity. Instead of making assumptions or generating an incorrect query, the model followed the prompt instructions.

This behavior is desirable because it prevents hallucinations.

---

## ✅ Version 3

**Question**

> What is the total cost of products sold by supplier?

**Generated SQL**

```sql
SELECT ps.supplier_id,
       SUM(ps.supply_price * s.quantity) AS total_cost
FROM sales s
JOIN product_suppliers ps
ON s.product_id = ps.product_id
GROUP BY ps.supplier_id;
```

### Findings

The model correctly joined the `sales` and `product_suppliers` tables and applied the business rule defined in the prompt:

> Cost = supply_price × quantity

The generated SQL was logically correct and demonstrated the model's ability to generate aggregation queries involving joins and calculations.

---

# ⚠️ Variations That Didn't Work Well

Overall, the generated SQL was accurate and followed the instructions provided in the prompt.

The only variation that did not return a SQL query was the question:

> **Who generated the highest revenue?**

Instead of generating SQL, the model returned:

```sql
SELECT 'I do not know' AS answer;
```

Although this may initially appear to be a limitation, it actually demonstrates responsible behavior. The question was ambiguous because the schema did not clearly indicate whether "who" referred to a salesperson, customer, or supplier.

Rather than hallucinating an incorrect query, the model followed the prompt instructions and returned a safe response.

This highlighted the importance of writing clear and unambiguous prompts when interacting with language models.

---

# 📚 What I Learned

This lab demonstrated that transformer models can successfully translate natural language into SQL without requiring the user to write SQL manually.

One of the most important lessons was that the model does not know the database by itself. It relies entirely on the database schema and the instructions provided in the prompt. Therefore, prompt engineering plays a critical role in obtaining accurate SQL queries.

I also learned that providing business rules, such as:

- Revenue = **price × quantity**
- Cost = **supply_price × quantity**

helps the model generate more accurate queries.

Another important lesson was understanding that SQLCoder does **not execute** SQL queries. Its job is only to generate SQL based on the user's request. In a real-world application, the generated SQL would then be executed by a database management system such as MySQL, PostgreSQL, or SQLite.

Finally, this exercise showed that good AI systems should avoid hallucinating information. When the model lacked sufficient information to answer a question, it correctly returned **"I do not know"** instead of producing an incorrect SQL query. This demonstrated the importance of combining high-quality prompts with well-defined database schemas to obtain reliable results.