$("#upload_btn").click( function(){
		$('#upload_btn').attr("disabled", true);
		var upURL = "workorder_entry!uploadFile.action" +"?docType=" + $('#pdt_docType_sel').fieldValue(); 
		//ajax form post
		var options = {
			success:function(data){
				var documentList = data;
				var tmpStr = getFileListHtml(documentList);
				$("#save_form").find("#fileListTable").append(tmpStr);
				var file = $("#upload_file");
				file.after(file.clone().val(""));
				file.remove();
		        $('#upload_btn').attr("disabled", false);
			},
			error: function(data){
				if(data.responseText){
					alert(data.responseText);
				}else{
					alert("File too large.");
				}
				$('#upload_btn').attr("disabled", false);
			},
			dataType:"json",
			resetForm:false,
			url: upURL,
			type: "post"
		};
		$("#save_form").ajaxForm(options);
		$("#save_form").submit();
	}); 