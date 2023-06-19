# How to use GCP

This page describes how to install and use **Cloud Custodian** for **GCP**.  

Cloud Custodian can be used in one of the two ways:

- from Google Cloud Shell
- locally

Preparation for Cloud Custodian installation and use will differ depending on the way you choose. The procedure is shown in a step-by-step instruction below. 

---

## Table of Contents
1. [Pre-requisites](#Pre-requisites)<br/>
  1.1. [Steps to be done to run Cloud Custodian from Google Cloud Shell](#Steps-to-be-done-to-run-Cloud-Custodian-from-Google-Cloud-Shell)<br/>
  1.2. [Steps to be done to run Cloud Custodian locally](#Steps-to-be-done-to-run-Cloud-Custodian-locally)<br/>
    1.2.1. [Install Python 3](#Install-Python-3)<br/>
    1.2.2. [Create a service account and generate a service account key](#Create-a-service-account-and-generate-a-service-account-key)<br/>
    1.2.3. [Export Project ID](#Export-Project-ID)<br/>
2. [Install Cloud Custodian](#Install-Cloud-Custodian)<br/>
3. [Scan a project](#Scan-a-project)<br/>
  3.1. [Explore Cloud Custodian](#Explore-Cloud-Custodian)<br/>
  3.2. [Run a policy](#Run-a-policy)<br/>
4. [Useful links](#Useful-links)<br/>

---

## Pre-requisites

> :information_source: **Note** <br/>
>    You need to have the following permissions for the project:
>
>    - Project Viewer permission 
>    - Storage Object Viewer permission
>    - Security Reviewer permission
>
>    These permissions will allow you to interact with Cloud Custodian's unique resources.
>
>    <details>
>      <summary>Click here to expand the list of resources</summary>
>
>        The current version of Custodian:
>
>        Global:
>
>        IAM:
>        - gcp.project-role - iam service v1 projects.roles
>        - gcp.service-account - iam service v1 projects.serviceAccounts
>        - gcp.service-account-key - iam service v1 projects.serviceAccounts.keys
>        - gcp.service-account-key-user - iam service v1 projects.serviceAccounts.keys
>        - gcp.iam-role - iam service v1 roles
>        SQL:
>        - gcp.sql-ssl-cert - sqladmin service v1beta4 sslCerts
>        Spanner:
>        - gcp.spanner-instance - spanner service v1 projects.instances
>        - gcp.spanner-database-instance - spanner service v1 projects.instances.databases
>        Source:
>        - gcp.sourcerepo - sourcerepo service v1 projects.repos
>        Service:
>        - gcp.service - servicemanagement service v1 services
>        Resource manager:
>        - gcp.organization - cloudresourcemanager service v1 organizations
>        - gcp.folder - cloudresourcemanager service v2 folders
>        - gcp.project - cloudresourcemanager service v1 projects
>        - gcp.project-iam-policy-bindings - cloudresourcemanager service v1 projects
>        - gcp.project-iam-policy-bindings-by-members - cloudresourcemanager service v1 projects
>        - gcp.audit-config - cloudresourcemanager service v1 projects
>        - gcp.web-security-scanner - websecurityscanner service v1beta projects.scanConfigs
>        Pubsub:
>        - gcp.pubsub-topic - pubsub service v1 projects.topics
>        - gcp.pubsub-subscription - pubsub service v1 projects.subscriptions
>        - gcp.pubsub-snapshot - pubsub service v1 projects.snapshots
>        Network:
>        - gcp.vpc - compute service v1 networks
>        - gcp.firewall - compute service v1 firewalls
>        - gcp.route - compute service v1 routes
>        Logging:
>        - gcp.log-project-sink - logging service v2 projects.sinks
>        - gcp.bucket-access-control-list - storage service v1 bucketAccessControls
>        - gcp.log-project-metric - logging service v2 projects.metrics
>        - gcp.log-exclusion - logging service v2 exclusions
>        - gcp.logging-alert-policy - monitoring service v3 projects.alertPolicies
>        - gcp.logging-metrics - logging service v2 projects.metric
>        - gcp.logging-sink - logging service v2 projects.sinks
>        Loadbalancer:
>        - gcp.loadbalancer-target-tcp-proxy - compute service v1 targetTcpProxies
>        - gcp.loadbalancer-target-ssl-proxy - compute service v1 targetSslProxies
>        - gcp.loadbalancer-ssl-policy - compute service v1 sslPolicies
>        - gcp.loadbalancer-backend-bucket - compute service v1 backendBuckets
>        - gcp.loadbalancer-https-health-check - compute service v1 httpsHealthChecks
>        - gcp.loadbalancer-http-health-check - compute service v1 httpHealthChecks
>        - gcp.loadbalancer-target-https-proxy-ssl-policy - compute service v1 sslPolicies
>        - gcp.loadbalancer-backend-frontend-ssl - compute service v1 sslPolicies
>        KMS:
>        - gcp.kms-keyring - cloudkms service v1 projects.locations.keyRings
>        - gcp.kms-cryptokey - cloudkms service v1 projects.locations.keyRings.cryptoKeys
>        - gcp.kms-cryptokey-version - cloudkms service v1 projects.locations.keyRings.cryptoKeys.       cryptoKeyVersions
>        - gcp.kms-keyring-iam-policy-bindings - cloudkms service v1 projects.locations.keyRings
>        Function:
>        - gcp.function - cloudfunctions service v1 projects.locations.functions
>        DNS:
>        - gcp.dns-managed-zone - dns sevice v1beta2 managedZones
>        - gcp.dns-policy - dns sevice v1beta2 policies
>        Deployment manager:
>        - gcp.dm-deployment - deploymentmanager service v2 deployments
>        Compute:
>        - gcp.instance-template - compute service v1 instanceTemplates
>        - gcp.gce-project - compute service v1 projects
>        - gcp.image - compute service v1 images
>        - gcp.snapshot - compute service v1 snapshots
>        Cloud billing:
>        - gcp.cloudbilling-account - cloudbilling v1 billingAccounts
>        Build:
>        - gcp.build - cloudbuild v1 projects.builds.list
>        Bigquery:
>        - gcp.bq-job - bigquery service v2 jobs
>        Appengine:
>        - gcp.app-engine - appengine service v1 apps
>        - gcp.app-engine-certificate - appengine service v1 apps.authorizedCertificates
>        - gcp.app-engine-domain - appengine service v1 apps.authorizedDomains
>        - gcp.app-engine-domain-mapping - appengine service v1 apps.domainMappings
>        - gcp.app-engine-firewall-ingress-rule - appengine service v1 apps.firewall.ingressRules
>
>        Zonal/Regional:
>
>        SQL:
>        - gcp.sql-instance - sqladmin service v1beta4 instances
>        - gcp.sql-user - sqladmin service v1beta4 users
>        - gcp.sql-backup-run - sqladmin service v1beta4 backupRuns
>        Storage:
>        - gcp.bucket - storage service v1 buckets
>        - gcp.bucket-iam-policy - storage service v1 buckets
>        Network:
>        - gcp.subnet - compute service v1 subnetworks
>        - gcp.router - compute service v1 routers
>        - gcp.interconnect - compute service v1 interconnects
>        - gcp.interconnect-attachment - compute service v1 interconnectAttachments
>        Logging:
>        - gcp.logging-sink-bucket - storage service v1 buckets
>        Loadbalancer:
>        - gcp.loadbalancer-address - compute service v1 addresses
>        - gcp.loadbalancer-url-map - compute service v1 urlMaps
>        - gcp.loadbalancer-ssl-certificate - compute service v1 sslCertificates
>        - gcp.loadbalancer-target-https-proxy - compute service v1 targetHttpsProxies: Global/  Regional
>        - gcp.loadbalancer-health-check - compute service v1 healthChecks: Global/Regional
>        - gcp.loadbalancer-target-http-proxy - compute service v1 targetHttpProxies: Global/Regional
>        - gcp.loadbalancer-backend-service - compute service v1 backendServices: Global/Regional
>        - gcp.loadbalancer-target-instance - compute service v1 targetInstances
>        - gcp.loadbalancer-target-pool - compute service v1 targetPools
>        - gcp.loadbalancer-forwarding-rule - compute service v1 forwardingRules: Global/Regional
>        - gcp.loadbalancer-global-forwarding-rule - compute service v1 globalForwardingRules:   Global/   Regional
>        - gcp.loadbalancer-global-address - compute service v1 globalAddresses: Global (external    and    internal)/Regional (external and internal)
>        - gcp.loadbalancer-backend-frontend - compute service v1 targetHttpsProxies: Global/Regional
>        GKE:
>        - gcp.gke-cluster - container service v1 projects.locations.clusters
>        - gcp.gke-nodepool - container service v1 projects.locations.clusters.nodePools
>        - gcp.gke-cluster-beta-api - container service v1beta1 projects.locations.clusters
>        Dataflow:
>        - gcp.dataflow-job - dataflow service v1b3 projects.jobs
>        Compute:
>        - gcp.instance - compute service v1 instances
>        - gcp.disk - compute service v1 disks
>        - gcp.autoscaler - compute service v1 autoscalers: Zonal/Regional
>        Bigquery:
>        - gcp.bq-dataset - bigquery service v2 datasets: location
>        - gcp.bq-dataset-extended - bigquery service v2 datasets: location
>        - gcp.bq-table - bigquery service v2 tables: location
>    </details>

### Steps to be done to run Cloud Custodian from Google Cloud Shell

<details>
  <summary>Click here to view the instruction</summary>
    
  Go to the Google Cloud Platform console.
  On the top right toolbar, click the Open Cloud Shell icon.
  Click Continue.
  Go to your project using the following command.

  ```bash
    gcloud config set project [PROJECT_ID]
  ```
</details>


### Steps to be done to run Cloud Custodian locally

#### Install Python 3 

<details>
  <summary>Click here to view the instruction</summary>

  Cloud Custodian supports Python 3.8 and higher. The recommended version is Python 3.8.
  On Ubuntu
  To install Python 3.8, run the following command:

  ```bash
    sudo apt update
    sudo apt-get install python3.8
  ```
  Then, install pip and venv: 
  ```bash
    sudo apt-get install python3-pip
    sudo apt-get install python3.8-venv
  ```
  On MacOS with Homebrew:
  To install Python 3, run the following command:
  ```bash
    /usr/bin/ruby -e "$(curl -fsSL http://raw.githubusercontent.com/Homebrew/install/master/install)"
    brew install python3
    brew install git
  ```
  Installing python3 will get you the latest version of Python 3 supported by Homebrew, currently     Python 3.9.
</details>

#### Create a service account and generate a service account key 

<details>
  <summary>Click here to view the instruction</summary>

  Prior to installing Cloud Custodian, you need to perform the following steps: 

  | Steps | Instruction |
  | ----------- | ----------- |
  | 1. Create a service account | https://cloud.google.com/iam/docs/creating-managing-service-accounts| 
  | 2. Generate a service account key | https://cloud.google.com/iam/docs/creating-managing-service-account-keys |
</details>

#### Export Project ID 

<details>
  <summary>Click here to view the instruction</summary>
    
  Before installing Custodian, you need to export the project ID:
  
  1\. Go to the GCP home page.

  2\. In the Select a project tab, from the drop-down list, choose the project ID. 

  3\. To export the project ID, execute the following command:

  ```bash
  export CLOUDSDK_CORE_PROJECT="ID_PROJECT"
  ```

  4\. To send your credentials, invoke the following command:

  ```bash
  export GOOGLE_APPLICATION_CREDENTIALS="FULL PATH KEY.JSON"
  ```
  For example:
  ```bash
  export GOOGLE_APPLICATION_CREDENTIALS=~/test-264534.json
  ```
</details>

## Install Cloud Custodian

1. Install the latest version from the repository:

```bash
git clone https://github.com/cloud-custodian/cloud-custodian.git
git clone https://github.com/epam/ecc-gcp-rulepack.git
```

2. Set up your own virtual environment.

To do so, use the **venv** module and upgrade **pip** to the latest version:

```bash
python3.8 -m venv custodian
source custodian/bin/activate
pip install --upgrade pip
```

3. Install Cloud Custodian:

```bash
pip3 install -e ./cloud-custodian/
```
4. Install Plugin for Cloud Custodian:

```bash
pip3 install -e ./cloud-custodian/tools/c7n_gcp
```

> :information_source: **Note** <br/>
>    To use  Cloud Custodian once again, run the following command:
>
>    ```bash
>    source custodian/bin/activate
>    ```

The alternative way to install Cloud Custodian using **make**:

```bash
cd path/to/cloud-custodian
python3.8 -m venv .venv
source .venv/bin/activate
pip install poetry
make install
```

## Scan a project

Cloud Custodian is configured to manage cloud resources using policies. Custodian policies are expressed in YAML file that follows a predetermined schema to describe what you want the Custodian to do. 

There are three main components to a policy:

- resource:  the type of resource to run the policy against;
- filters:  criteria to narrow down the set of resources;
- actions:  directives to take on the filtered set of resources.

### Explore Cloud Custodian

To obtain the information below, run the following commands:

- To see a list of available commands, run custodian -h.
- To see the complete list of cloud resources against which you can run policies, run custodian schema.
- To invoke command-line help with more information about policy schema details, run  custodian schema -h.
- To see the available resources for a specific cloud provider, run  custodian schema <cloud-provider>, for example: custodian schema gcp.
- To see the available filters and actions for each resource, run  custodian schema <cloud-provider>.<resource>.

> :information_source: **Note** <br/>
>    Before running, policies, ensure that billing and all necessary APIs are enabled in GCP. 
>
>    <details>
>      <summary>Click here to expand the list of APIs.</summary>
>
>        BigQuery API                                                       
>        BigQuery Storage API
>        Google Cloud APIs
>        Stackdriver Debugger API
>        Cloud Key Management Service (KMS) API
>        Cloud Resource Manager API
>        Stackdriver Trace API
>        Compute Engine API
>        Kubernetes Engine API
>        Container Registry API
>        Cloud Datastore API
>        Identity and Access Management (IAM) API
>        IAM Service Account Credentials API
>        Stackdriver Logging API
>        Stackdriver Monitoring API
>        Cloud OS Login API
>        Cloud Pub/Sub API
>        Service Management API
>        Service Usage API
>        Cloud SQL
>        Stackdriver API
>        Google Cloud Storage JSON API
>        Cloud Storage
>        Identity and Access Management (IAM) API
>        Cloud SQL Admin API
>        Service Networking API
>
>        or
>
>        bigquery.googleapis.com
>        bigquerystorage.googleapis.com
>        cloudapis.googleapis.com
>        clouddebugger.googleapis.com
>        cloudkms.googleapis.com
>        cloudresourcemanager.googleapis.com
>        cloudtrace.googleapis.com
>        compute.googleapis.com
>        container.googleapis.com
>        containerregistry.googleapis.com
>        datastore.googleapis.com
>        iam.googleapis.com
>        iamcredentials.googleapis.com
>        logging.googleapis.com
>        monitoring.googleapis.com
>        oslogin.googleapis.com
>        pubsub.googleapis.com
>        servicemanagement.googleapis.com
>        serviceusage.googleapis.com
>        sql-component.googleapis.com sqladmin.googleapis.com
>        stackdriver.googleapis.com
>        storage-api.googleapis.com
>        storage-api.googleapis.com storage-component.googleapis.com
>        iam.googleapis.com
>        sqladmin.googleapis.com
>        servicenetworking.googleapis.com
>    </details>
>

To check the list of enabled APIs, execute the following command: 
```bash
gcloud services list --enabled
```
To run a policy, go to folder ecc-gcp-rulepack/policies:
```bash
cd ecc-gcp-rulepack/policies
```

### Run a policy

Run the following command to execute the policy with Custodian:

```bash
custodian run --cache-period=0 --output-dir=. ecc-gcp-006-serviceaccount_key_rotation_90_days.yml
```

If successful, you will see the output similar to the following on the command line:

```bash
2020-01-29 14:34:29,402: custodian.policy:INFO policy:ecc-gcp-006-serviceaccount_key_rotation_90_days resource:gcp.service-account-key region: count:1 time:1.04
```

You should also find a new policy directory with log and other files. The name of this directory will match the name of the policy you are using. The following files are stored in the directory:

- custodian-run.log  – log file;
- metadata.json  – information in JSON format about the scanning process and description of the rule itself;
- resources.json  – description of resources in JSON format that does not comply with the rule.

To apply all currently available GCP rules against your infrastructure resources, invoke the following command using run.py:

```bash
python run.py --base-dir<absolute-path-to-folder-with-policies>
```

## Useful links

Check the resources below to find more information about Cloud Custodian, GCP, and the rules:

* Official Cloud Custodian documentation: https://cloudcustodian.io/;
* You can use the git repository for Cloud Custodian installation: https://github.com/cloud-custodian/cloud-custodian.git;
* Policies for analyzing GCP using Custodian: https://github.com/epam/ecc-gcp-rulepack.git.
