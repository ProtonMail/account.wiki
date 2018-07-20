# SteppedModal

A modal has often several steps. To facilitate this usage, the `SteppedModal` component is provided. 

## Component usage

The `SteppedModal` component uses the [Modal](Modal) component. Some properties are shared with it. 

| Name             | Type                         | Required | Description                                                                                                                                     |
|------------------|------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `steps`          | `Object[]`                   | true     | The different steps to be proceeded.                                                                                                            |
| `mustSucceed`    | `boolean`                    | false    | If the whole process must succeed. If true, the only possibility to close the modal is to click on the final submit button                      |
| `onRequestClose` | `Function`                   | true     | Called once the modal can be closed. Similar to `Modal.onRequestClose`.                                                                         |
| `onAfterOpen`    | `Function`                   | false    | Called after the modal is opened                                                                                                                |
| `isOpen`         | `boolean`                    | false    | If the SteppedModal should be open (see Modal documentation)                                                                                           |
| `beforeDismiss`  | `Function (success) => void` | false    | Called either when the `SteppedModal` is closed or when it is reset. The method has one parameter, true if the modal is closed after a success. |

The parameter `mustSucceed` can be used to prevent the closure of the modal without clicking the final submit button. See bellow for more information.  

The function `beforeDismiss` can be used to reset a state. It is called before `onRequestClose`, or when the modal is reset (after a scope failure for example). 

The step management is more complex: 

## The `step` object

The `SteppedModal` component displays successively every steps given as a parameter. A list of object with the following format is expected: 




## Preventing the closure of the modal

The closure of the modal can be prevented using either the parameter `mustSucceed`, or ... 

In the case of a true value of `mustSucceed`, the closing procedure will be stopped whenever the user attempts to close the modal without clicking on the final success button. 