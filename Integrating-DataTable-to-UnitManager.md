# 1st Investigation    
1. Include the library at the Top page (environment.html)  
Make sure that noConflict is executed to avoid crashing other jQuery functions.  

        <link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/v/dt/jqc-1.12.4/dt-1.10.15/fc-3.2.2/fh-3.1.2/datatables.min.css"/>
        <script type="text/javascript" src="https://cdn.datatables.net/v/dt/jqc-1.12.4/dt-1.10.15/fc-3.2.2/fh-3.1.2/datatables.min.js"></script>
        <script type="text/javascript">
        var jquery1_12_4 = jQuery.noConflict();
        </script>

1. Declare a dummy table with a lot of columns.  

        var table1=[
            "<thead>",
                "<tr>",
                    "<th>Firstname</th>", "<th>Lastname</th>", "<th>Age</th>", "<th>Firstname</th>", "<th>Lastname</th>", "<th>Age</th>", "<th>Firstname</th>", "<th>Lastname</th>", "<th>Age</th>",
                "</tr>",
            "</thead>",
            "<tbody>",
                "<tr>",
                    "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>", "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>", "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>",
                "</tr>", 
                "<tr>",
                    "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>", "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>", "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>",
                "</tr>", 
                "<tr>",
                    "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>", "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>", "<td>Eve</td>", "<td>Jackson</td> ", "<td>94</td>",
                "</tr>", 
            "</tbody>"].join();

1. Rewrite the table.  

        jquery1_12_4('#editAclSettingsTable').DataTable(table1);

1. Excute the following to verify that DataTable is working.  

        var table2 = jquery1_12_4('#editAclSettingsTable').DataTable( {
          sScrollX: "100%",
          sScrollXInner: "150%",
          bScrollCollapse: true        
        });
        new jquery1_12_4.fn.dataTable.FixedColumns(table2);

1. The result.  
![first try](./images/first_try.JPG "first try")

# 2nd Investigation  
1. [Complex header](https://datatables.net/examples/basic_init/complex_header.html) might work.  
