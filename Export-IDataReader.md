IDataReader could be a SqlDataReader , OracleDataReader, MySqlDataReader, others - obtain from database or from a table ( see 
```csharp
[TestMethod]
public void TestIDataReader()
```
Video at <https://youtu.be/kDfNjY1Lfkg>
#Code:
```csharp
var dataReader = //obtain IDataReader( SqlDataReader , OracleDataReader, MySqlDataReader, others) from database
var byteIDataReader = ExportFactory.ExportDataIDataReader(dataReader, ExportToFormat.Excel2003XML);
var str = Encoding.Unicode.GetString(byteIDataReader);
File.WriteAllText("a.xls", str);
Process.Start("a.xls");
```