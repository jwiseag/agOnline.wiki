Insert this into the description for any customization step on which you want the page view to switch to the 2nd page. Most commonly you would put this on Step 2 of a 2-sided document, so that the second page automatically shows when the customer goes to customize the back.

```

<script>
$(document).ready(function() {
setTimeout(function()
{
SlideShowNavigate(1);
}, 400);
});
</script>

```