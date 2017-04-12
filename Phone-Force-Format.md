Create a variable string as a campaign dial.
This will hold the phone number entered.

Create a Variable to strip the formatting from your variable. . Including spaces.

```
 
FindAndReplace(FindAndReplace(FindAndReplace(FindAndReplace(FindAndReplace(@{Merchant Support Choice}, "(", ""), ")", ""), "-", ""), ".", ""), " ", "")

```

Create a content object and point it at your variable that strips the phone number.
```

FormatNumber(@{VarMinusPer)},”###-###-####”)

```

FormatNumber reads "." differently and will not create a phone number like "888.888.8888"  to format numbers to have "." you will have to use this qlingo.

```

if(Length(@{Phone 1 Strip}) > 0)

{

    SubString(@{Phone 1 Strip}, 0, 3) & "." & SubString(@{Phone 1 Strip}, 3, 3) & "." & SubString(@{Phone 1 Strip}, 6, 10)

}

else

{

    ""

}

```