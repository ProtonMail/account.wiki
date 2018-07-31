# SteppedModal

A modal has often several steps. To facilitate this usage, the `SteppedModal` component is provided. 

## Component usage

The `SteppedModal` component uses the [Modal](Modal) component. Some properties are shared with it. 

| Name             | Type                         | Required | Description                                                                                                                                     |
|------------------|------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `steps`          | `Object[]`                   | true     | The different steps to be proceeded.                                                                                                            |
| `onRequestClose` | `Function`                   | true     | Called once the modal can be closed. Similar to `Modal.onRequestClose`.                                                                         |
| `onAfterOpen`    | `Function`                   | false    | Called after the modal is opened                                                                                                                |
| `isOpen`         | `boolean`                    | false    | If the SteppedModal should be open (see Modal documentation)                                                                                           |
| `beforeDismiss`  | `Function (success, reset) => void` | false    | Called either when the `SteppedModal` is closed or when it is reset. The method has two parameter, the first is true if the modal is closed after a success, the second is true if the modal is being resetting. |

The function `beforeDismiss` can be used to reset a state. It is called before `onRequestClose`, or when the modal is reset (after a scope failure for example). 

The steps is a list of objects, that has the following format. 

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
| `onPreviousStep` | `Function` | Triggers the previous step. If first step, it closes the modal, if the modal can be closed (see `forbidClosure` or `mustSucceed`).                 |
| `onSkipStep`     | `Function` | Skips the current step, reusing the last action (back if the user arrives on the step using a back action).       |
| `onReset`        | `Function` | Resets the whole process. Accepts a message as a parameter, that will be given to the next initial step.          |
| `forbidClosure`   | `Function` | Prevents the user to leave the modal. This is useful to prevent closure after a specific action. |
| `message`        | `string`   | A message, forwarded by another step.                                                                                                        |



## Preventing the closure of the modal

The closure of the modal can be prevented using either the field `mustSucceed`, or by calling the function `forbidClosure`.  It does not prevent navigating to the previous step, this can be done by disabling the previous button. The closing procedure will be stopped whenever the user attempts to close the modal without clicking on the final success button. 

* `mustSucceed`: the step's field can be used to prevent the modal to close during an entire step.
* `forbidClosure`: the function, given as a parameter of the `component` function, can be called to prevent the closure. After it is called, it will no longer be possible to close the modal until another step is triggered. 

## Predefined modals: 

Some modal are predefined, and can be easily reused: 

* [ScopeModal](ScopeModal) defines a step modal that retrieve the scope information from the user (password and 2FA). The information is stored in the global store, under the key `scope`.   
* [ConfirmModal](ConfirmModal) is a modal can be used to require confirmation before an action.  

## Example: 

For a complete example, please refer to the `AddU2FKeyModal`. Here is a simplified version. 

* The SteppedModal component is mounted:  

```jsx
import { beforeDismiss , steps } from './Example';
class App extends Component: {

    closeModal() { ... // see Modal example }

    renderModal() {
        return (<SteppedModal
            isOpen={!!this.state.modalOpen}
            onRequestClose={() => this.closeModal()}
            steps={steps}
            beforeDismiss={beforeDismiss}
        />);
    }

    render() {
        return (<div>
                   {this.renderModal()}
                   <button onClick={() => this.setState({modalOpen: true})}>Open</button>
               </div>);
    }
}
```

The `beforeDismiss` handler and the steps are defined in the `Example` folder.

* `Example/index.js`: 

```jsx
import Description from './';

export const steps = [
    {
        title: 'description',
        component: ({ onNextStep, onPreviousStep, onSkipStep, message }) => (<Description 
                    onCancel={onPreviousStep}
                    skip={onSkipStep}
                    message={message}/>)
    }
// , ... other steps
];

export const beforeDismiss = () => { console.log("before dismiss"); }
```

Finally, `Description`'s content is a regular modal content, that follows the `Modal` conventions. 

```jsx
import { Content as ModalContent, Footer as ModalFooter, Wrapper as ModalWrapper } from '.../ui/Modal';

export default ({ onSubmit, onCancel, message }) => (
    <ModalWrapper
        onSubmit={( e ) => {
            e.preventDefault();
            onSubmit();
        }}
        onReset={( e ) => {
            e.preventDefault();
            onCancel();
        }}
    >
        {message ? (<ModalContent>
                <div>{message}</div>
            </ModalContent>) :
            (<ModalContent>
                <p>Some very interesting description. </p>
            </ModalContent>)}
        <ModalFooter>
            <button type="reset" value="Reset">
                Back
            </button>
            <button type="submit" value="Submit">
                Next
            </button>
        </ModalFooter>
    </ModalWrapper>
);
``` 