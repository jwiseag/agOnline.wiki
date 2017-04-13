If you have access to add javascript to a certain page, you can use it to modify text in the HTML. For instance you can modify the Proof button to say something other than Proof. This can be done through localization as well, but with localization the change affects all storefronts. Using javascript, you can change a specific store or page. The javascript is:

```

<script type="text/javascript">
  
 $(document).ready(function () {

  $('[ID of Object You Want to Change]').html('[Replacement Text]');
});

</script>

```

For example
```

<script type="text/javascript">
  
 $(document).ready(function () {

  $('#ctl00_cphMainContent_ctl10_lbtnProof').html('Preview Booklet');
});

</script>

```

In the above example, you would place this js inside of an HTML Generic Product Property's Markup field.