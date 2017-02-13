**EQUALS**: = or ==

The "EQUALS" operator is used to search records where the value of the specified selector exactly matches the specified value.

Example:
```
age = 18
```
```
age == 18
```

**NOT EQUALS**: != or <>

The "NOT EQUALS" operator is used to search records where the value of the specified selector is different of the specified value.

Example:
```
age != 18
```
```
age <> 18
```

**GREATER**: >

The GREATER operator is used to search records where the value of the specified selector is greater than the specified value.

Example:
```
age > 18
```

**GREATER EQUALS**: >=

The "GREATER EQUALS" operator is used to search records where the value of the specified selector is greater or equals than the specified value.

Example:
```
age >= 18
```

**LESS**: <

The "LESS" operator is used to search records where the value of the specified selector is less than the specified value.

Example:
```
age < 18
```

**LESS EQUALS**: <=

The "LESS EQUALS" operator is used to search records where the value of the specified selector is less or equals than the specified value.

Example:
```
age <= 18
```

**IN**:

The "IN" operator is used to search for records where the value of the specified selector is one of multiple specified values. The values are specified as a comma-delimited list, surrounded by parentheses.

Example:
```
age in (15, 21, 40) 
```

**NOT IN**: not in or !in

The "NOT IN" operator is used to search for records where the value of the specified selector is not one of multiple specified values. The values are specified as a comma-delimited list, surrounded by parentheses.

Example:
```
age not in (15, 21, 40) 
```
```
age !in (15, 21, 40) 
```

**LIKE**:

The "LIKE" operator is used to search for records where the value of the specified selector matches the specified value. 

Example:
```
name like "John Doe"
```
You can use the wildcard "%" to create a "starts with" confition
```
name like "John%"
```

**NOT LIKE**: not like or !like

The "NOT LIKE" operator is used to search for records where the value of the specified selector not matches the specified value. 

Example:
```
name not like "John Doe"
```
```
name !like "John Doe"
```

**IS EMPTY**:

The "IS EMPTY" operator is used to search for records where the value of the specified selector is an empty string. 

Example:
```
name is empty
```

**IS NOT EMPTY**: is empty or !empty

The "IS EMPTY" operator is used to search for records where the value of the specified selector is an empty string.

Example:
```
name is not empty
```
```
name !empty
```

**IS TRUE**:

The "IS TRUE" operator is used to search for records where the value of the specified selector is a boolean true value.

Example:
```
validated is true
```

**IS FALSE**:

The "IS FALSE" operator is used to search for records where the value of the specified selector is a boolean false value.

Example:
```
validated is false
```

**IS NULL**:

The "IS NULL" operator is used to search for records where the value of the specified selector is null.

Example:
```
name is null
```

**IS NOT NULL**: is not null or !null

The "IS NOT NULL" operator is used to search for records where the value of the specified selector is not null.

Example:
```
name is not null
```

```
name !null
```