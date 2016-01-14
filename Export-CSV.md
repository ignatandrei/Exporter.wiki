Video demo at [YouTube Export CSV](https://www.youtube.com/watch?v=k3mMrPvUoRg&index=3&list=PL4aSKgR4yk4MqsH5M-f1f5YLVG-nwr4FG)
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