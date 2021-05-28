# References 
```csharp
new RealtimeDatabase().Read<T>();
new RealtimeDatabase().ReadValue();

new RealtimeDatabase().ReadKeyValuePairs<User>();
new RealtimeDatabase().ReadKeyValuePairs();

new RealtimeDatabase().RawRead();
new RealtimeDatabase().RawRead(true);
```

# Reading Value of specific Child

For reading value of a child, which doesn't contain a collection, use `Read<T>()` or `ReadValue()`

## `Read<T>()`

Read value and try to convert to the desired type. Throws error, if the value can not be converted to the desired type. 

```csharp
new RealtimeDatabase().Read<T>();
```

#### Example

```csharp
firebase.Child("user/999").Read<User>().OnSuccess(res =>
{
    Debug.Log(res.Id);
});
```

**Best Case:** Use when value is known and converted from the Json. 


## `ReadValue()`

`ReadValue()` either returns the value in any primitive datatypes or in JSON String if the value is a JSON Object.

```csharp
new RealtimeDatabase().ReadValue();
```

#### Example

```csharp
firebase.Child("notices/51").ReadValue().OnSuccess(res =>
{
    Debug.Log(res);
});
```

**Best Case:** Use when value is defined as a primitive type or JSON Object is unknown.



# Reading Collections (Key-Value Pairs)

For retrieving a collections, in Dictionary <string, T> format, use `ReadKeyValuePairs()` or `ReadKeyValuePairs<T>()`. Both function does same in operation, use as it fits the requirement. 

## `ReadKeyValuePairs()`



```csharp
firebase.Child("users").ReadKeyValuePairs().OnSuccess(res =>
{
    //Returns response in Dictionary<string,string> (Dictionary<string,string>)
    //item.value.id is a property of user class
    foreach (var item in res)
        Debug.Log($"Key: {item.Key} - Value: {item.Value}\n");
}).
OnError(error =>
{
    Debug.LogError(error.Message);
});

firebase.Child("users").ReadKeyValuePairs<User>().OnSuccess(res =>
{
    //Returns response in Dictionary<string,User> (Dictionary<string,T>)
    //item.value.id is a property of user class
    foreach (var item in res)
        Debug.Log($"Key: {item.Key} - Value: {item.Value.id}\n");
});

firebase.Child("notices/51").ReadValue().OnSuccess(res =>
{
    //response can be in Json or simple string value
    //JSON will be returned if child value is an json object
    //simple string value will be returned if child value represents key-pair value
    Debug.Log(res);
});

firebase.Child("user/999").Read<User>().OnSuccess(res =>
{
    //response will be converted to desired type
    //Throws JsonUtilty error if couldn't be converted to desired type
    //best case to use when value is known as an object
    Debug.Log(res);
});

firebase.Child("product").Child("orange").RawRead().OnSuccess(res =>
{
    //Returns response in Json string
    Debug.Log(res);
});

//Shallow
firebase.Child("product").Child("orange").RawRead(true).OnSuccess(res =>
{
    //Returns response in Json string
    Debug.Log(res);
});
```