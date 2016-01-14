#Code if you have JSON already:
```csharp
    string json= @"[
        { 'Name':'Andrei Ignat', 
            'WebSite':'http://msprogrammer.serviciipeweb.ro/',
            'CV':'http://serviciipeweb.ro/iafblog/content/binary/cv.doc'        
        },
    { 'Name':'Your Name', 
            'WebSite':'http://your website',
            'CV':'cv.doc'        
        }
    ]";
    var data = ExportFactory.ExportDataJson(json, ExportToFormat.Excel2007);
    File.WriteAllBytes("a.xlsx", data);
    Process.Start("a.xlsx");
```

#Code when you download json with HttpClient


```csharp
var url = "https://api.github.com/search/users?q=ignata";
                var client = new HttpClient();
                client.DefaultRequestHeaders.Add("user-agent", "AA");
                var json = await client.GetStringAsync(url);
                var jObj = JObject.Parse(json);
                var data = ExportFactory.ExportDataJson(jObj["items"].ToString(), ExportToFormat.Excel2007);
                
                File.WriteAllBytes("a.xlsx", data);
                Process.Start("a.xlsx");                
```


