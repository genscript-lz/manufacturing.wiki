function centerSelect () {
            	var centerId = $("#warehouse_sel").val();
            	if(centerId=="") {
            		if($("#warehouse_sel").get(0).options.length>1) {
            			centerId = $("#warehouse_sel").get(0).options[1].value;
            		} else {
            			$("#workGroup_sel").get(0).options.length = 0;
       	 	          	return;
            		}
            	}
            	var formStr ="centerId="+centerId+"&roleName=Work Order Processing Manager";
            	$.ajax({
            		type: "POST",
            		url: "workorder_proc!workCenterSelectForAllGroup.action",
            		data: formStr,
            		dataType: 'json',
            		success: function(data, textStatus){
            			  $("#workGroup_sel").empty(); 
            			  var option = "<option value=''>All</option>";
            	          $("#workGroup_sel").append(option);
            			  for(var i=0;i<data.workGroupList.length;i++) {
            				  var option = "<option value='"+data.workGroupList[i].id+"'>"+data.workGroupList[i].name+"</option>";
            				  $("#workGroup_sel").append(option);
            			  }     
            		},
            		error: function(xhr, textStatus){
            		}
            	});          
            }