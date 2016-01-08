# Demo C#
## Method 1:
You can download the project from https://github.com/ignatandrei/Exporter and execute ExporterConsole ( right click in Solution Explorer, set as startup project)

# Method 2:

Imagine that you have a class Person and you have a List of persons to export in Excel 2007.
The code is simple

    
    var export=new ExportExcel2007<Person>();
    var data = export.ExportResult(new List<Person>() { p });
    File.WriteAllBytes("a.xlsx", data);
    Process.Start("a.xlsx");

(Do not forget 
using ExporterObjects;
using ExportImplementation;
)


