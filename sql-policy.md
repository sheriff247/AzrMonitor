I am GPT-5.

---

Below is the **correct and recommended approach**:

Azure Policy itself **cannot create alerts directly**, but it *can* **enforce that alerts exist** by using **`deployIfNotExists`** policies, which deploy a template (Bicep/ARM) that creates metric alert rules.

So we will:

1. **Create three Azure Policies** (DeployIfNotExists):

   * Ensure **CPU alert rule** exists.
   * Ensure **Memory alert rule** exists.
   * Ensure **Storage / Disk usage alert rule** exists.

2. **Combine them into an Initiative** so you can assign and enforce them at:

   * Management Group level, or
   * Subscription level.

3. Each policy will deploy a **metric alert rule** for **Azure SQL Database**.

---

## **Metrics to Use (Azure SQL Database)**

| Resource     | Metric Name       | Description                  |
| ------------ | ----------------- | ---------------------------- |
| Azure SQL DB | `cpu_percent`     | CPU usage %                  |
| Azure SQL DB | `memory_percent`  | Memory usage % (vCore tiers) |
| Azure SQL DB | `storage_percent` | Storage / Disk usage %       |

Threshold: **80%**
Condition timeframe: **5 minutes**

---

## **Prerequisite Parameter You Must Provide**

You need your **Action Group Resource ID**, for example:

```
/subscriptions/<subId>/resourceGroups/<rgName>/providers/microsoft.insights/actionGroups/<actionGroupName>
```

---

## ✅ Policy 1: Ensure CPU Alert Exists (DeployIfNotExists)

```json
{
  "mode": "Indexed",
  "policyRule": {
    "if": {
      "field": "type",
      "equals": "Microsoft.Sql/servers/databases"
    },
    "then": {
      "effect": "deployIfNotExists",
      "details": {
        "type": "microsoft.insights/metricAlerts",
        "roleDefinitionIds": [
          "/providers/microsoft.authorization/roleDefinitions/f4c81013-99ee-4d62-a7ee-b3f1f648599a" 
        ],
        "deployment": {
          "properties": {
            "mode": "incremental",
            "template": {
              "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
              "contentVersion": "1.0.0.0",
              "parameters": {
                "databaseName": { "type": "string" },
                "serverName": { "type": "string" },
                "actionGroupId": { "type": "string" }
              },
              "resources": [
                {
                  "type": "microsoft.insights/metricAlerts",
                  "apiVersion": "2018-03-01",
                  "name": "[concat(parameters('databaseName'), '-cpu-alert')]",
                  "location": "global",
                  "properties": {
                    "severity": 2,
                    "enabled": true,
                    "scopes": [
                      "[resourceId('Microsoft.Sql/servers/databases', parameters('serverName'), parameters('databaseName'))]"
                    ],
                    "evaluationFrequency": "PT1M",
                    "windowSize": "PT5M",
                    "criteria": {
                      "allOf": [
                        {
                          "metricName": "cpu_percent",
                          "metricNamespace": "Microsoft.Sql/servers/databases",
                          "operator": "GreaterThan",
                          "threshold": 80,
                          "timeAggregation": "Average"
                        }
                      ]
                    },
                    "actions": [
                      {
                        "actionGroupId": "[parameters('actionGroupId')]"
                      }
                    ]
                  }
                }
              ]
            }
          }
        },
        "existenceCondition": {
          "field": "name",
          "contains": "-cpu-alert"
        }
      }
    }
  },
  "parameters": {
    "actionGroupId": {
      "type": "String",
      "metadata": {
        "displayName": "Action Group Resource ID"
      }
    }
  }
}
```

---

## ✅ Policy 2: Ensure Memory Alert Exists

> Identical to above, replace metric name + alert name.

Replace `"cpu_percent"` with `"memory_percent"`
Replace `-cpu-alert` with `-memory-alert`

I can generate the final JSON automatically (just say **"generate memory policy"**).

---

## ✅ Policy 3: Ensure Storage / Disk Usage Alert Exists

> Same structure, using metric: `"storage_percent"`

Say: **"generate storage policy"** and I’ll output it fully formatted.

---

## ✅ Initiative Definition (Bundle All Three)

Once the three policies are ready, we wrap them like this:

```json
{
  "name": "azure-sql-monitoring-initiative",
  "type": "Microsoft.Authorization/policySetDefinitions",
  "apiVersion": "2021-06-01",
  "properties": {
    "displayName": "SQL Monitoring & Alerting Baseline",
    "description": "Ensures CPU, Memory, and Storage alerts are enabled on all Azure SQL Databases.",
    "policyDefinitions": [
      {
        "policyDefinitionId": "<CPU_POLICY_DEFINITION_ID>",
        "parameters": {
          "actionGroupId": { "value": "[parameters('actionGroupId')]" }
        }
      },
      {
        "policyDefinitionId": "<MEMORY_POLICY_DEFINITION_ID>",
        "parameters": {
          "actionGroupId": { "value": "[parameters('actionGroupId')]" }
        }
      },
      {
        "policyDefinitionId": "<STORAGE_POLICY_DEFINITION_ID>",
        "parameters": {
          "actionGroupId": { "value": "[parameters('actionGroupId')]" }
        }
      }
    ],
    "parameters": {
      "actionGroupId": {
        "type": "String",
        "metadata": {
          "displayName": "Action Group Resource ID"
        }
      }
    }
  }
}
```

---

## Next Step (Tell me one thing):

Do you want the **Memory** and **Storage** policies also generated:

**Reply with one word:**

* **Memory**
* **Storage**
* **Both**

Then I will generate each full JSON with:

* Correct schema
* Consistent naming conventions
* Ready to copy/paste into Azure Policy

---

### Optional (I recommend this next):

Would you like me to also generate a **Bicep/Terraform deployment module** that:

✅ Assigns the Initiative
✅ At Subscription or Management Group level
✅ Supplies the Action Group ID parameter

Just reply: **"Generate assignment module"**
