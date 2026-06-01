# Client Side Auth
## Key Information
> [!CAUTION]
> Before we start coding I just want to point out the weakness in a client side Auth system, the user could use a previosly used <kbd>Private Code </kbd >and automattically log in with an account they don't own. 
```
window.redirect="https://auth.itinerary.eu.org/auth?redirect=aHR0cHM6Ly9leGFtcGxlLmNvbQ&name=Scratch%20Auth
```
The `/Auth` part of the url means tells it to go to the auth landing.  
The `redirect=` parameter tells Scratch Auth our Base64 Encoded Return URL.  
The `name=` parameter is optional and can share the application name.  

This will return to our Landing as specified with the redirect and there we can proccess the response.  
This will return a url parameter of our provate code.  
```
https://example.com/LoginSuccess/?privateCode=383130c6f66b1ab463ec7659f573e5c4672b994ba5503dec56de44b979e63d349bae0052f0ee4a00ae4c2ecfd8bbb76881a4e29c9fa7ed7e83edc404b28ea
```
We can then use javascript to fetch the json data from the API telling us who the user is.
```
async function AuthenticateUser() {
  try {
    // 1. Initiate the network request
    const response = await fetch('https://auth-api.itinerary.eu.org/auth/verifyToken/'+ PrivateCode); // You have to have already defined a private code variable on the URL parameter
    //This is where the User could manipulate the private code
    if (!response.ok) {
      throw new Error(`Request Error${response.status}`);
    }

    const data = await response.json(); 
    
  } catch (error) {
    Console.log('error:' + error
  }
}

AuthenticateUser();
```