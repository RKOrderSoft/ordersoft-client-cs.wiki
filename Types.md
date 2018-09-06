These are three types that will be commonly exposed to the user:
### `OrderObject`
#### Fields
* `string OrderId`
* `string[] Dishes`
* `string Notes`
* `DateTime? TimeSubmitted`
* `DateTime? TimeCompleted`
* `DateTime? TimePaid`
* `string ServerId`
* `int TableNumber`
* `float? AmtPaid`

The following fields are used internally & for JSON serialisation
* `string DishesString`
* `string TimeSubmittedString`
* `string TimeCompletedString`
* `string TimePaidString`

### `DishObject`
#### Fields
* `int DishId`
* `string Name`
* `float BasePrice`
* `float UpgradePrice`
* `string[] Sizes`
* `string Category`
* `string Image`
* `string Description`

The following field is used internally & for JSON serialisation
* `string SizesString`

### `UserObject`
#### Fields
* `string UserId`
* `string Username`
* `int AccessLevel`
* `DateTime? DateAdded`

Used for JSON serialisation:
* `string DateAddedString`