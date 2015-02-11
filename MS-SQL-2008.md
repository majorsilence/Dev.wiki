SqlCommand, SqlConnection, SqlDataAdapter, SqlTransaction, Parametrized Queries, DataTable, DataSet, Stored Procedure Calls

# Backup Database
```powershell
BACKUP DATABASE DatabaseName TO DISK = 'D:\DatabaseNameBackupName.bak';
```

# Restore Database From Bak

Basic

```powershell
RESTORE DATABASE DatabaseName FROM DISK = 'd:\DatabaseNameBackupName.bak' WITH REPLACE;
```

If you want to move the internal files
```powershell
RESTORE DATABASE DatabaseName FROM DISK = 'c:\DatabaseNameBackupNamebak' WITH MOVE 'DatabaseName_Data' TO 'c:\data\DatabaseName_data.mdf', MOVE 'DatabaseName_Log' TO 'c:\data\DatabaseName_log.ldf', REPLACE;
```