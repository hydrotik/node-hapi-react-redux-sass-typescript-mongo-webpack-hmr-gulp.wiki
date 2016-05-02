# Basic Usage


## Rendering
`<ReduxAlert id="customAlertId" />`

# Optional: Custom styling and layout

# Optional: Fully custom render

# Reference

## Interfaces and types

_ReduxAlertType_
```
export enum ReduxAlertType {
    None = 0,
    Info,
    Success,
    Warning,
    Error
}
```

_IReduxAlertState_
```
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
```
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