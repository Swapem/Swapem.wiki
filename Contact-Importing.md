Utilizes this plugin:

https://github.com/rt2zz/react-native-contacts

Refer to the link for installation details.

**Key Elements of Using the Plugin:**

    var Contacts = require('react-native-contacts')

    var newPerson = {
      familyName: "Lee",
      givenName: "Junoh",
      phoneNumbers: 
         [ { number: '888-555-5512', label: 'mobile' },
           { number: '888-555-1212', label: 'home' } ],
      emailAddresses: [{
        label: "work",
        email: "j.lee1103@hotmail.com",
      }],
    }

    Contacts.addContact(newPerson, (err) => {
      if(err && err.type === 'permissionDenied'){
        // x.x
      } else {
        console.log("added Junoh Lee to contacts list")
      }
    })


1. UserInformation format described above (newPerson)
2. How to add contacts (Contacts.addContact(...))
3. Note that you need to grant permissions for the device to use the address book : Contacts.requestPermission(...)