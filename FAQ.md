### Q: I'm getting an exception _no registered converter for parameter_ ###
A: Some database specific column types are not automatically recognised from lsql. In this case please specify the considered typ in the sql file like:

`/* anyDate: date = */ current_timestamp /**/`