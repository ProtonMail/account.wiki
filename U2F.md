# U2F 

The main steps and concepts of U2F are explained [here](https://developers.yubico.com/U2F/). 

## Bases

U2F is used to secure authentication. The user possess a secure key, that is uniquely identifiable. To use it, the key has to be paired with the service (**registration**), and then it must be physically activated (by touching a button on most of the cases) on each login (**sign**). 
 

### Process

The process is similar for registration and sign. First, the back-end generates a challenge. The frontend then gives the challenge to the U2F API. The users press the key, and the challenge is solved. Then the response is sent back to the server. 

![The process](https://developers.yubico.com/U2F/index__1.png)

### Involved components

* To communicate with a U2F device, the FE must communicate with the U2F extension. To do so, the module [U2F](github.com/ProtonMail/U2F) was created. 
* The API to retrieve the challenge (under the routes `/auth/info` and `/settings/2fa/u2f`) and to post the response (under the routes `/auth` and  `/settings/2fa/u2f`). Please refer to the API documentation. 

## The Registration Process 

The registration process stars on the page `/settings/security`, when the user clicks on the button `ADD A SECURITY KEY`. The modal has several steps

1. Give info about U2F
2. Retrieve a label for the new registration
3. Solve the challenge
4.
5. 
6. display the new codes

During the step 3 are made all the U2F related actions. This is done through the action `src/actions/settings/addU2FKey::addU2FKeyRegister`. Three steps are performed (1. first the U2F registration challenge, 2. send the challenge to the U2F API, 3. forward the response to the API). The state is updated during these steps, so that the modal view can be updated. The last step provides the new user settings, and the new recovery codes. 

## The Authentication process

The authentication process is more or less the same as authentication without U2F. 
First, the user is asked her username  and her password. Using this, the route `auth/info` is called. If U2F is enabled, the challenge will be computed, and given as a parameter in this route. 
If this parameter exists, the component `formU2FLogin` is mounted, which triggers the call to the U2F API. Then the response is included in the `auth` route.

The unlocking process for the scope is done in a modal. When the component `ScopeFormModal` is mounted, the route `auth.info` is called, using the already stored information. This is done through the action `scope.unscopeInitAction`. 
Then, if the U2F challenge is present, a button is provided: once clicked, the U2F API is called. Indeed, the user may have started to type her password when the response the `auth/info` route arrives, and it can be confusing to interupt her by asking her to press the U2F key (especially on Firefox, where a dropdown menu is opened in this case). 

 