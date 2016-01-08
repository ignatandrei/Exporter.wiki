Code:

        var dta = new DataTable("andrei");
        dta.Columns.Add(new DataColumn("ID", typeof(int)));
        dta.Columns.Add(new DataColumn("Data", typeof(string)));
        dta.Rows.Add(1, "test 1 ");
        dta.Rows.Add(2, "test 2 ");
        dta.Rows.Add(3, "test 3 ");
                
        var byte1 = ExportFactory.ExportDataFromDataTable(dta, ExportToFormat.Excel2007);