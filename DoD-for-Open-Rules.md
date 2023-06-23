\* DoD (Definition of Done)

---
## Table of Contents
1. [Create Terraform script](#Create-Terraform-script)  
2. [Create static rule](#Create-static-rule)  
  2.1. [Reverse rules](#Reverse-rules)  
3. [Write Python test](#Write-Python-test)  
4. [Create a file with minimal permissions](#Create-a-file-with-minimal-permissions)  
---


## Create Terraform script

In order to test the rules, we create two infrastructures using Terraform – **<span style="color: red;">red</span>** and **<span style="color: green;">green</span>**.
The **<span style="color: green;">green</span>** one is used to check that rule returns **0 resources**, when there are no resources that violate the rule. There can be **several green infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  
The **<span style="color: red;">red</span>** one is used to check that rule returns **1 resource**, when there is a resource that violates the rule. There can be **several red infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  

These terraform scripts must be written in accordance with this guide – [Terraform - Guide](Terraform-Guide.md).
You should add comments to scripts if some steps must be done manually, or if you think these comments can help others to run terraform infrastructure successfully as it was designed. 

> :warning: Warning
    Before applying terraform, you must **check the** **cost** of resources that you are creating.  
    Use the **cheapest configuration** for resources that you create and do not forget to **shut them down** when you no longer need them.  
    Sometimes they can be expensive and you should work quickly to avoid spending a lot of money. In this case, it's better to prepare a rule and test file in advance.

## Create static rule

Rules name convention - see [here](https://github.com/epam/ecc-gcp-rulepack/wiki/Rules-name-convention)

A policy should have the following format:

```yaml
policies:
  - name: ecc-[cloud]-[id]-[rule_name]
    resource: [cloud].[resource_name]
    description: |
      [Policy description in case a resource(-s) found] 
    filters:
      ...
```
<details>
<summary>Click here to expand an example...</summary>
<br/>

```yaml  
policies:
  - name: ecc-gcp-006-serviceaccount_key_rotation_90_days
    description: |
      User-managed/external keys for service accounts are not rotated every 90 days
    resource: gcp.service-account-key
    filters:
      ...
```
</details>
<br/>

**Check that rule works.** Deploy <span style="color: green;">green</span> and <span style="color: red;">red</span> terraform infrastructure and run a rule.

### Reverse rules

From time to time, we come across rules that do not require to return all resources that violate a rule, but return an GCP project that does not have at least ONE resource that satisfies all conditions in a rule.  
These rules have _**resource**_ set to _**gcp.project**_ and return 0 projects for green infrastructure and a maximum of 1 for the red one. We use custom filters for this purpose.

An example of such rule is:

In this example, rule checks that there is at least ONE Log metric filter and alerts for Audit Configuration Changes, otherwise it returns 1 resource - an ID of an GCP project that doesn't have Log metric filter and alerts for Audit Configuration Changes.

```bash
policies:
  - name: ecc-gcp-018-log_metric_for_audit_configurations
    description: |
      The project does not have Log metric filter and alerts for Audit Configuration Changes
    resource: gcp.project
    filters:
      - not:
          - type: logging-metrics-filter
            key: filter
            op: eq
            value: "protoPayload.methodName=\\"SetIamPolicy\\" AND protoPayload.serviceData.policyDelta.auditConfigDeltas:\*"
```
  
## Write Python test

Follow this guide - [Python unit tests](https://github.com/epam/ecc-gcp-rulepack/wiki/Python-unit-tests)

## Create a file with minimal permissions

Update the terraform [iam_least_privilege files](https://github.com/epam/ecc-gcp-rulepack/iam/), if the minimum permissions for a new rule are absent in the terraform