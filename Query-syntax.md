## Query structure

```sql
select <projection selectors> 
where <conditions> 
order by <order selectors asc|desc> 
limit <offset>,<limit>
```

**Example:**

```sql
select name, age where age > 18 order by name asc, age desc limit 0, 10
```
```sql
select name, age where age > 18 and age < 25 order by name asc, age desc limit 0, 10
```
Only selectors:
```sql
select name, age
```
Only conditions:
```sql
age > 18
```
Only order:
```sql
order by name, age
```
Only limit:
```sql
limit 0,100
```

**Logic Operator Precedence: AND and OR:**
```sql
select name, age where name like 'John%' and (age = 18 or age = 25) limit 0, 10
```
```sql
select name, age where name like 'John%' or (age > 18 and age <25) limit 0, 10
```