# CM Service Templates

These yaml files are CM Service campaigns with a schedule manifest.
These files may be used as a target for a CM Service schedule that manages an external resource or used with the "import" function in the CM Service web GUI.

The production `template_drp_campaign.yaml` implements a complete stepwise processing of the weekly DRP campaign, in serial fashion with a sasquatch-enabled repo.

The development `template_drp_campaign_dev.yaml` implements the same DRP using a "user" collection and a highly parallelized graph shape without a sasquatch-enabled repo.

## Expressions
The schedule manifest for these campaigns expose a handful of `expressions` that are evaluated by CM Service at the time the campaign template is rendered as a working campaign.
These expressions are *Python* expressions, not scalar values; i.e., this means that string values must be quoted.
When an expression is a Python statement, it is evaluated in a sandbox environment and the return value used as a scalar value.

Any instance of `${{ ... }}` (a Jinja variable placeholder) in the campaign manifests are replaced by the evaluation of one of these expressions.

| Expression | Example | Purpose |
| --- | --- | --- |
| `sasquatch_timestamp` | `"'YYYYmmddT000000Z'"` | The application of a consistent timestamp for Sasquatch metrics, defined as midnight UTC on the day the campaign is rendered. |
| `weekly` | `"'w_20YY_WW'"` | The weekly release of the LSST stack as a quoted `'string'`. Used during stack setup in every step and in collection naming. |
| `ticket` | `"'DM-ZZZZZ'"` | The DM Jira ticket number related to the campaign. Used to define HIPS paths and collection naming. |

## Usage
This campaign is intended to be dereferenced by CM Service from a schedule object with an external resource uri that points to the campaign YAML file via its `raw` GitHub link.

Once installed, the schedule object is available for "one-shot" execution by a pilot on demand.
Using the `cm` commandline tool, a pilot may set the values for each expression in an override:

```
uv run cm schedules oneshot "<Name-or-UUID>" \
-e "sasquatch_timestamp='YYYYmmddT000000Z'" \
-e "weekly='w_2026_50'" \
-e "ticket='DM-9999'"
```

A schedule can be identified using the "list" command: `uv run cm schedules list`.

> [!NOTE]
> Refer to the [CM Service repository](https://github.com/lsst-dm/cm-service/tree/main/packages/cm-commandline) for details on using the `cm` commandline tool.
