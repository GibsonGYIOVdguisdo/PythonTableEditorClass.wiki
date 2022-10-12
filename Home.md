# Record selection explanation.

Record selection syntax.
fieldname:value,fieldname:value


If you have a table that looks like this


`UID, name, age, class`



`Jake  14   CS`

`1    James 14   E`

`2    Jack  15   CS`

`3    Dylan 14   M`

Running the search command with "age:14,class:CS,M" will return the following results

`UID, name, age, class`

`0    Jake  14   CS`

`3    Dylan 14   M`

If you add a second value after the fieldname (like "class:CS,M") the command will affect anything that has either of the values.