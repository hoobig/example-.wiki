function initDatatable(){
    try {
        //Create datatable
        var table = $('#table_assessment_list').DataTable( {
            language: {
                "sZeroRecords"  :    "",
                "emptyTable"    :     "",
                "sSearch"       : "",
            },
            "destroy"           : true,
            "searching"         : false,
            "paging"            : false,
            "bInfo"             : false,
            "bFilter"           : true,
            "bSort"             : true,
            "scrollY"           : '400px',
            "scrollCollapse"    : true,
            "order"             : [],
            "columnDefs"        : [
            {
                "targets"       : [ 0,1,3 ],
                "orderable"     : false,
            },{
                "targets"       : [ 2 ],
                "orderable"     : true,
            }],
            "columns"           : [
            { 
                'data'          : 'name',
                'className'     : 'name col-name',
            },{ 
                'data'          : 'description',
                'className'     : 'description col-description',
            },{ 
                'data'          : 'max_point',
                'className'     : 'max_point col-max-point',
            }],
            autoWidth: true,
        });
    } catch (e) {
        alert('initDatatable' + e.message);
    }
} 