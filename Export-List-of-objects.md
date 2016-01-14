Video tutorial at [YouTube Export list of objects](https://youtu.be/HmQdhrgS9gE)

# Method 1 - project in GitHub
You can download the project from <https://github.com/ignatandrei/Exporter> and execute ExporterConsole ( right click in Solution Explorer, set as startup project)

# Method 2 - class for each export

Imagine that you have a class Person and you have a List of persons to export in Excel 2007.
The code is simple
```csharp
    List<Person> listWithPerson  = ... //obtained from database
    var export=new ExportExcel2007<Person>();
    var data = export.ExportResult(listWithPerson);
    File.WriteAllBytes("a.xlsx", data);
    Process.Start("a.xlsx");
```
(Do not forget 
```csharp    
using ExporterObjects;
using ExportImplementation;  
```
)

For Word2007 there is a class ExportWord2007  
For PDF there is a class ExportPdfiTextSharp4   


# Method 3 - factory
```csharp
    List<Person> listWithPerson  = ... //obtained from database
    var data = data = ExportFactory.ExportData(listWithPerson, ExportToFormat.Excel2007);
    File.WriteAllBytes("a.xlsx", data);
    Process.Start("a.xlsx");
```
(Do not forget   
```csharp
using ExporterObjects;  
using ExportImplementation;       
```
)

# Method 5 - tests
Run the tests in order to see exports

#Method 6 - WebAPI
POST your list to <http://exporter.azurewebsites.net/Help>
But there are not the other methods much easy to reproduce?



