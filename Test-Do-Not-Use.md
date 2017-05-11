Paste the script code from below into your storefront javascript window (Store Setting > Add Javascript to Storefront) in order to have your storefront groups (categories) appear in the homepage as icons. This also requires the proper CSS. The easiest way to implement is to use the agOnline Simple Theme.

```

<script type="text/javascript">
$(document).ready (function () {
  
 if ($(".cellbottom").length>0)
 {
var newRow = $(".cellbottom")[0].insertRow(3)
var newCell = newRow.insertCell (0);
newCell.colSpan = 2;
$(newCell).append ("<div id='categoryList' ></div>")
$("div>ul.rtUL>.rtLI>div>a").each (function (ind, obj)
{
  $("#categoryList").append ("<div id='categoryicons'><a href='" + encodeURI ($(obj).attr ("href")) + "' style='background-image:" + 
$("#logo").css ("background-image").replace ("logo.png", encodeURI($(obj).text ()) + ".png" ) + "'>" + "<p id='icontext'>" + $(obj).text
() + "</p></a></div>");
});
 }
});
</script>

```