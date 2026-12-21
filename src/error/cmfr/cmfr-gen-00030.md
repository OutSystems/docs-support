---
summary: OutSystems 11 (O11) Case Management framework rule output types, including RuleTypeId and Rule_CreateOrUpdate fixes.
tags:
  - Case Management framework
  - Troubleshooting
locale: en-us
guid: 2229f515-fe18-40a9-a982-092610638934
app_type: traditional web apps, mobile apps, reactive web apps
platform-version: o11
figma:
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - case management framework
coverage-type:
  - unblock
---

# OS-CMFR-GEN-00030

## Error message

`The expected rule output type does not match this rule type.`

## Cause

While trying to execute a rule, the Case Management framework detected that the rule output type passed as input doesn't match the output type that's configured.

## Impact

The Case Management framework wasn't able to successfully execute the action.

## Recommended action

Make sure that the **RuleTypeId** input value matches the configured rule type. Use the **Rule_CreateOrUpdate** action from the **CaseConfigurations_API** module if you need to change the type.
