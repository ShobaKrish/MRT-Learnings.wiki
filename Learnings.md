About MRT:


MRT application includes specific features such as  alerts, Discussions,email,Interactive map,SSIS
It also enables Enable ACE Internal/External users to redirect from Enterprise Party Information application to MRT application through SSO.
third party vendors - AXCO ,MAX , 
service oriented architecture
Basic functionaalite -Insurance directory
write and maintain multinational business
Internal(Chubb)  external(AXCO ,MAX ,) data

1. Adding a Dynamic columns and rows to list : 


DataTable myColumnDataTable = new DataTable();
 DataTable myRowDataTable = new DataTable();
                myColumnDataTable = reportDataDataTable;
                 myRowDataTable = ColumnsDataTable;
                 List<string> DynamicColumnNames = new List<string>();
                 int count = 1;
                 foreach (DataColumn column in myColumnDataTable.Columns)
                 {
                     if (count <= 4)
                     {
                         DynamicColumnNames.Add((string)column.ToString));
                         count++;
                     }
                 }
                 foreach (DataRow row in myRowDataTable.Rows)
                 {
                     DynamicColumnNames.Add((string)row["Questionalias"].ToString());
                 }
                   columnNames = new List<string>(DynamicColumnNames.ToList());


2. Query to get count of tables ,functions and procedures:

--Count from POC environment

select count(*) as TablesCount from sys.tables   --115
SELECT COUNT(*) AS PROCEDURE_COUNT FROM INFORMATION_SCHEMA.ROUTINES WHERE ROUTINE_TYPE = 'PROCEDURE'  --210
  SELECT COUNT(*) AS FUNCTION_COUNT FROM INFORMATION_SCHEMA.ROUTINES WHERE ROUTINE_TYPE = 'FUNCTION' --43
  SELECT COUNT(*) AS VIEW_COUNT FROM INFORMATION_SCHEMA.VIEWS  --2
  Select name,type from sysobjects where type='TR'
--  name	type
--TG_RefPContacts_NetworkUserID	TR


3. SELECT SUBSTRING('SQL Tutorial', 1, 6) 
   SELECT CHARINDEX('t', 'Customer')
   SELECT CHARINDEX('mer', 'Customer' )