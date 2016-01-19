#Code:
```csharp
 // see TestCorrectRSS()
                var data=ExportFactory.ExportDataRSS("http://msprogrammer.serviciipeweb.ro/feed/", ExportToFormat.Excel2003XML);
                var str=Encoding.Unicode.GetString(data);
                File.WriteAllText("a.xls", str);
                Process.Start("a.xls");
```