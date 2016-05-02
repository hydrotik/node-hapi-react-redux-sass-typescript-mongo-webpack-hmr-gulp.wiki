# Basic Usage

## In your actions
```javascript
import {ReduxAlertType} from 'ReduxAlert'


// Inside your action creator...
function myActionCreator() {

dispatch(someOtherAction());

// Now dispatch the alert action...
dispatch({
  type: REDUXALERT_DISPLAY,
  id: "customAlertId",
  options: {
    alertType: ReduxAlertType.Info
    messageText: "My Message"
  }
});

}
```

## Rendering in your JSX/TSX component
```jsx
import {ReduxAlert} from 'ReduxAlert';

/*
Further down in the component's render method...
*/

{ /* Listen for alerts using id */ }
<ReduxAlert id="customAlertId" />
```

# Optional: Custom styling and layout
```jsx
import {ReduxAlert, MessageText} from 'ReduxAlert';

/*
Further down in the component's render method...
*/

{ /* Make message text bolder */ }
<ReduxAlert id="customAlertId">
  <strong><MessageText /></strong>
</ReduxAlert>
```
# Optional: Fully custom render
## _TODO_

# Reference
## Interfaces and types

_ReduxAlertType_
```typescript
export enum ReduxAlertType {
    None = 0,
    Info,
    Success,
    Warning,
    Error
}
```

_IReduxAlertState_
```typescript
export interface IReduxAlertState {
    visible: boolean
    options?: {
        alertType?: ReduxAlertType,
        messageText?: string,
        custom?: any
    }
}
```
## Actions
`REDUXALERT_DISPLAY`

`REDUXALERT_DISMISS`

## Action structure
```javascript
{
  type: REDUXALERT_DISPLAY,
  id: "customAlertId",
  options: {
    alertType: ReduxAlertType.Info
    messageText: "My Message",
    custom: undefined
  }
}
```