---
summary: A Case Management framework error in OutSystems 11 (O11) occurs when ActivityActionId doesn't match an ActivityAction static entity.
tags:
  - Case Management framework
  - Debugging
  - Troubleshooting
locale: en-us
guid: a0fb5813-b21e-4867-9da4-d64b3eccd4cb
app_type: traditional web apps, mobile apps, reactive web apps
platform-version: o11
figma:
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - service studio
  - case management framework
coverage-type:
  - unblock
---

# OS-CMFR-GEN-00032

## Error message

`Unknown activity action. It must match one from ActivityAction.`

## Cause

While trying to execute the **Case_PerformActionActivity** action, the Case Management framework detected that the **ActivityActionId** input doesn't match any known activity action.

## Impact

The Case Management framework wasn't able to successfully execute the action.

## Recommended action

Verify if the value that is being passed as input to the Case Management framework action is correct and belongs to the **ActivityAction** static entity **CM_ProcessServices_BL** module. Use Service Studio's Debugger to check the input parameter's value at the time of execution.
