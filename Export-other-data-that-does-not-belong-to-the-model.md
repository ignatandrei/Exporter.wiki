
Every Export function has a params KeyValuePair<string, object>


Here we add the created date into HTML
```csharp
new KeyValuePair<string, object>("DateCreated",date));
```
#Code
```csharp

public void TestViewBag()
            {
                //in the HTML export default exists  the following line
                //Generated on @ViewBag.DateCreated
                var p = new Person { Name = "Andrei Ignat", WebSite = "http://msprogrammer.serviciipeweb.ro/", CV = "http://serviciipeweb.ro/iafblog/content/binary/cv.doc" };
                var export = new ExportHtml<Person>();
                var date = DateTime.UtcNow;
                var data = export.ExportResult(new List<Person>() { p },new KeyValuePair<string, object>("DateCreated",date));
                var str = Encoding.Unicode.GetString(data);
                Assert.IsTrue(str.Contains(date.ToString()));


          }
```