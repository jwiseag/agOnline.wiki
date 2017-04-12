For many fields, simply mapping to the proper table and field can be done via the uCreate dropdowns. User information such as First Name, Last Name, Title, Phone, Email, and Company Name can be done this way without writing a query. 

From the customization dial, check the box next to Take Value from Data Source

In the dropdowns:
Table or View: Users >
Value Field: (FirstName, LastName, etc.)
User ID Field: UserID

For fields not found in the typical User Info setup, for example Shipping info, you may need to write a custom query. Here are the queries for some of the common user fields.

Address 1:
```

SELECT Address1 AS Text, Address1 AS Value, ISDEFAULT=1 
FROM Address 
WHERE UserID = @UserID AND StatusID = 1 AND AddressTypeID =2

```
Address 2:
```

SELECT Address2 AS Text, Address2 AS Value, ISDEFAULT=1 
FROM Address 
WHERE UserID = @UserID AND StatusID = 1 AND AddressTypeID =2

```
City:
```

SELECT City AS Text, City AS Value, ISDEFAULT=1 
FROM Address 
WHERE UserID = @UserID AND StatusID = 1 AND AddressTypeID =2

```
State:
```

select code as text, code as value, 1 as isdefault from Province P1 left join Address A on A.[state] = P1.[ProvinceID] where userid = @UserID

```
Zip:
```

SELECT Zip AS Text, Zip AS Value, ISDEFAULT=1 
FROM Address 
WHERE UserID = @UserID AND StatusID = 1 AND AddressTypeID=2

```