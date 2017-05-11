This script will place icons in the center of your home page, representing any active category. It will place a square object, with the category's text at the bottom center. You must be using the agOnline Simple Theme for these to format well on screen.

If you want to have an image inside the square object, you simply need to load a .png with the exact same name as the category. For instance, if you create an icon graphic for your Marketing Materials category, the image file must be named "Marketing Materials.png" and must be loaded into the same skin folder as your storefront is using, on the uStore server.

Here is the script to paste into your storefront:

```

<script type="text/javascript">
$(document).ready (function () {
  
    // main window
    if ($(".cellbottom").length>0)
    {
        var newRow = $(".cellbottom")[0].insertRow(3)
        var newCell = newRow.insertCell (0);
        newCell.colSpan = 2;
        $(newCell).append ("<div id='categoryList'></div>")
        
        $("div>ul.rtUL>.rtLI>div>a").each (function (ind, obj)
        {
            paintOneCategory (ind, obj) 
        });
    }

    // sub category

    else if ($(".rtSelected").length > 0)
    {
        $(".mainarea").prepend ("<div id='categoryList'></div>");
        $(".rtSelected").next ().find (">.rtLI>div>a").each (function (ind, obj)
        {
            paintOneCategory (ind, obj) 
        });
    
    }

});



function paintOneCategory (ind, obj)
{

  $("#categoryList").append ("<div id='categoryicons'><a href='" + encodeURI ($(obj).attr ("href")) + "' style='background-image:" + 
        $("#logo").css ("background-image").replace ("logo.png", encodeURI($(obj).text ()) + ".png" ) + "'>" + "<p id='icontext'>" + $(obj).text() + "</p></a></div>");
}

</script>

```