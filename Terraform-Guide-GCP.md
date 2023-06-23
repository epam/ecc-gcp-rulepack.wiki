Terraform is an IaC tool used to create and change your virtual infrastructure. Custodian team uses Terraform for testing policies. Creation of a Terraform code will require you to follow the procedure and general rules introduced below.

---

## Table of Contents
1. [Pre-requisites](#Pre-requisites)  
    1.1. [Create folders](#Create-folders)  
    1.2 [Green/Red folder structure](#Green/Red-folder-structure)  
2. [Rules for Terraform code creation](#Rules-for-Terraform-code-creation)  
  2.1. [Split terraform resources by service into separate files](#Split-terraform-resources-by-service-into-separate-files)  
  2.2. [Content of "provider.tf" file](#Content-of-"provider.tf"-file)  
  2.3. [Content of "variables.tf" file](#Content-of-"variables.tf"-file)  
  2.4. [Content of "terraform.tfvars" file](#Content-of-"terraform.tfvars"-file)  
  2.5. [A "resource" block name](#A-"resource"-block-name)  
  2.6. [Value of the argument "Name"](#Value-of-the-argument-"Name")  
  2.7. [Labels](#Labels)  
  2.8. [Instances Images](#Instances-Images)  
  2.9. [Random password generation](#Random-password-generation)  
3. [Terraform language style conventions](#Terraform-language-style-conventions)  
4. [Terraform basic tutorials](#Terraform-basic-tutorials)

---

## Pre-requisites

### Create folders

Before you start writing a code, you need to create the necessary folders.

Perform the following steps:

1\. In the local branch, in the folder "**terraform**", create a general folder with the name of the policy, e.g., `"ecc-gcp-000-example_policy"`.

2\. In this folder, create three other folders:

*   Folder with <span style="color: green;">"green"</span> infrastructure – name: `"green"`
*   Folder with <span style="color: red;">"red"</span> infrastructure – name: `“red”`

This should look something like this (_GCP example_):

![image](images/gcp_example.png)

> :information_source: **Note**: 
> In some cases, <span style="color: red;">red</span> or <span style="color: green;">green</span> infrastructure building is not possible. 

###  Green/Red folder structure

Green and red infrastructure folders have the same structure:

*   Resources that will be created;
*   Default variables;
*   Terraform vars (terraform.tfvars);
*   Provider configuration for connecting with GCP account.

For example:

![image](images/green_red_folder.png)


## Rules for Terraform code creation


### Split terraform resources by service into separate files  

If you have a script with multiple resources, it is recommended to create separate files for the main of them.  
For example, it will be easier for understanding to have separate files containing information about the compute (_compute_image.tf_), kms configuration (_kms.tf_), etc.

![image](images/separate_files_gcp.png)

### Content of "provider.tf" file
    
```terraform
provider "google" {
  project = var.project
  region  = var.region
}
```

### Content of "variables.tf" file  
    
```terraform
variable "project" {
  type = string
}

variable "region" {
  type = string
}
```

### Content of "terraform.tfvars" file  

```terraform
project = "project_id"
region  = "us-central1"
```

> :information_source: **Note**: 
> All regions and locations are used as an example and can be changed depending on your case.

### A "resource" block name

The "resource" block name should be assigned according to the recommendations below:

*   If the resource module creates a **single resource** of a specific service, the resource name should be `this` :

```terraform
resource "google_compute_managed_ssl_certificate" "this" {
  # ... remaining arguments omitted
}
```

*   If you have **multiple resources** of a specific service, then more descriptive names should be assigned: `private`, `public`, or `main` :

```terraform
resource "google_compute_network" "public" {
  # ... remaining arguments omitted
}
```

*   If you have **multiple resources but with the same or similar configurations**, their functionality should be described in a comment before the resource name. You can also name them `bucket1`, `bucket2`:

```terraform
# resource description
resource "google_project_iam_custom_role" "role1" {
  # ... remaining arguments omitted
}
```

### Value of the argument "Name"

Value of the argument "Name" must include:

*   Rule ID;
*   Resource description;
*   Infrastructure identification: `"green"` or `"red"`.

For example:

```terraform
resource "google_storage_bucket" "this" {
  name          = "002_bucket_green"
  location      = "us-central1"
}
```

In some cases, a "name" cannot include a symbol `"_"` or be started with numbers and should look as follows:

```terraform
resource "resource" "this" {
  bucket = "resource-000-green"
}

resource "resource" "this" {
  name = "000resourcegreen"
   # ... remaining arguments omitted
}
```

### Labels

Labels should contain the **rule name** and **compliance status** - <span style="color: red;">"red"</span> or <span style="color: green;">"green"</span> :

```terraform
resource "resource" "this" {
  name = "000_resource_green"

  # ... remaining arguments omitted

  labels = {
   CustodiaRule     = "ecc-gcp-000-example_policy"
   Description      = "..."
   ComplianceStatus = "Green"
  }
}
```
  

> :information_source: **Note**: 
> The line containing description is optional 

**Labels**, as well as meta-arguments "**depends_on**" and "**lifecycle**", should be separated by a single empty line:

```terraform
resource "resource" "this" {
  name = "000_resource_green"

  # ... remaining arguments omitted

  labels = {
   CustodianRule    = "ecc-gcp-000-example_policy"
   Description      = "..."
   ComplianceStatus = "Green"
  }

 depends_on = {
      ...
  }

  lifecycle = {
      ...
  }
}
```

### Instances Images

Instances Images should be specified as follows:

```terraform
data "google_compute_image" "this" {
  family = "debian-10"
  project = "debian-cloud"
}

resource "google_compute_instance" "this" {
  # ... 

  boot_disk { 
    initialize_params {
      image = data.google_compute_image.this.self_link
    }
  }
}
```

### Random password generation

All passwords (IDs where possible) should be randomly generated:

```terraform
resource "random_password" "this" {
  length           = 12
  special          = true
  number           = true
  override_special = "!#$%\*()-_=+[]{}:?"
}

resource "google_sql_database_instance" "this" {
  # ... remaining arguments omitted

  name                = "db-184-green"
  root_password       = random_password.this.result
}

```

## Terraform language style conventions

The `terraform fmt` command is used to rewrite Terraform configuration files to a canonical format and style. This command applies a subset of [Terraform language style conventions](https://www.terraform.io/docs/language/syntax/style.html), along with other minor adjustments for readability.

The canonical format may change in minor ways between Terraform versions, so after upgrading Terraform, it is recommended to proactively run `terraform fmt` on modules.

## Terraform basic tutorials

*   **[https://learn.hashicorp.com/terraform](https://learn.hashicorp.com/terraform)**
*   **[https://cloud.google.com/docs/terraform](https://cloud.google.com/docs/terraform)**
*   **[https://docs.microsoft.com/en-us/azure/developer/terraform/overview](https://docs.microsoft.com/en-us/azure/developer/terraform/overview)**