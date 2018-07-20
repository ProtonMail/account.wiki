# Modal

The modal component (in `src/components/ui/modal`) is a wrapper for [ReactModal](http://reactcommunity.org/react-modal/). 

## the index component



The index component can be used as such to create a modal. It has the following properties: 

### properties

| Name             | Type               | Required              | Description                         |
|------------------|--------------------|-----------------------|-------------------------------------|
| `isOpen`         | `boolean`          | false, default=false  | Whether the modal is open or not    |
| `title`          | `string`           | true                  | Title of the modal                  |
| `children`       | `preact.Component` | true                  | The content of the modal            |
| `onRequestClose` | `Function`         | false                 | called when the close request is sent. |
| `onAfterOpen`    | `Function`         | false                 | called after the modal is opened    |
| `contentLabel`   | `string`           | false, default: title | The content label for accessibility |

As for ReactModal, this component does not handle the open status, but requires a props instead. To open the modal, the `isOpen` property should be set to true. To close the modal, this property is usually changed in the `onRequestClose` handler. 

## Helper components
The module exposes the three components `Content`, `Footer` and `Wrapper` that can be used to have unified styles. Wrapper is supposed to contain the component `Content`, where the content goes, and `Footer`, where the footers go. 

### `Wrapper` 
The wrapper is a Form, and therefore accepts the following components: 

| Name       | Type               | Required | Description                    |
|------------|--------------------|----------|--------------------------------|
| `children` | `preact.Component` | true     | The content                    |
| `onSubmit` | `Function`         | false    | handler for the onSubmit event |
| `onReset`  | `Function`         | false    | handler for the onReset event   |

Therefore, buttons with submit or reset events can be placed inside the wrapper (for example in the footer), and will trigger the associated handler. 

`Content` and `Footer` only defines styling features. Content is an horizontal flexbox, and footer is a vertical flexbox. 

## Example: 
```js 
import { h, Component } from 'preact';
import Modal, { Wrapper, Content, Footer } from './src/components/ui/Modal';

export default class Example extends Component {
    onSuccess() {
        console.log('Success');
        this.setState({ isOpen: false });

    }

    onFailure() {
        console.log('Failure');
        this.setState({ isOpen: false });

    }

    render() {
        return (<div>
            <button onClick={() => this.setState({ isOpen: true })}>
                Open modal {this.state.isOpen}
            </button>
            <Modal
                isOpen={this.state.isOpen}
                title="Lorem Ipsum"
                contentLabel="Example Lorem Ipsum"
                onAfterOpen={() => console.log('The modal just opened')}
                onRequestClose={() => this.setState({ isOpen: false })}
            >
                <Wrapper
                    onSubmit={(e) => {
                        e.preventDefault();
                        this.onSuccess();
                    }}
                    onReset={(e) => {
                        e.preventDefault();
                        this.onFailure();
                    }}>
                    <Content>
                        <p>
                            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla faucibus felis nec tortor
                            mollis, non molestie quam molestie. Pellentesque habitant morbi tristique senectus et netus
                            et malesuada fames ac turpis egestas. Sed nisi arcu, consequat et massa sit amet, ultricies
                            sagittis nunc. Donec sit amet consequat ex. Ut dui nibh, ultricies non volutpat eu, rhoncus
                            id sem. Nulla tempus justo faucibus convallis condimentum. Cras nunc orci, porttitor eu
                            nulla a,imperdiet tincidunt diam.
                        </p>
                    </Content>
                    <Footer>
                        <button type="reset" value="Reset">
                            Back
                        </button>
                        <button type="submit" value="Submit">
                            Next
                        </button>
                    </Footer>
                </Wrapper>
            </Modal>
        </div>);
    }
}
```
