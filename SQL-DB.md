
# Tuning


# SQL Queries

1. Left Join

**select emp.first_name,emp.id from certificate  ct  left join employee emp on ct.employee_id=emp.id;**

2. Right Join 
**select emp.first_name,emp.id from  employee emp right join certificate  ct  on emp.id=ct.employee_id;**

The regular join will get all the records that match the condition in both tables. The left join will match records that match the condition as above, but it will also get all the unmatched records from the left table. On the other hand, the right join will get all the unmatched records from the right table.

