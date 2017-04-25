```

<script type="text/javascript">  
  function makeItDropDropQuick ()

{

            // adds hidden frame, so the execution will happen on that hidden frame instead of the main frame

            $("body").append ("<iframe id='hiddenFrameForLink' name='hiddenFrameForLink' style='display:none'></iframe>");

            // find all links that are buy it now ("place an order").

            $("a[tid*='btnBuyItNow']" ).each ( function (index, value)

            {

                        // check if the product name contains the word "Drop" – we decided that only products with the word Drop will go quickly

                        if ($(this).attr ("onclick").toLowerCase().indexOf ("drop") > -1)

                        {

                                       $(this).before ("<select id='" + $(this).attr ("id")  + "_quantity' value='0' style='width:40px'><option value='0'>0</option><option value='1'>1</option><option value='2'>2</option><option value='3'>3</option><option value='4'>4</option><option value='5'>5</option></select>")

                                        // changes the on click link to be executed on the new iframe, and adds an alert.

$(this).attr ("onclick", $(this).attr ("onclick").replace ("location.href", "alert('Product will be added to the shopping cart');localStorage.setItem('selectedQuantity', $('#" + $(this).attr ("id")  + "_quantity').val());$('#" + $(this).attr ("id")  + "_quantity').val(0);hiddenFrameForLink.location.href"));

                                        // replaces the a target to remote location

$(this).attr ("target", "hiddenFrameForLink");

// changes the caption of the button.

$(this).text ("Quick Drop Order");

                        } else if ($(this).attr ("onclick").toLowerCase().indexOf ("quick") > -1)
						
						// check if the product name contains the word "quick" – we decided that only products with the word Quick will go quickly
						
						{
						$(this).before ("<input id='" + $(this).attr ("id")  + "_quantity' value='1' style='width:40px'>")

                                        // changes the on click link to be executed on the new iframe, and adds an alert.

$(this).attr ("onclick", $(this).attr ("onclick").replace ("location.href", "alert('Product will be added to the shopping cart');localStorage.setItem('selectedQuantity', $('#" + $(this).attr ("id")  + "_quantity').val());$('#" + $(this).attr ("id")  + "_quantity').val(0);hiddenFrameForLink.location.href"));

                                        // replaces the a target to remote location

$(this).attr ("target", "hiddenFrameForLink");

// changes the caption of the button.

$(this).text ("Add to Cart");
			
			}

            });
			
$('a[href*="/Product/"]').each(function() {

var outer = this.outerHTML;

var replacementTag = 'span';

 

             // Replace opening tag (remove links from elements that are not the actual button)

var regex = new RegExp('<' + this.tagName, 'i');

             var newTag = outer.replace(regex, '<' + replacementTag);

 

             // Replace closing tag

             regex = new RegExp('</' + this.tagName, 'i');

             newTag = newTag.replace(regex, '</' + replacementTag);

 

             $(this).replaceWith(newTag);

});

}

 

 

 

$(document).ready (function (){

            // waits another second after the page loads

            setTimeout ( "makeItDropDropQuick ()", 1000)

 

if ($("#ctl00_cphMainContentFooter_WizardStepsNextPrev1_ButtonFinish").length > 0 && ($("#ctl00_containerPageProductName").text().toLowerCase().indexOf ("drop") > -1 || $("#ctl00_containerPageProductName").text().toLowerCase().indexOf ("quick") > -1) && document.referrer.indexOf("/Cart") == -1 )

{

            // check that there are no validation errors on page load

if ( $("#dvmValidationSummary ul li").text() == "")

{

// apply saved quantity to field.

$("#ctl00_cphMainContent_txtNumCopies").val (localStorage.getItem("selectedQuantity"));

                                    // click the “next” button

                                    window.location.href = $("#ctl00_cphMainContentFooter_WizardStepsNextPrev1_ButtonFinish").attr("href")

                                    // waits another second to check for validation records

setTimeout (function () {

                                                if ( $("#dvmValidationSummary ul li").text() != "")

                                                            alert ($("#dvmValidationSummary ul li").text());         

          }

, 1000)

}

else

{

alert ($("#dvmValidationSummary ul li").text());

}

}

});

$(document).ready(function() {
  if ($(".ClearingConfigCell")) {
    //hide the default costcentre field and label
    $("#ctl00_cphMainContent_ctlClearingUserData10000_lblCostCenter").hide();
    $("#ctl00_cphMainContent_ctlClearingUserData10000_txtCostCenter").hide();

    //append your custom form fields
    $(".ClearingConfigCell").append("Branch ID: <input type='text' id='customField1' value='' class='customCostCenterField' required><br>");
    $(".ClearingConfigCell").append("Shipper Number: <input type='text' id='customField2' value='' class='customCostCenterField' required><br>");


    //add some validation for your custom fields if needed
    validateClearingCustomFields()

    //now when your custom fields are changed, set the default costcenter form field to be custom field values separated by pipes
    $(".customCostCenterField").keyup(function () {
      $("#ctl00_cphMainContent_ctlClearingUserData10000_txtCostCenter").val ( $("#customField1").val() + "||" + $("#customField2").val() );
      validateClearingCustomFields()
    });
  }
});

function validateClearingCustomFields() {
{
 if ($("#customField1").val() != "")
    $("#ctl00_cphMainContentFooter_btnCheckout").show();
  else
    $("#ctl00_cphMainContentFooter_btnCheckout").hide();
  }
}

/*
//default code version without dropdown and nulling
function makeItQuick ()

{

            // adds hidden frame, so the execution will happen on that hidden frame instead of the main frame

            $("body").append ("<iframe id='hiddenFrameForLink' name='hiddenFrameForLink' style='display:none'></iframe>");

            // find all links that are buy it now ("place an order").

            $("a[tid*='btnBuyItNow']" ).each ( function (index, value)

            {

                        // check if the product name contains the word "quick" – we decided that only products with the word quick will go quickly

                        if ($(this).attr ("onclick").toLowerCase().indexOf ("quick") > -1)

                        {

                                       $(this).before ("<input id='" + $(this).attr ("id")  + "_quantity' value='1' style='width:40px'>")

                                        // changes the on click link to be executed on the new iframe, and adds an alert.

$(this).attr ("onclick", $(this).attr ("onclick").replace ("location.href", "alert('Product will be added to the shopping cart');localStorage.setItem('selectedQuantity', $('#" + $(this).attr ("id")  + "_quantity').val());hiddenFrameForLink.location.href"));

                                        // replaces the a target to remote location

$(this).attr ("target", "hiddenFrameForLink");

// changes the caption of the button.

$(this).text ("Add to Cart");

                        }

            });

$('a[href*="/Product/"]').each(function() {

var outer = this.outerHTML;

var replacementTag = 'span';

 

             // Replace opening tag (remove links from elements that are not the actual button)

var regex = new RegExp('<' + this.tagName, 'i');

             var newTag = outer.replace(regex, '<' + replacementTag);

 

             // Replace closing tag

             regex = new RegExp('</' + this.tagName, 'i');

             newTag = newTag.replace(regex, '</' + replacementTag);

 

             $(this).replaceWith(newTag);

});

}

 

 

 

$(document).ready (function (){

            // waits another second after the page loads

            setTimeout ( "makeItQuick ()", 1000)

 

if ($("#ctl00_cphMainContentFooter_WizardStepsNextPrev1_ButtonFinish").length > 0 && $("#ctl00_containerPageProductName").text().toLowerCase().indexOf ("quick") > -1 && document.referrer.indexOf("/Cart") == -1 )

{

            // check that there are no validation errors on page load

if ( $("#dvmValidationSummary ul li").text() == "")

{

// apply saved quantity to field.

$("#ctl00_cphMainContent_txtNumCopies").val (localStorage.getItem("selectedQuantity"));

                                    // click the “next” button

                                    window.location.href = $("#ctl00_cphMainContentFooter_WizardStepsNextPrev1_ButtonFinish").attr("href")

                                    // waits another second to check for validation records

setTimeout (function () {

                                                if ( $("#dvmValidationSummary ul li").text() != "")

                                                            alert ($("#dvmValidationSummary ul li").text());         

          }

, 1000)

}

else

{

alert ($("#dvmValidationSummary ul li").text());

}

}

});*/
</script>

```