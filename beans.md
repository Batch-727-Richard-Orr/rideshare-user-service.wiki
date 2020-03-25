## Object Descriptions

There are currently 4 objects defined in the beans package:
- Admin
- Batch
- Car
- User
#### Admin
Represents administrators of the system with elevated powers to alter data. Contains two fields: **adminId** and **userName**. **adminId** is an int value representing the primary key, while **userName** is a string which must be 3-12 characters in length, restricted to alphanumeric and underscore, with the exception of the . character, which may also be present once.

#### Batch
Batch identifier for users of the system. Contains two fields: **batchNumber** and **batchLocation**. The **batchNumber** is an int representing the primary key and may not necessarily have any correspondence to an actual batch's number. **batchLocation** is a string identifying the location of the designated batch. 

#### Car
Represents cars registered in the system. Contains 7 fields:
- carId
- color
- seats
- make
- model
- year
- user

The **carId** is the int containing the primary key. The car is described by the **color**, **make**, and **model** strings and the **year** and **seats** ints, and contains a User object in **user** designating its owner.

#### User
Represents users who have signed up for the service, either as riders or as drivers. It contains _ fields:
- **userId**, an int representing the primary key.
- **userName**, a string containing the username, which must be 3-12 characters, restricted to alphanumeric and underscore, and optionally may include one dot inside.
- **firstName** and **lastName**, both strings up to 30 characters in length. The standard English alphabet, and the following characters are also permitted in the field(but not in one of the many constructors):
>ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖ×ØÙÚÛÜÝÞßàá
>âãäåæçèéêëìíîïðñòóôõö÷øùúûüýþÿĀāĂăĄąĆćĈĉĊ
>ċČčĎďĐđĒēĔĕĖėĘęĚěĜĝĞğĠġĢģĤĥĦħĨĩĪīĬĭĮįİıĲĳĴĵĶ
>ķĸĹĺĻļĽľĿŀŁłŃńŅņŇňŉŊŋŌōŎŏŐőŒœŔŕŖŗŘřŚśŜŝŞ
>şŠšŢţŤťŦŧŨũŪūŬŭŮůŰűŲųŴŵŶŷŸŹźŻżŽžſ
- **email**, a string in the format of:
	name@address.text or optional.dot@address.text
	allowing alphanumeric characters with 0-1 dot separators before the @ symbol, and requiring exactly 1 dot separators after the @ symbol. It must have 2-4 characters after the final dot. Note: this final restriction will reject some legitimate, though unlikely email addresses, for instance, those ending with .ac.uk, .tx.us, .miami, etc.
- **phoneNumber**, a string that accepts a variety of valid formats for North American phone numbers. The current design could result in formatting inconsistencies displayed on the main site. Additionally, the restrictions do not reject truly invalid phone numbers, for instance, 082-105-1234. It may be more productive to do server-side validation of telephone numbers and return them as simple strings such as 4145551234.
- **isActive**, **isDriver**, **isAcceptingRides**: self-descriptive boolean values.
- **hAddress**, **hCity**, **hState**, **hZip**: Represent the details of the user's home address. The inclusion of the ZIP code is likely superfluous, as it is only used needed by the U.S. Postal Service, and all communications will be through email.
- **wAddress**, **wCity**, **wState**, **wZip**: Represent the details of the user's work address.