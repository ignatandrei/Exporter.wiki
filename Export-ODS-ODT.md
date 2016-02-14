Video Tutorial at <https://youtu.be/9MnpTRz-CUI>

# Method 1 - project in GitHub
You can download the project from <https://github.com/ignatandrei/Exporter> and execute ExporterConsole ( right click in Solution Explorer, set as startup project)

# Method 2 - class for each export
Imagine that you have a class Person and you have a List of persons to export in Excel 2007.
The code is simple
```csharp
    List<Person> listWithPerson  = ... //obtained from database
    var export=new ExportODS<Person>();
    var data = export.ExportResult(listWithPerson);
    File.WriteAllBytes("a.ods", data);
    Process.Start("a.ods");
```
(Do not forget 
```csharp    
using ExporterObjects;
using ExportImplementation;  
```
)

For ODT there is a class ExportODT


# Method 3 - factory
```csharp
    List<Person> listWithPerson  = ... //obtained from database
    var data = data = ExportFactory.ExportData(listWithPerson, ExportToFormat.ODS);
    File.WriteAllBytes("a.ods", data);
    Process.Start("a.ods");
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

