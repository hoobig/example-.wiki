function initDatatable(table_id = ''){
    try {
        //Create datatable
        if(table_id == '') {
            table_id = 'table_user_list';
        }
        var table = $('#' + table_id).DataTable( {
            language: {
                "sZeroRecords"  :    "",
                "emptyTable"    :     "",
                "sSearch"       : "",
            },
            "destroy"        : true,
            "searching"      : true,
            "paging"         : false,
            "bInfo"          : false,
            "bFilter"        : true,
            "bSort"          : true,
            "scrollY"        : '500px',
            "scrollCollapse" : true,
            "order": [],
            "columnDefs"     : [
            {
              "targets"     : [ 0,1 ],
              "orderable"   : true,
          }
          ],
          autoWidth: false,
          "initComplete": function(settings, json) {
          }
      });
    } catch (e) {
        alert('initDatatable' + e.message);
    }
}