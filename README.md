# 📊 SQL Practice Repository

This repository contains my SQL practice solutions written in a **Question → SQL Answer** format.

The goal is to clearly show:

* The **problem statement**
* The **exact SQL query** I wrote to solve it

Topics covered include **GROUP BY, HAVING, Subqueries, EXISTS, UNION / UNION ALL**, and **interview-style questions**.

---

## 🟡 GROUP BY & HAVING

### Q1. Show average marks per city.

```sql
select avg(marks) as [Avg Marks], city
from students
group by city;
```

### Q2. Show cities where average marks > 70.

```sql
select avg(marks) as [Avg Marks], city
from students
group by city
having avg(marks) > 70;
```

### Q3. Show total salary per department.

```sql
select sum(salary) as [Total Salary], department
from employees
group by department;
```

### Q4. Show departments where total salary > 100000.

```sql
select sum(salary) as [Total Salary], department
from employees
group by department
having sum(salary) > 100000;
```

### Q5. Show departments having more than 1 employee.

```sql
select count(emp_id) as [Total Employees], department
from employees
group by department
having count(emp_id) > 1;
```

### Q6. Show total amount grouped by order status.

```sql
select sum(amount) as [Total Amount], status
from orders
group by status;
```

### Q7. Show only statuses where total amount > 1000.

```sql
select sum(amount) as [Total Amount], status
from orders
group by status
having sum(amount) > 1000;
```

---

## 🟠 SUBQUERIES

### Q8. Find students who scored above the average marks.

```sql
select name, marks
from students
where marks > (select avg(marks) from students);
```

### Q9. Find students whose marks equal the highest marks.

```sql
select name, marks
from students
where marks = (select max(marks) from students);
```

### Q10. Find employees whose salary is higher than the average salary.

```sql
select name, salary
from employees
where salary > (select avg(salary) from employees);
```

### Q11. Find employees working in the same department as Amit.

```sql
select name, department
from employees
where department = (
  select department
  from employees
  where name = 'Amit'
);
```

### Q12. Find employees with the maximum salary.

```sql
select name
from employees
where salary = (select max(salary) from employees);
```

### Q13. Find orders with amount greater than the average order amount.

```sql
select order_id, amount
from orders
where amount > (select avg(amount) from orders);
```

---

## 🔵 EXISTS

### Q14. Find employees only if there exists at least one employee in IT department.

```sql
select name
from employees
where exists (
  select department
  from employees
  where department = 'IT'
);
```

### Q15. Find students only if there exists a student from Mumbai.

```sql
select name
from students
where exists (
  select city
  from students
  where city = 'Mumbai'
);
```

### Q16. Find products only if there exists a product cheaper than 5000.

```sql
select product_name
from products
where exists (
  select price
  from products
  where price < 5000
);
```

---

## 🔴 UNION & UNION ALL

### Q17. List all names from students and employees (no duplicates).

```sql
select name from employees
union
select name from students;
```

### Q18. List all names from students and employees (keep duplicates).

```sql
select name from employees
union all
select name from students;
```

### Q19. List all cities from students and departments from employees as one column.

```sql
select city as [One column]
from students
union
select department
from employees;
```

---

## 🧠 INTERVIEW-STYLE QUESTIONS

### Q20. Find top 2 highest-paid employees.

```sql
select salary, name
from employees
order by salary desc
limit 2;
```

### Q21. Find the second highest marks from students.

```sql
select marks
from students
order by marks desc
limit 1 offset 1;
```

### Q22. Find department with highest average salary.

```sql
select avg(salary) as avg_salary
from employees
group by department
order by avg_salary desc
limit 1;
```

### Q23. Find product categories having more than 1 product.

```sql
select count(*), category
from products
group by category
having count(*) > 1;
```

### Q24. Find students who scored more than any student from Mumbai.

```sql
select name, marks
from students
where marks > (
  select max(marks)
  from students
  where city = 'Mumbai'
);
```

### Q25. Find employees whose salary is greater than all HR employees.

```sql
select name, salary
from employees
where salary > (
  select max(salary)
  from employees
  where department = 'HR'
);
```

---

## ✅ Notes

* Queries are written using standard SQL syntax
* Focus is on **logic clarity and interview relevance**
* This repository will be updated as I continue practicing more advanced problems

