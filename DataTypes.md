
###String

Strings must be delimited by double or single quote. 

```sql
"value"
'value'
'John\'s' #escaped quote
```

###Numbers

```sql
id = 999999999 #results in a Long object
id = 99999999999999999999999999999999 #results in a Double object
```
Decimal values are parsed to BigDecimal objects
```sql
price < 18968.36 #results in a BigDecimal object
```
You can use number qualifiers to define the type of the object
```sql
price < 10I #for (I)nteger 
price < 10L #for (L)ong
price < 10F #for (F)loat
price < 10D #for (D)ouble
```

###Temporal

LocalDate:

```sql
date = 2017-01-01
```
LocalDateTime:

```sql
date = 2017-01-01T12:10:10
```
ZonedDateTime:

```sql
date = 2017-01-01T12:10:10+03:00[America/Sao_Paulo]
date = 2017-01-01T12:10:10+03:00
```
LocalTime:

```sql
time = 18:10:10.056+01:00
```



