# ConfirmModal

ConfirmModal is dedicated into asking confirmation for an action to the user. It handles the scope management. 

## Properties: 

| name           | default value | description                                           |
|----------------|---------------|-------------------------------------------------------|
| `children`     | [required]    |                                                       |
| `title`        | [required]    | The title of the modal                                |
| `isOpen`       | [required]    | If the modal is open                                  |
| `onConfirm`    | [required]    | An action called after the user clicks on confirm.    |
| `onAfterClose` | [required]    | Called once the modal can be closed                   |
| `scope`        | `undefined`   | The scope to use. If none provided, no check is done. |
| `onCancel`     | `undefined`   | Called if the user cancels.                           |
| `cancelText`   | `Cancel`      | The text on the cancel button                         |
| `confirmText`  | `Confirm`     | The text on the confirm button                        |