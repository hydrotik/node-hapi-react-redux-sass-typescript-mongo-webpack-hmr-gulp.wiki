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
{ /* Listen for alerts using id */ }
<ReduxAlert id="customAlertId" />
```

# Optional: Custom styling and layout

# Optional: Fully custom render

# Reference

## Interfaces and types

_ReduxAlertType_
```javascript
export enum ReduxAlertType {
    None = 0,
    Info,
    Success,
    Warning,
    Error
}
```

_IReduxAlertState_
```javascript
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