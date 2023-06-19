# DoD - for Rules

\* DoD (Definition of Done)

---
## Table of Contents
1. [Create Terraform script](#Create-Terraform-script)<br/>
2. [Create static rule](#Create-static-rule)<br/>
  2.1. [Reverse rules](#Reverse-rules)<br/>
3. [Write Python test](#Write-Python-test)<br/>
4. [:warning: Create a file with minimal permissions](#Create-a-file-with-minimal-permissions)<br/>
5. [:warning: Update ticket](#Update-ticket)<br/>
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

Rules name convention - see [here](Rules-name-convention.md)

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
  - name: ecc-aws-080-bucket_policy_allows_https_requests
    resource: aws.s3-light
    description: |
      S3 Bucket Policy allows HTTP requests
    filters:
      ...
```
</details>
<br/>

**Check that rule works.** Deploy <span style="color: green;">green</span> and <span style="color: red;">red</span> terraform infrastructure and run a rule.

### Reverse rules

Choose your cloud to read:

<details>
<summary>AWS</summary>
<br/>

From time to time, we come across rules that do not require to return all resources that violate a rule, but return an AWS account that does not have **at least ONE resource** that satisfies all conditions in a rule.  
These rules have _**resource**_ set to _**aws.account**_ and return 0 accounts for green infrastructure and a maximum of 1 for the red one. We use custom filters for this purpose.

An example of such rule is:

In this example, rule checks that at least ONE RDS Event subscription matches all checks, otherwise it returns 1 resource - an ID of an AWS account that doesn't have RDS event notifications subscription configured for database parameter group events.
```bash
policies:
  - name: ecc-aws-303-rds_database_parameter_group_events_notification_exists
    resource: aws.account
    description: |
      RDS event notifications subscription is not configured for database parameter group events
    filters:
      - type: rds-sns-subscription-filter
        check_in: rds
        key: SourceType=='db-parameter-group' && SourceIdsList==null && ( EventCategoriesList==null || EventCategoriesList.contains(@, 'configuration change')==\`true\`) && Enabled==\`true\`
        value: true
        op: eq
```
</details>
  
<details>
<summary>GCP</summary>
<br/>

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
</details>
  
<details>
<summary>Azure</summary>
<br/>

From time to time, we come across rules that do not require to return all resources that violate a rule, but return an Azure Subscription that does not have at least ONE resource that satisfies all conditions in a rule.  
These rules have _**resource**_ set to _**azure****_._subscription**_ and return 0 projects for green infrastructure and a maximum of 1 for the red one. We use custom filters for this purpose.

An example of such rule is:

In this example, rule returns subscription where Activity Log Alert with appropriate scope not configured
```bash
policies:
  - name: ecc-azure-039-cis_log_create_policy
    description: |
      Subscription where Activity Log Alert does not exsist for Create Policy Assignment
    resource: azure.subscription
    filters:
      - or:
          - type: activity-log-alert
            key: length(alerts[?location == 'Global' && condition.all_of[?(field == 'operationName' && equals == 'Microsoft.Authorization/policyAssignments/write' && containsAny == \`null\` )] && enabled == \`true\` && actions.action_groups[?contains(keys(@), 'action_group_id')]])
            value: 0
          - and:
              - type: activity-log-alert
                key: length(alerts[?location == 'Global' && condition.all_of[?(field == 'operationName' && equals == 'Microsoft.Authorization/policyAssignments/write' && containsAny == \`null\` )] && enabled == \`true\` && actions.action_groups[?contains(keys(@), 'action_group_id')]])
                value: 1
                op: gte
              - not:
                  - type: activity-log-alert
                    key: alerts[].scopes[]
                    value: ^\\/[a-z]{13}\\/[a-z0-9A-Z]{8}\\-[a-z0-9A-Z]{4}\\-[a-z0-9A-Z]{4}\\-[a-z0-9A-Z]{4}\\-[a-z0-9A-Z]{12}$
                    op: regex
```
</details>
  
## Write Python test

For AWS and GCP follow this guide - [Python unit tests (GCP and AWS)](Python-unit-tests.md)
<!-- [Not implemented yet] For Azure follow this guide - [Python tests (Azure)](#) -->

## Create a file with minimal permissions 

Create a file with minimal permissions for running the rule.

**AWS** – Update [iam/All-permissions.json](#) file, make sure there are no duplicates

**Azure** – Update [custom RBAC files](#) if they do not contain required [provider operations](https://docs.microsoft.com/en-us/azure/role-based-access-control/resource-provider-operations)

**GCP** – Update the terraform [iam_least_privilege files](#), if the minimum permissions for a new rule are absent in the terraform

## Update ticket

1. Add a comment to [ticket](#) in the following format:

Static:  <Git link to the static rule>
Terraform: <Git link to terraform folder>
Tests: <Git link to Python tests folder>

2\. Attach at least 4 screenshots in total:

*   from the shell/IDE terminal - a proof that the Custodian rule worked and python test was passed;
*   screenshot of <span style="color: green;">green</span> and <span style="color: red;">red</span> resources in a cloud provider console where the parameter that is checked in a rule can be seen.

3\. Move it to "In Review".
