### Q: An exception is telling me I need a converter for a column ###
A: The column type is not automatically recognized from lsql. Please specify the considered typ in the sql file like:

`/* anyDate: date = */ current_timestamp /**/`