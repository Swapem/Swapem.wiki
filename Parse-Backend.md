Refer here for JS api:

https://parse.com/docs/js/guide
https://parse.com/docs/js/api/classes/Parse.Query.html

Application Id
8ejr07x24pTYlxz76vCnQS1srDLuLH3mXTbPGJKh

JavaScript Key
4aUKjPF9Pl39GkIv1d7UcpNQU4LeRpu2kYdnZ6dk

**Schema**

DeviceLocations(UUID String, DeviceToken String, Name String, Searching Boolean, Location Geopoint)

example entry -> (testUUID, testToken, Junoh, false, {40, 50})

**Periodic Pushing of Location Data**
Location data will be sent periodically by users to the DeviceLocations table with the "Searching" boolean set to false. When a user scans for other users, this flag will be set to true. After the search is over, it will be set back to false.

**Key Elements for Usage**

    var Parse = require('parse/react-native');

    Parse.initialize(
      "8ejr07x24pTYlxz76vCnQS1srDLuLH3mXTbPGJKh", 
      "4aUKjPF9Pl39GkIv1d7UcpNQU4LeRpu2kYdnZ6dk");


    // Parse Object
    var DeviceLocations = Parse.Object.extend("DeviceLocations");

    // Data Instance of DeviceLocations table
    var deviceLocation = new DeviceLocations();

    // User's location  
    var userGeoPoint = new Parse.GeoPoint.current({
        success: function(userGeoPoint){
            console.log(userGeoPoint); 

            // Only if User's current location is successfully accessed then
            // insert the value into the db.
            deviceLocation.save({
                uuid: "sampleUUID3",
                deviceToken: "sampleToken3",
                name: "Ann3",
                searching: false,
                location: userGeoPoint
             },{
              success: function(gameScore) {
              // The object was saved successfully.
              alert('New object created with objectId: ' + deviceLocation.id);
              },
              error: function(gameScore, error) {
              // The save failed.
              alert('Failed to create new object, with error code: ' + error.message);
              }
            });
          }
      });

**Querying for Nearby Users**
A scan for nearby users will be done through a query request to the DeviceLocations table. It will search for users with the following criteria.

**Basic Query Structure**
1. Create a Query Object
2. Set conditions on the query
3. find() -> Possible to define what to do on success.

Search for users that:
* Is not the user searching
* Has "Searching" set to true
* is within 100m

query.notEqualTo("deviceToken", {User's Device Token})
query.equalTo("searching", true)    
query.withinKilometers("location", userGeoPoint, 0.1)    // Return those within 100m                                
query.select("deviceToken", "Name")   // Restrict fields returned to "DeviceToken" and "Name"