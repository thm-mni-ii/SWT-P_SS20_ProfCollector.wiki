# Firebase Realtime Database
The framework into which our project is integrated uses a Firebase Database (https://firebase.google.com/) and the Firebase Realtime Database API to handle user data. Our project will expand the database to store the cards a user has in his collection.

## Setting up the database
A database can be created over the Firebase Console https://console.firebase.google.com/ and can be integrated into Unity using the following guide https://firebase.google.com/docs/unity/setup.

Information about how you can interact with your database through Unity is provided here https://firebase.google.com/docs/database/unity/start.

After you created a database you can connect it through the URL:

`FirebaseApp.DefaultInstance.SetEditorDatabaseUrl("https://mmo-spiel-1920.firebaseio.com"); //setup database url`

## How data is stored
A firebase database is a cloud-hosted JSON tree, which means our data is stored in JSON objects.
A tree for a user database would look something like this:

```
{
    "users": {
          "johnb": {
                   "name": "John Beinecke",
                   "age" : 21
           },
          "igak": {
                   "name": "Iga Komecka",
                   "age  : 19
           }
}  
```

Basic write operations are available through the `SetValueAsync()` function, which accepts all JSON types (string, long, double, ... ).
A C# object can be converted through the function `JsonUtility.ToJson()` and then stored with the `SetRawJsonValueAsync()`. An example for this would be:

```
private void writeNewUser(string userId, string name, int age) {
    User user = new User(name, age);
    string userJson = JsonUtility.ToJson(user);

    mDatabaseRef.Child("users").Child(userId).SetRawJsonValueAsync(userJson);
}
```

Which would be called like `writeNewUser("johnb", "John Beinecke", 21);`.

Additional information on how to store data can be found here https://firebase.google.com/docs/database/unity/save-data.

## Retrieving Data
You can retrieve your data from the server through the `GetValueAsync()` function. It gives a static snapshot of the contents at a given path, if there is no data, the result is `null`.
A short example of how users could be retrieved:
```
FirebaseDatabase.DefaultInstance
    .GetReference("Users")
    .GetValueAsync().ContinueWith(task => {
        if (task.IsFaulted) {
            // Handle the error...
        }
        else if (task.IsCompleted) {
            DataSnapshot snapshot = task.Result;
            // Do something with snapshot...
        }
    });
```
Firebase also supports listening to events. For more information about retrieving data look here https://firebase.google.com/docs/database/unity/retrieve-data.
