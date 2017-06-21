 //获取dataGrid的列表对象属性
	var $datagrid = $("#table_id").datagrid("options");
    if ($datagrid != undefined) {
        $datagrid.pageNumber = 1;
    }
    
    
    //获取dataGrid的分页对象
    var $getPager = $("#table_id").datagrid('getPager');
    var $pagination = $($getPager).pagination("options");
    if ($pagination != undefined) {
        $pagination.pageNumber = 1; 
    }