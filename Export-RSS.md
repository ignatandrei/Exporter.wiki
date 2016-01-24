Video Tutorial at <https://youtu.be/AJWIJRAs_Xc>
#Code:
```csharp
 // see TestCorrectRSS() test function in TestFactory
                var data=ExportFactory.ExportDataRSS("http://msprogrammer.serviciipeweb.ro/feed/", ExportToFormat.Excel2003XML);
                var str=Encoding.Unicode.GetString(data);
                File.WriteAllText("a.xls", str);
                Process.Start("a.xls");
```