All methods are on class `OSClient`

### `public async Task Init (string newUrl)`
Used to initiate the server endpoint (internally). Must be called successfully before any other methods are used.

Will throw NotOrderSoftServerException if the test fails, otherwise will set internal endpoint to newUrl.

newUrl must both contain the leading "http://" and the trailing backslash for `Uri` to recognise it.

#### Example
```csharp
async OSClient InitiateClient () {
    var client = new OSClient();
    await client.Init("http://127.0.0.1:8080/");
    return client;
}
```

### `public async Task Login (string username, string password)`
Used to set internal SessionId - must be called successfully before any authenticated methods are used.

#### Example
```csharp
{ // ...
    await client.Login("JohnSmith", "P455w0rd");
}
```

### `public async Task<OrderObject> GetOrder (string orderId = null, int? tableNum = null)`
Used to retrieve the `OrderObject` associated with either an `orderId`, or the order from table number `tableNum` that is not yet complete.

Each parameter should be passed as a named parameter in any order.

Returns a Task that resolves to an OrderObject.

#### Example
```csharp
{ // ...
    var tableFourOrder = await client.GetOrder(tableNum: 4);
    var someOrder = await client.GetOrder(orderId: "b855af3a-ae83-11e8-98d0-529269fb1459");
}
```

### `public async Task<string> SetOrder (OrderObject toSet)`
Used to set the order associated with OrderObject on the server. If there is an OrderId in toSet, the record will be updated; otherwise, a new one will be created. If the latter is the case, ensure that all required fields are defined.

Returns a Task that resolves to a String containing the orderId of either the new order or the changed order.

#### Example
```csharp
{
    var someOrder = await client.GetOrder(orderId: "b855af3a-ae83-11e8-98d0-529269fb1459");
    // modify someOrder...
    var changedOrderId = await client.SetOrder(someOrder);
}
```

### `public async Task<string[]> GetOpenOrders ()`
Retrieves the orderIds of currently incomplete orders from the server.

Returns a Task resolving to a string array containing orderIds of incomplete orders.

#### Example
```csharp
{
    var openOrderIds = await client.GetOpenOrders();
    foreach (var orderId in openOrderIds) {
        // Print each order ID to STDOUT
        Console.WriteLine(orderId);
    }
}
```

### `public async Task<string[]> GetUnpaidOrders ()`
Similar to GetOpenOrders, but unpaid orders instead.

### `public async Task<DishObject[]> GetDishes (string category = null, int? dishId = null, float? minPrice = null, float? maxPrice = null)`
Retrieves dishes based on filter criteria. Like GetOrder, each parameter should be passed as a named parameter.

Returns a Task resolving to an array of DishObject matching criteria.

#### Example
```csharp
{
    var sideDishes = await client.GetDishes(category: "sides");
    foreach (var dish in sideDishes) {
        // Print the name of each dish
        Console.WriteLine(dish.Name);
    }
}
```

### `public async Task<string[]> GetCategories ()`
Used to get the names of all categories present in database. Returns a Task resolving to a string array.

#### Example (in visual basic)
```vb
Dim cats = Await client.GetCategories()
For Each cat In cats
    Console.WriteLine(cat)
Next
```

### `public async Task<UserObject> GetUserDetails (string userId)`
Returns a Task resolving to a UserObject corresponding to userId

#### Example
```csharp
{
    var userId;
    // ... get userId ...
    var userDetails = await client.GetUserDetails(userId);
    Console.WriteLine("User: " + userDetails.Username);
}
```

### `public async Task<String> GetCurrentUserId ()`
Returns a Task resolving to a String that contains the current user's UserId

#### Example (Visual Basic)
```vb
Dim thisUserId = Await client.GetCurrentUserId()
Console.WriteLine("User ID: " + thisUserId)

Dim thisUser = Await client.GetUserDetails(thisUserId)
Console.WriteLine("Username: " + thisUser.Username)
```