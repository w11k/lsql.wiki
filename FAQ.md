### Q: An exception is telling me I need a converter for a column (e.g. no registered converter for parameter) ###
A: Some database specific column types are not automatically recognised from lsql. In this case please specify the considered typ in the sql file like:

`/* anyDate: date = */ current_timestamp /**/`