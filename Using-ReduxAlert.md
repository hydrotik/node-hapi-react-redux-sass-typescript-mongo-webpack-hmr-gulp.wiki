# Basic Usage
## Types/imports
`REDUXALERT_DISPLAY`

`REDUXALERT_DISMISS`

`ReduxAlertType`

`IReduxAlertState`

`ReduxAlert`

`MessageText`

`Custom`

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

## Rendering
`<ReduxAlert id="customAlertId" />`

# Optional: Custom styling and layout

# Optional: Fully custom render

