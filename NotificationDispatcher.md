#Notification dispatcher

`src/helpers/notification.js`

The notification dispatcher is a module that can be used to dispatch a new notification. It uses the frontend-commons `appDispatcher` module. 

Three functions are provided: 

* `success(message: String [, Object opt = {}])`
* `info(message: String [, Object opt = {}])`
* `error(Error e)` 

They will dispatch a notification of type `success`, `info` or `error`. In case of an error, the error must be given directly, the message being computed from it directly. 