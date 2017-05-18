This one adds the sub categories and a dropdown menu.

```

<script type="text/javascript">
$(document).ready (function () {
  //ustor settings part
  
  //adding icons
 if ($(".cellbottom").length>0)
 {
var newRow = $(".cellbottom")[0].insertRow(3)
var newCell = newRow.insertCell (0);
newCell.colSpan = 2;
$(newCell).append ("<div id='categoryList' ></div>")
$("div>ul.rtUL>.rtLI>div>a").each (function (ind, obj)
{
  $("#categoryList").append ("<div id='categoryicons'><a href='" + encodeURI($(obj).attr ("href")) + "' style='background-image:" + 
$("#logo").css ("background-image").replace ("logo.png", encodeURI($(obj).text ()) + ".png") + "'>" + "<p id='icontext'>" + $(obj).text() + "</p></a></div>");
});
 }
 
 
 //adding categories dropdown
 if($("div>ul.rtUL .rtLI>div>a").length>0){
	$('#fullpage').append ('<style>.catDropList a:hover {background-color: #f1f1f1;} .catDropList a {color: black;padding: 12px 16px;text-decoration: none;display: block;font-family: Gotham, Helvetica, Sans-Serif;} .catDropList{display: none;position: absolute;background-color: #f9f9f9;min-width: 160px;z-index: 1;    box-shadow: 0px 8px 16px 0px rgba(0,0,0,0.2);}.catDropBlock{position: absolute;display: inline-block;top: 35px;right: 110px;} .catDropBlock:hover .catDropList {display: block; z-index: 3;}</style><div class="catDropBlock"><button class="dropbtn">Menu</button>  <div class="catDropList" ></div></div>')
	$("div>ul.rtUL .rtLI>div>a").each (function (ind, obj)
	{
	  $(".catDropList").append ("<a href='" + $(obj).attr ("href") + "'>" + $(obj).text() + "</a>");
	});
 }
  
  //icons for subcategories
  
 if(window.location.pathname.indexOf("Category") > -1) {
	
	$("#pager1").append ('<style></style><table style="width: 100%;" id="iconsInTable"><tr></tr></table>');
	var newRow = $("#iconsInTable")[0].insertRow(0)
	var newCell = newRow.insertCell (0);
	newCell.colSpan = 2;
	$(newCell).append ("<div id='categoryList' ></div>")
	
	var curCat = window.location.pathname.split( '/' );
	curCat = curCat[curCat.length-1];
	
	var selCat = $('.rtSelected')[0].parentNode.childNodes;
	
	if (selCat.length > 1){//if selected category has subcategories
		
		for (var i = 1; i <= selCat[1].childNodes.length-2; i++){
			var iconLinc = selCat[1].childNodes[i].childNodes[0].getElementsByTagName('a')[0].href;
			var iconText = selCat[1].childNodes[i].childNodes[0].getElementsByTagName('a')[0].text;
			
			$("#categoryList").append ("<div id='categoryicons'><a href='" + iconLinc + 
			  "' style='background-image:" + 
			$("#logo").css ("background-image").replace ("logo.png", encodeURI(iconText) + ".png") + "'>" + "<p id='icontext'>" + iconText + "</p></a></div>");
		}
	}
		/* - denied logic start
		$(".rtUL .rtLI a").each (function (ind, obj)
		{
		  console.log ('$(obj).attr ("href") : ' + $(obj).attr ("href"));
		  console.log ( '$(obj).text () : ' + $(obj).text ());
		  var checkedCat = $(obj).attr ("href").split( '/' );
		  var checkedCat = checkedCat[checkedCat.length-1];
		  
		  if (checkedCat == curCat){
			  console.log('its .parentElement.parentNode.childNodes : ' + $(obj)[0].parentElement.parentNode.childNodes[0].innerHTML)
		  }
		});*/
}
 
});
</script>

```