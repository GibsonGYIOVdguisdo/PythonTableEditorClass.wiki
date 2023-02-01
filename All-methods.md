**# from_csv(filename)**
> A constructor to build a table from a CSV file.  
  
> Example 1:
> > Table1 = table.from_csv("Table.csv")

***
**# from_json(filename)**
> A constructor to build a table from a JSON file.  
  
> Example 1:
> > Table1 = table.from_csv("Table.json")


***
**# save_to_csv(filename)**
> A method that creates a CSV file from the contents of the table.  
  
> Example 1:
> > Table1.save_to_csv("Table.csv")  
> Example 2:
> > Table1.save_to_csv("Table")

***
**# save_to_json(filename)**
> A method that creates a JSON file from the contents of the table  
  
> Example 1:
> > Table1.save_to_json("Table.csv")

> Example 2:
> > Table1.save_to_json("Table")


***
**# add_record([recordValues])**
> A method that adds a record to the table.  
  
> Example 1:
> > Table1.add_record(["James","2"])

***
**# add_field(fieldName, placeholder)**
> A method that adds a field to the table. The default for {placeholder} is an empty string.  
  
> Example 1:
> > Table1.add_field("Second Name")

> Example 2:
> > Table1.add_field("Score", 0)

***
**# add_record([recordValues])**
> A method that adds a record to the table.  
  
> Example 1:
> > Table1.add_record(["James","2"])

***
**# edit_field_name(oldFieldName, newFieldName)**
> A method that changes the field name.  
  
> Example 1:
> > Table1.edit_field_name("Name","Second name")


***
**# edit_record(recordIndex, FieldName, newValue)**
> A method that edits a value in a record.  
  
> Example 1:
> > Table1.edit_record(2,"Name","Second name")



***
**# del_field(fieldNames)**
> A method to remove fields from a table.  
  
> Example 1:
> > Table1.del_field("Second name")

> Example 2:
> > Table1.del_field("Second name","Name")

***
**# del_record(recordIndex)**
> A method to remove records from a table using the index.  
  
> Example 1:
> > Table1.del_record(2)

> Example 2:
> > Table1.del_record(2,3)

***
**# set_field_type(fieldName, valueType)**
> A method to set the value type for a field.  
  
> Example 1:
> > Table1.set_field_type("score","int")

***
**# get_field_type(fieldName)**
> A method that returns the value type of a field.  
  
> Example 1:
> > print(Table1.get_field_type("score"))

***
**# get_ordered_index(fieldName, count, order):**
> A method that returns a list of indexes of length {count} and order {order}. {count} and {order} are optional and if not defined it will default {count} to the length of the list and {order} to "descending".  
  
> Example 1:
> > TopScores = Table1.get_ordered_index("Score")

> Example 2:
> > Top10Scores = Table1.get_ordered_index("Score",10)

> Example 3:
> > Worst10Scores = Table1.get_ordered_index("Score",10,"asc")


***
**# get_records(recordIndexes):**
> A method that returns records using indexes.  
  
> Example 1:
> > print(Table1.get_records(1))

> Example 2:
> > print(Table1.get_records(1,2,3))






