#Code
```csharp
private static void Advanced_MultipleSheets()
        {
            var p = new Person { Name = "andrei", WebSite = "http://msprogrammer.serviciipeweb.ro/", CV = "http://serviciipeweb.ro/iafblog/content/binary/cv.doc" };
            var p1 = new Person { Name = "you", WebSite = "http://yourwebsite.com/" };
            var list = new List<Person>() { p, p1 };

            var kvp = new List<Tuple<string, string>>();
            for (int i = 0; i < 10; i++)
            {
                var q = new Tuple<string, string>("This is key " + i, "Value " + i);
                kvp.Add(q);
            }

            var export = new ExportExcel2007<Person>();
            var data = export.ExportMultipleSheets(new IList[] { list, kvp });
            if (!writeAndStartFile("multiple.xlsx", data))
                Console.WriteLine(" !!!!!!!!!!Could not delete multiple.xlsx");           

        }
```