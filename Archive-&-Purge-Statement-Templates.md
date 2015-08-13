For archive and purge data, the best practice is to implement archive and purge as a stored procedure in the underlying database.  This will provide many benefits of using stored procedure over an arbitrary database statement such as tighter security control and better performance.

Note:  Be sure to test out all statements thoroughly and perform routine backup of your database before deploying **ArPrData** as once the data is deleted, it will not be recoverable.

# WARNING

_**Once the data is deleted, it will not be recoverable!**_

# Archive

The archive destination table usually required to have the same schema as the source table.  This depends on what data you want to back up.  Below are some templates that expect both the source and destination to have the same schema.  Again, this is not a requirement as **ArPrData** pass on any arbitrary statement to the underlying database.

## MySQL
  
```
INSERT INTO _DestinationTable_ 
    SELECT * 
    FROM SourceTable
    WHERE SourceTable.datetime_column > DATE_SUB(NOW() , INTERVAL 10 MINUTE);
```

Please refer to MySQL documentation on MySQL `INSERT ... SELECT` syntax

## PostgreSQL
  
```
INSERT INTO _DestinationTable_ 
    SELECT * 
    FROM SourceTable 
    WHERE SourceTable.datetime_column > CURRENT_TIMESTAMP() - INTERVAL '10 MINUTE';
```

Please refer to PostgreSQL documentation on PostgreSQL `INSERT` syntax

## Microsoft SQL Server
  
```
INSERT INTO DestinationTable
    SELECT *
    FROM SourceTable
    WHERE SourceTable.datetime_column > DATEADD(MINUTE, -10, GETDATE());
```
Please refer to Microsoft SQL Server documentation on T-SQL `INSERT` syntax

# Purge
Purge data usually involve one table.  again this may not be the case depending on how your database schema and how it layout.  Tables with dependency may need to be purge in certain order.  Stored procedure is the best way to implement this and have **ArPrData** calls the stored procedure.  The templates below will show a simple purge from a single table.

## MySQL
  
```
DELETE FROM SourceTable
    WHERE SourceTable.datetime_column > DATE_SUB(NOW() , INTERVAL 10 MINUTE);
```

Please refer to MySQL documentation on MySQL `DELETE` syntax

## PostgreSQL
  
```
DELETE FROM SourceTable 
    WHERE SourceTable.datetime_column > CURRENT_TIMESTAMP() - INTERVAL '10 MINUTE';
```

Please refer to PostgreSQL documentation on PostgreSQL `DELETE` syntax

## Microsoft SQL Server
  
```
DELETE FROM SourceTable
    WHERE SourceTable.datetime_column > DATEADD(MINUTE, -10, GETDATE());
```
Please refer to Microsoft SQL Server documentation on T-SQL `DELETE` syntax
