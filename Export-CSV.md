#Code:
```csharp

    var arrCSV= new List<string>();
    arrCSV.Add("Name,WebSite,CV");
    arrCSV.Add("Andrei Ignat,http://msprogrammer.serviciipeweb.ro/,http://serviciipeweb.ro/iafblog/content/binary/cv.doc");
    arrCSV.Add("Andrei Ignat,http://msprogrammer.serviciipeweb.ro/,http://serviciipeweb.ro/iafblog/content/binary/cv.doc");

    var data = ExportFactory.ExportDataCsv(data.ToArray(), ExportToFormat.Excel2007);
    File.WriteAllBytes("a.xlsx", data);
    Process.Start("a.xlsx");
```