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

| Name          | Type       | Required | Description                                                                                                           |
|---------------|------------|----------|-----------------------------------------------------------------------------------------------------------------------|
| `title`       | `string`   | true     | Title of the modal                                                                                                    |
| `mustSucceed` | `boolean`  | false    | If the modal must succeed. If true, the only possibility to close the step the modal is to click on the submit button |
| `component`   | `Function` | true     | A function which returns a component.                                                                                 |

The component function takes one property parameter, and returns the component. The different properties are: 

| Name             | Type       | Description                                                                                                       |
|------------------|------------|-------------------------------------------------------------------------------------------------------------------|
| `onNextStep`     | `Function` | Triggers the next step. This is considered as a success.                                                          |
| `onPreviousStep` | `Function` | Triggers the previous step. This is not considered a success, therefore it will not succeed if cancel is forbidden (`onNextStep` to true or `forbidCancel` called. If first step, it closes the modal.                 |
| `onSkipStep`     | `Function` | Skips the current step, reusing the last action (back if the user arrives on the step using a back action).       |
| `onReset`        | `Function` | Resets the whole process. Accepts a message as a parameter, that will be given to the next initial step.          |
| `forbidCancel`   | `Function` | Prevents the user to click on previous or leave the modal. This is usefull to prevent cancelling after an action. |
| `message`        | `string`   | A message.                                                                                                        |


## Preventing the closure of the modal

The closure of the modal can be prevented using either the parameter `mustSucceed`, or ... 

In the case of a true value of `mustSucceed`, the closing procedure will be stopped whenever the user attempts to close the modal without clicking on the final success button. 