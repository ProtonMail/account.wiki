# ScopeModal

`ScopeModal` is a stepped modal, that is supposed to be included into another step modal. It will ask the user credentials, and save them in the global store under the key `store`. The store can be cleaned after the modal is closed using the provided `beforeDismiss` function. 

## Usage

The module exports two functions: 

* `steps(scope: string): Component[]` provides the steps to display in the modal. The parameter `scope` defines which scope the modal should target. For now, only the `password` scope is supported, but it should be easy to improve the component to support other scopes.  If an unsupported scope is used, or if the credentials are already stored, the component is skipped. 

_Example:_ 

In this example, we want to give a brief description, then ask for the scope, then requires other information. 

```jsx
export const steps = [
    {
        title: 'Description'
        component: ({ onNextStep, onPreviousStep, onReset }) => (<Description
            onSubmit={onNextStep}
            onCancel={onPreviousStep}
            onReset={onReset}
        />)
    },
    ...ScopeModal('password'),
    {
        title: 'Other informations...',
        mustSucceed: true,
        component: ({ onNextStep, onPreviousStep }) => (<Other
            onSubmit={onNextStep}
            onCancel={onPreviousStep}
        />)
    }
];
```

* `beforeDismiss` resets the store (and erases the password and the 2FA credentials from the memory). It should be called when the main stepped modal closes: its `beforeDismiss` is a good option. 

  

## Store

The credentials are stored in the unistore state. Two field can be used: 

* `scope.creds` are the credentials. The keys are using camelCase. 
* `scope.response` is the response of the `auth/info` route. It must be given to frontend commons as well, to avoid triggering another call to this route. 


