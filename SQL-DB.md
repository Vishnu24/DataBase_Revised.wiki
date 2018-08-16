
# Tuning


# SQL Queries

1. Left Join

**select emp.first_name,emp.id from certificate  ct  left join employee emp on ct.employee_id=emp.id;**

2. Right Join 
**select emp.first_name,emp.id from  employee emp right join certificate  ct  on emp.id=ct.employee_id;**

The regular join will get all the records that match the condition in both tables. The left join will match records that match the condition as above, but it will also get all the unmatched records from the left table. On the other hand, the right join will get all the unmatched records from the right table.

3. Index Creation

**CREATE UNIQUE INDEX index_name**
**ON table_name ( column1, column2,...);**

### ALTER command to add and drop INDEX
* ALTER TABLE tbl_name ADD PRIMARY KEY (column_list) : statement adds a PRIMARY KEY, which means that the indexed values must be unique and cannot be NULL.
* ALTER TABLE tbl_name ADD UNIQUE index_name (column_list) : statement adds a PRIMARY KEY, which means that the indexed values must be unique and cannot be NULL. 
* ALTER TABLE tbl_name ADD INDEX index_name (column_list :This adds an ordinary index in which any value may appear more than once.
* ALTER TABLE tbl_name ADD FULLTEXT index_name (column_list) − This creates a special FULLTEXT index that is used for text-searching purposes.

DROP Index
**ALTER TABLE testalter_tbl DROP INDEX (c)**
Drop Primary Key
****ALTER TABLE testalter_tbl DROP PRIMARY KEY;****

Show Indexes
**SHOW INDEX FROM table_name\G**
 The vertical-format output (specified by \G) often is useful with this statement, to avoid a long line wraparound −

Duplicate Handling
https://www.tutorialspoint.com/mysql/mysql-handling-duplicates.htm
