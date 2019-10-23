# library
> import pyodbc     
> import pandas as pd   

# -----------------------------------------------
> conn = pyodbc.connect(dsn = "prod", autocommit=True)   
> tableResult = pd.read_sql("SELECT * FROM YOURTABLE", conn)   

# use a cursor   
> crsr = conn.cursor()   
> crsr.execute("select * from table")   
# save a sql in a file.    
> fd = open(path + '\\cohort.sql')    
> sqlFile = fd.read()   
> fd.close   
> crsr.execute(sqlFile)   

# convert to a dataframe   
> def as_pandas_DataFrame(cursor):   
>    names =[element.upper() for element in [metadata[0] for metadata in cursor.description]]  
>    return pd.DataFrame([dict(zip(names, row)) for row in cursor],   
>                         columns=names)    

> df = as_pandas_DataFrame(crsr)  

# close the connection  
> conn.close  