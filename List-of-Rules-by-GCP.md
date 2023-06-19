# List of Rules by cloud 

Up to date on 15-Jun-2023

| Name | Description |
| ----------- | ----------- |
| ecc-gcp-006-serviceaccount_key_rotation_90_days | User-managed/external keys for service accounts are not rotated every 90 days |
| ecc-gcp-008-encryption_keys_rotation_90_days | KMS encryption keys are not rotated within a period of 90 days |
| ecc-gcp-009-separation_of_duties_kms_roles | Separation of duties is not enforced while assigning KMS related roles to users |
| ecc-gcp-010-no_api_keys_for_project | API keys are created for a project |
| ecc-gcp-011-api_keys_specified_hosts_and_apps | API keys are not restricted to use by only specified Hosts and Apps |
| ecc-gcp-012-api_keys_restricted_apis | API Keys are not restricted to only APIs that application needs access |
| ecc-gcp-025-no_default_network | Default network exists in the project |
| ecc-gcp-027-dnssec_for_cloud_dns | DNSSEC is not enabled for Cloud DNS |
| ecc-gcp-028-no_rsasha1_for_key-signing_key_in_dnssec | RSASHA1 is used for key-signing key in Cloud DNS DNSSEC |
| ecc-gcp-029-no_rsasha1_for_zone-signing_key_dnssec | RSASHA1 is used for zone-signing key in Cloud DNS DNSSEC |
| ecc-gcp-032-private_google_access_for_all_subnetworks | Private Google Access is not enabled for all subnetworks in a VPC Network |
| ecc-gcp-033-vpc_flow_logs_for_every_subnet | VPC Flow logs are not enabled for every subnet in a VPC Network |
| ecc-gcp-034-no_instances_default_service_account_with_full_cloud_api_access | Instances are configured to use the default service account with full access to all Cloud APIs |
| ecc-gcp-035-block_project-wide_ssh_keys_for_instances | "Block Project-wide SSH keys" is not enabled for VM instances |
| ecc-gcp-036-oslogin_disabled_for_project | OS Login is not enabled for a Project |
| ecc-gcp-037-not_enable_connecting_to_serial_ports_for_instance | 'Enable connecting to serial ports' is enabled for a VM Instance |
| ecc-gcp-038-not_ip_forwarding_on_instance | IP forwarding is enabled on Instances |
| ecc-gcp-039-vm_disks_encrypted_csek | VM disks for critical VMs are not encrypted with Customer-Supplied Encryption Keys (CSEK) |
| ecc-gcp-042-logging_for_cloud_storage_buckets | Logging is disabled for Cloud storage buckets |
| ecc-gcp-043-ssl_connections_for_cloud_sql | Cloud SQL database instance does not require all incoming connections to use SSL |
| ecc-gcp-044-cloud_sql_not_open_to_the_world | Cloud SQL database Instances are open to the world |
| ecc-gcp-046-mysql_database_no_root_login | MySQL Database Instance allows root login from any Host |
| ecc-gcp-047-stackdriver_logging_for_kubernetes_engine_clusters | Stackdriver Kubernetes Logging and Monitoring is not Enabled |
| ecc-gcp-048-stackdriver_monitoring_for_kubernetes_engine_clusters | Stackdriver Kubernetes and Monitoring is not Enabled |
| ecc-gcp-049-legacy_autorization_disabled_on_kubernetes_engine_clusters | Legacy Authorization (ABAC) is Enabled |
| ecc-gcp-050-master_authorized_networks_enabled | Master Authorized Networks is not Enabled |
| ecc-gcp-051-kubernetes_engine_clusters_configured_with_labels | Kubernetes Clusters are not configured with Labels |
| ecc-gcp-053-auto_repaire_enabled_for_gke_nodes | Node Auto-Repair is not enabled for GKE nodes |
| ecc-gcp-054-auto_upgrade_is_enabled_for_gke_nodes | Node Auto-Upgrade is not enabled for GKE nodes |
| ecc-gcp-055-container_optimized_os_used_for_gke_node_image | Container-Optimized OS (COS) is not used for GKE node images |
| ecc-gcp-057-network_policy_enabled_on_gke_clusters | Network Policy is not Enabled and set as appropriate |
| ecc-gcp-058-authentication_using_client_certificates_disabled | Authentication using Client Certificates is Enabled |
| ecc-gcp-059-vpc-native_clusters | Kubernetes Cluster is created without Alias IP ranges enabled |
| ecc-gcp-062-private_google_access_on_kubernetes_engine_cluster_subnets | Private Google Access is not set on Kubernetes Engine Cluster Subnets |
| ecc-gcp-063-no_default_service_account_for_kubernetes_clusters | GKE clusters are running using the Compute Engine default service account |
| ecc-gcp-066-kms_cryptokey_not_avaliable | KMS cryptokeys is "Not avaliable" |
| ecc-gcp-067-secrets_expiry_date | Expiry date is not set for all secrets |
| ecc-gcp-068-all_keys_have_expiry_date | Expiry date is not set on all keys |
| ecc-gcp-070-armor_enabled | Armor is disabled |
| ecc-gcp-071-inbound_traffic_restricted_to_that_which_is_necessary | Inbound traffic is not restricted to only that, which is necessary, and traffic is allowed for all protocols from the entire Internet (0.0.0.0/0) |
| ecc-gcp-072-outbound_traffic_restricted_to_that_which_is_necessary | Outbound traffic is not restricted to only that, which is necessary, and traffic is allowed for all protocols from the entire Internet (0.0.0.0/0) |
| ecc-gcp-076-vpc_network_peering_connected | VPC network peering is not connected |
| ecc-gcp-077-no_admin_name_for_google_sql | Names like 'Admin' are used for Google SQL Instance admin account login |
| ecc-gcp-079-google_cloud_storage_not_host_static_website | Google Cloud Storage bucket hosts a static website |
| ecc-gcp-082-cloud_sql_retention_policy_is_at_least_7_days | Cloud SQL retention policy is less then 7 days |
| ecc-gcp-083-cloud_sql_have_high-availability_zone | Cloud SQL instances have not High-Availability Zone enabled |
| ecc-gcp-086-ssl_or_tls_certificates_in_cloud_sql_expire_in_one_month | SSL/TLS certificates in Cloud SQL expire in one month |
| ecc-gcp-087-ssl_or_tls_certificates_in_cloud_sql_expire_in_one_week | SSL/TLS certificates in Cloud SQL expire in one week |
| ecc-gcp-088-http_load_balancer_certificate_expire_in_one_month | HTTP Load Balancer secured certificate expires in one month |
| ecc-gcp-089-http_load_balancer_certificate_expire_in_one_week | HTTP Load Balancer secured certificate expires in one week |
| ecc-gcp-091-encrypted_connection_between_cdn_and_server | Connection used between CDN and an origin server is not encrypted |
| ecc-gcp-092-remove_weak_ciphers_for_load_balancer | Weak ciphers are used for Load Balancer |
| ecc-gcp-093-load_balancer_uses_https | GCP Load Balancer uses HTTP instead of HTTPS |
| ecc-gcp-099-instance_without_any_tag | There is an instance without any tags |
| ecc-gcp-101-load_balancer_access_logging_disabled | Load Balancer Access Logging is Disabled |
| ecc-gcp-103-instance_without_deletion_protection | There is an instance without deletion protection |
| ecc-gcp-104-default_firewall_rule_in_use | There is a default firewall rule in use |
| ecc-gcp-109-prevent_allow_all_ingress | Ingress access is allowed |
| ecc-gcp-122-firewall_allow_all_without_target_tags | Firewall rules allow inbound traffic from anywhere with no target tags set |
| ecc-gcp-123-gke_unsupported_master_node_version | There is unsupported GKE Master node version |
| ecc-gcp-124-gke_unsupported_node_version | There is unsupported GKE node version |
| ecc-gcp-126-gke_clusters_have_enable_alpha_cluster | Alpha clusters are used for production workloads |
| ecc-gcp-127-gke_clusters_have_binary_authorization | Binary Authorization is not used |
| ecc-gcp-128-gke_clusters_have_legacy_compute_engine_metadata_endpoints_enabled | Legacy Compute Engine instance metadata APIs are Enabled |
| ecc-gcp-130-kubernetes_engine_clusters_not_configured_with_network_traffic_egress_metering | Kubernetes Engine Clusters are not configured with network traffic egress metering |
| ecc-gcp-131-kubernetes_engine_clusters_not_configured_with_private_nodes_feature | Kubernetes Engine Clusters are not configured with private nodes feature |
| ecc-gcp-132-kubernetes_cluster_application-layer_secrets_not_encrypted | Kubernetes cluster Application-layer Secrets are not encrypted |
| ecc-gcp-133-kubernetes_cluster_intra-node_visibility_disabled | Kubernetes cluster intranode visibility is Disabled |
| ecc-gcp-135-kubernetes_cluster_not_in_redundant_zones | Kubernetes cluster is not in redundant zones |
| ecc-gcp-136-gke_cluster_size_contains_lt_3_nodes_with_auto_upgrade_enabled | Kubernetes cluster size contains less than 3 nodes with auto-upgrade enabled |
| ecc-gcp-137-lb_https_target_proxy_with_default_ssl_policy | Load balancer HTTPS target proxy is configured with default SSL policy instead of custom SSL policy |
| ecc-gcp-138-lb_https_target_proxy_without_quic | Load balancer HTTPS target proxy is not configured with QUIC protocol |
| ecc-gcp-140-sql_without_label_information | There are SQL Instances without any Label information |
| ecc-gcp-141-storage_bucket_encrypted_using_default_kms | Storage bucket is encrypted using google-managed key instead of customer-managed key |
| ecc-gcp-144-sql_instance_binary_logs | MySQL DB Instance backup Binary logs configuration is not enabled |
| ecc-gcp-151-vm_instances_enabled_with_pre-emptible_termination | VM Instances are enabled with Pre-Emptible termination |
| ecc-gcp-152-vm_instances_without_custom_metadata | There are VM Instances without any custom metadata information |
| ecc-gcp-153-vm_instances_without_any_label_information | There are VM Instances without any Label information |
| ecc-gcp-162-bucket_lifecycle_parameter | Buckets have no set life cycle value |
| ecc-gcp-163-bucket_labels_parameter | Buckets have no labels |
| ecc-gcp-165-gke_http_load_balancer_enabled | GKE Cluster HTTP Load balancing is not enabled |
| ecc-gcp-166-gke_specific_purpose_designed_network | GKE Clusters use default network instead of the specific purpose-designed networks |
| ecc-gcp-167-bigquery_rule_iam_user_email_gmail | BigQuery IAM role grants an individual Google account access to a dataset |
| ecc-gcp-171-not_default_service_account_on_instance | Instances are configured to use the default service account |
| ecc-gcp-172-instance_launched_with_shielded_vm_enabled | Compute instances are launched without Shielded VM enabled |
| ecc-gcp-173-instance_do_not_have_public_ip | Compute instances have public IP addresses |
| ecc-gcp-175-cloud_storage_buckets_have_uniform_bucket_level_access | Cloud Storage buckets have not uniform bucket-level access enabled |
| ecc-gcp-176-local_infile_flag_for_cloud_sql_mysql_instance_set_to_off | The 'local_infile' database flag for a Cloud SQL MySQL instance is not set to 'off' |
| ecc-gcp-177-log_checkpoints_flag_for_cloud_sql_postgresql_instance_set_to_on | The 'log_checkpoints' database flag for Cloud SQL PostgreSQL instance is not set to 'on' |
| ecc-gcp-178-log_connections_flag_for_cloud_sql_postgresql_instance_set_to_on | The 'log_connections' database flag for Cloud SQL PostgreSQL instance is not set to 'on' |
| ecc-gcp-179-log_disconnections_flag_for_cloud_sql_postgresql_instance_set_to_on | The 'log_disconnections' database flag for Cloud SQL PostgreSQL instance is not set to 'on' |
| ecc-gcp-180-log_lock_waits_flag_for_cloud_sql_postgresql_instance_set_to_on | The 'log_lock_waits' database flag for Cloud SQL PostgreSQL instance is not set to 'on' |
| ecc-gcp-181-log_min_messages_flag_cloud_sql_postgresql_instance_set_appropriately | The 'log_min_messages' database flag for Cloud SQL PostgreSQL instance is not set appropriately |
| ecc-gcp-182-log_temp_files_flag_cloud_sql_posgresql_instance_set_to_0_on | The 'log_temp_files' database flag for Cloud SQL PostgreSQL instance is not set to '0' (on) |
| ecc-gcp-183-log_min_duration_statement_flag_for_cloud_sql_postgresql_instance_set_to_-1_disabled | The 'log_min_duration_statement' database flag for Cloud SQL PostgreSQL instance is not set to '-1' (disabled) |
| ecc-gcp-184-cross_db_ownership_chaining_flag_for_sql_sqlserver_instance_set_to_off | The 'cross db ownership chaining' database flag for Cloud SQL SQL Server instance is not set to 'off' |
| ecc-gcp-185-contained_database_authentication_flag_for_sql_sqlserver_instance_set_to_off | The 'contained database authentication' database flag for Cloud SQL on the SQL Server instance is not set to 'off' |
| ecc-gcp-186-cloud_sql_instance_do_not_have_public_ips | Cloud SQL database instances have public IPs |
| ecc-gcp-187-cloud_sql_instances_with_automated_backups | Cloud SQL database instances are configured without automated backups |
| ecc-gcp-188-bq_datasets_are_not_anon_or_pub_accessible | BigQuery datasets are anonymously or publicly accessible |
| ecc-gcp-189-multi_region_cloud_storage | Cloud Storage has not multi-region bucket location |
| ecc-gcp-191-integrity_monitoring_for_shielded_gke_nodes | Integrity Monitoring for Shielded GKE Nodes is not Enabled |
| ecc-gcp-192-secure_boot_for_shielded_gke_nodes | Secure Boot for Shielded GKE Nodes is not Enabled |
| ecc-gcp-193-vpc_flow_logs_and_intranode_visibility | VPC Flow Logs and Intranode Visibility are Disabled |
| ecc-gcp-194-oslogin_disabled_for_instance | OS Login is not enabled for an instance |
| ecc-gcp-197-compute_instances_have_confidential_computing_enabled | Compute instances have not Confidential Computing enabled |
| ecc-gcp-198-skip_show_database_database_flag_for_cloud_sql_mysql | The 'skip_show_database' database flag for Cloud SQL MySQL instance is not set to 'on' |
| ecc-gcp-199-log_error_verbosity_database_flag_for_postgre_sql | The 'log_error_verbosity' database flag for Cloud SQL PostgreSQL instance is not set to 'DEFAULT' or stricter |
| ecc-gcp-200-log_duration_database_flag_for_cloud_sql_postgresql | The 'log_duration' database flag for Cloud SQL PostgreSQL instance is not set to 'on' |
| ecc-gcp-201-log_statement-database_flag_for_cloud_sql_postgre_sql | The 'log_statement' database flag for Cloud SQL PostgreSQL instance is not set appropriately |
| ecc-gcp-202-log_hostname_database-flag-for-postgresql | The 'log_hostname' database flag for Cloud SQL PostgreSQL instance is not set appropriately |
| ecc-gcp-203-log_parser_stats-database-flag-postgresql | The 'log_parser_stats' database flag for Cloud SQL PostgreSQL instance is not set to 'off' |
| ecc-gcp-204-log_planner_stats-database-flag-for-postgresql | The 'log_planner_stats' database flag for Cloud SQL PostgreSQL instance is not set to 'off' |
| ecc-gcp-205-log_executor_stats-database-flag-for-postgresql | The 'log_executor_stats' database flag for Cloud SQL PostgreSQL instance is not set to 'off' |
| ecc-gcp-206-log_statement_stats-database-flag-for-postgresql | The 'log_statement_stats' database flag for Cloud SQL PostgreSQL instance is not set to 'off' |
| ecc-gcp-207-log_min_error_statement-database-flag-for-postgresql | The 'log_min_error_statement' database flag for Cloud SQL PostgreSQL instance is not set to 'Error' or stricter |
| ecc-gcp-208-external-scripts-enabled-database-flag-for-sql-server | The 'external scripts enabled' database flag for Cloud SQL SQL Server instance is not set to 'off' |
| ecc-gcp-209-user-connections-database-flag-for-sql-server | The 'user connections' database flag for Cloud SQL SQL Server instance is not set as appropriate |
| ecc-gcp-210-user-options-database-flag-for-sql-server | The 'user options' database flag for Cloud SQL SQL Server instance is configured |
| ecc-gcp-211-remote-access-database-flag-for-sql-server | The 'remote access' database flag for Cloud SQL SQL Server instance is not set to 'off' |
| ecc-gcp-212-3625-database-flag-for-sql-server | The '3625 (trace flag)' database flag for Cloud SQL SQL Server instance is not set to 'off' |
| ecc-gcp-214-default-cmek-specified_for_all_bigquery_data_sets | Default Customer-managed encryption key (CMEK) is not specified for some BigQuery Data Sets |
| ecc-gcp-215-block_project-wide_ssh_keys_for_instance_template | 'Block Project-wide SSH keys' is not enabled for instance template |
| ecc-gcp-216-not_ip_forwarding_on_instance_template | IP forwarding is enabled on Instance templates |
| ecc-gcp-217-not_enable_serial_ports_for_instance_template | 'Enable connecting to serial ports' is enabled for Instance template |
| ecc-gcp-218-oslogin_disabled_for_instance_template | Oslogin is not enabled for an instance template |
| ecc-gcp-219-instance_template_configured_with_shielded_vm_enabled | Instance template configured without Shielded VM features |
| ecc-gcp-220-instance_template_configured_without_external_ip_address | Instance template configured without external IP addresses |
| ecc-gcp-221-not_default_service_account_on_instance_template | Instance template use default service account |
| ecc-gcp-222-no_instance_template_default_service_account_with_full_cloud_api_access | Instance templates are configured to use the default service account with full access to all Cloud APIs |
| ecc-gcp-223-instance_configured_without_default_network | VM instance is configured with default network |
| ecc-gcp-225-instance_with_public_ip_not_have_access_to_buckets | VM instance with public IP address has access to GCS buckets |
| ecc-gcp-227-image_encrypted_with_cmek | Compute engine image is not encrypted using customer-managed key |
| ecc-gcp-228-on_host_maintenance_set_to_migrate_for_instance | 'On Host Maintenance' configuration setting is not set to 'Migrate' for all VM instances |
| ecc-gcp-229-auto_delete_disabled_for_disk_instance | Auto-Delete feature is not disabled for the disks attached to the VM instances |
| ecc-gcp-230-automatic_restart_enabled_for_instance | Automatic restart is not enabled for Google Cloud virtual machine (VM) instances |
| ecc-gcp-232-instance_configured_with_enable_oslogin_2fa | OS Login is not configured with Two-Factor Authentication (2FA) for production VM instances |
| ecc-gcp-234-sql_encrypted_with_cmek | Cloud SQL database instance data encryption is not set to customer managed encryption key |
| ecc-gcp-236-mysql_use_the_latest_major_version | MySQL database servers are not using the latest major version of MySQL database |
| ecc-gcp-237-postgresql_use_the_latest_major_version | PostgreSQL database servers are not using the latest major version of PostgreSQL database |
| ecc-gcp-239-sql_configured_with_storage_auto_resize_true | Automatic storage increase is not enabled for your Cloud SQL database instances |
| ecc-gcp-240-slow_query_log_database_flag_for_cloud_sql_mysql | MySQL database instance has the 'slow_query_log' flag set to Off |
| ecc-gcp-243-not_allow_all_traffic_ingress_for_functions | Cloud Functions function is configured with the allow all traffic ingress setting |
| ecc-gcp-245-cloud_functions_configured_without_default_service_account | Cloud Functions function is configured with default service account |
| ecc-gcp-246-functions_configured_with_vpc_connector | Cloud Functions function is not configured with a VPC connector |
| ecc-gcp-247-cloud_functions_in_active_mode | The deployed Cloud Function is not in 'ACTIVE' mode |
| ecc-gcp-248-cloud_functions_configured_with_event_trigger | Event trigger is not configured in your function |
| ecc-gcp-249-cloud_function_http_trigger_not_secured | GCP Cloud Function HTTP trigger is not secured |
| ecc-gcp-252-gke_cluster_without_using_release_channel | GCP Kubernetes Engine cluster not using Release Channel for version management |
| ecc-gcp-253-workload_identity_disabled_for_gke_cluster | GCP Kubernetes Engine cluster workload identity is disabled |
| ecc-gcp-254-app_engine_application_custom_domain_ssl_certificate_expiration | Cloud App Engine application custom domain SSL certificate expires in less than 30 days |
| ecc-gcp-256-app_engine_firewall_restrict_public_access | Cloud App Engine application firewall does not restrict public access |
| ecc-gcp-257-app_engine_identity_aware_proxy_disabled | App Engine Identity-Aware Proxy is disabled |
| ecc-gcp-258-bigtable_backup_expiration_time_30_days | Cloud Bigtable backup expiration time is 29 days or less |
| ecc-gcp-266-run_service_without_allow_all_traffic_ingress_setting | Cloud Run service is configured with the allow all traffic ingress setting |
| ecc-gcp-272-firewall_logging_enabled | Firewall logging is not enabled |
| ecc-gcp-286-pub_sub_topic_encrypted_with_cmek | Pub/Sub topic is not encrypted using a customer-managed encryption key |
| ecc-gcp-287-dead-letter_topic_for_pub_sub_subscription | There is not a dead-letter topic configured for each Pub/Sub subscription |
| ecc-gcp-288-firewall_allow_unrestricted_inbound_access_using_icmp | Firewall rules allow internet traffic to ICMP |
| ecc-gcp-291-secret_manager_secret_encrypted_with_cmek | Secret Manager secret is not encrypted with customer managed encryption key |
| ecc-gcp-298-bucket_without_default_event_based_hold | GCP storage bucket is not configured with default Event-Based Hold |
| ecc-gcp-299-sufficient_retention_period_for_bucket | There is no sufficient retention period configured for Google Cloud Storage objects |
| ecc-gcp-303-dataflow-job-has-public-ips | GCP Cloud Dataflow job has public IP |
| ecc-gcp-315-enable_pgaudit-flag-for-postgresql | The 'cloudsql.enable_pgaudit' Database Flag for Cloud Sql Postgresql Instance is not Set to 'on' For Centralized Logging |
| ecc-gcp-316-asset-inventory | Cloud Asset Inventory is not Enabled |
| ecc-gcp-317-bigtable-instance-cluster-encryption-cmek | Cloud Bigtable instance cluster encryption not using Customer-Managed Keys |
| ecc-gcp-318-function-runtime-outdated | Cloud function runtime is outdated |
| ecc-gcp-346-asset_without_network_tag | Asset does not contain a network tag |
| ecc-gcp-347-spanner-instance-with-multi-region-configuration | Cloud Spanner Instance is deployed without multi-region configuration |
| ecc-gcp-385-instance-templates-with-default-vpc | Instance template is configured with default network |
| ecc-gcp-386-instance-templates-have-confidential-computing-enabled | Ensure that Instance Templates have Confidential Computing enabled |
| ecc-gcp-400-password-history-database-flag-configured-for-mysql-instance | The 'password_history' database flags for Cloud SQL MySQL instance are not configured |
| ecc-gcp-401-password-reuse-interval-database-flag-configured-for-mysql-instance | The 'password_reuse_interval' database flags for Cloud SQL MySQL instance are not configured |
| ecc-gcp-415-gke-clusters-have-sandbox-enabled | GKE Sandbox is not enabled |
| ecc-gcp-436-instance-ip-assignment-set-to-privat | Instance IP assignment is not set to private |
| ecc-gcp-438-shielded_gke_nodes_are_enabled | Shielded GKE Nodes are disabled |