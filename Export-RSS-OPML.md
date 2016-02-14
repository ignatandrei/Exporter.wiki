Video tutorial at <https://youtu.be/4xGenEa61kg>
#Prerequisites
The OPML must contain
```xml
<outline type="rss" xmlUrl="...
```
(see above example)
#Code
```csharp
  string opml = @"<?xml version='1.0' encoding='utf-8'?>
<opml version='1.0'>
	<head>
		<title>My Blogs</title>
	</head>
	<body>
		<outline text='Programming Blog En' htmlUrl='http://msprogrammer.serviciipeweb.ro/' type='rss' xmlUrl='http://msprogrammer.serviciipeweb.ro/feed/'/>
		<outline text='Programming Blog RO' htmlUrl='http://serviciipeweb.ro/iafblog/' type='rss' xmlUrl='http://serviciipeweb.ro/iafblog/feed/'/>
		<outline text='Personal Blog RO' htmlUrl='http://serviciipeweb.ro/propriu/' type='rss' xmlUrl='http://serviciipeweb.ro/propriu/feed'/>

	</body>
</opml> ";

                var data = ExportFactory.ExportOpmlRSS(opml,ExportToFormat.Excel2007);
                File.WriteAllBytes("opml.xlsx",data);
                Process.Start("opml.xlsx");
                
```