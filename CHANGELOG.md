# Changelog

All notable changes to this project will be documented in this file.

## 0.6.103 (December 23, 2026)

NOTES:

* Internal improvements.

## 0.6.102 (December 22, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.110`.

## 0.6.101 (December 22, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.109`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_logging_v1_stream](./docs/resources/logging_v1_stream.md):
    * Added: `region`
* Changed attributes for data source [nebius_logging_v1_stream](./docs/data-sources/logging_v1_stream.md):
    * Added: `region`

## 0.6.100 (December 21, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.108`.
* deps: Update `google.golang.org/genproto/googleapis/rpc` from `v0.0.0-20260819154853-08b0e4226688` to `v0.0.0-20260921155816-b14227669459`.
* deps: Update `google.golang.org/grpc` from `v1.85.0` to `v1.86.0`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_nvl_instance_group](./docs/resources/compute_v1_nvl_instance_group.md):
    * Added: `status.available_schedulable_nodes`, `status.total_nodes_schedulable`
* Changed attributes for data source [nebius_compute_v1_nvl_instance_group](./docs/data-sources/compute_v1_nvl_instance_group.md):
    * Added: `status.available_schedulable_nodes`, `status.total_nodes_schedulable`

## 0.6.99 (December 17, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.107`.

FEATURES:

* Added new resources and data sources: [nebius_storage_v1_smart_cache](./docs/resources/storage_v1_smart_cache.md).

IMPROVEMENTS:

* Changed attributes for resource [nebius_ai_v1_endpoint](./docs/resources/ai_v1_endpoint.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_applications_v1alpha1_k8s_release](./docs/resources/applications_v1alpha1_k8s_release.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_billing_v1_pricing_policy](./docs/resources/billing_v1_pricing_policy.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_capacity_v1_capacity_allowance](./docs/resources/capacity_v1_capacity_allowance.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_compute_v1_disk](./docs/resources/compute_v1_disk.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_compute_v1_disk_snapshot](./docs/resources/compute_v1_disk_snapshot.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_compute_v1_filesystem](./docs/resources/compute_v1_filesystem.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_compute_v1_gpu_cluster](./docs/resources/compute_v1_gpu_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Added: `metadata.service_labels`, `status.network_interfaces.subnet_id`
* Changed attributes for resource [nebius_compute_v1_nvl_instance_group](./docs/resources/compute_v1_nvl_instance_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_dns_v1_record](./docs/resources/dns_v1_record.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_dns_v1_zone](./docs/resources/dns_v1_zone.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_access_permit](./docs/resources/iam_v1_access_permit.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_auth_public_key](./docs/resources/iam_v1_auth_public_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_federated_credentials](./docs/resources/iam_v1_federated_credentials.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_federation](./docs/resources/iam_v1_federation.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_federation_certificate](./docs/resources/iam_v1_federation_certificate.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_group](./docs/resources/iam_v1_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_group_membership](./docs/resources/iam_v1_group_membership.md):
    * Added: `metadata.service_labels`, `status.group_member_metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_invitation](./docs/resources/iam_v1_invitation.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v1_service_account](./docs/resources/iam_v1_service_account.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v2_access_key](./docs/resources/iam_v2_access_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_iam_v2_project](./docs/resources/iam_v2_project.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_kms_v1_asymmetric_key](./docs/resources/kms_v1_asymmetric_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_kms_v1_symmetric_key](./docs/resources/kms_v1_symmetric_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_logging_v1_stream](./docs/resources/logging_v1_stream.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_mk8s_v1_cluster](./docs/resources/mk8s_v1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_mk8s_v1alpha1_cluster](./docs/resources/mk8s_v1alpha1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_mk8s_v1alpha1_node_group](./docs/resources/mk8s_v1alpha1_node_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_msp_mlflow_v1alpha1_cluster](./docs/resources/msp_mlflow_v1alpha1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_msp_postgresql_v1alpha1_cluster](./docs/resources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_mysterybox_v1_secret](./docs/resources/mysterybox_v1_secret.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_mysterybox_v1_secret_version](./docs/resources/mysterybox_v1_secret_version.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_quotas_v1_quota_allowance](./docs/resources/quotas_v1_quota_allowance.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_registry_v1_registry](./docs/resources/registry_v1_registry.md):
    * Added: `cleanup_policy`, `metadata.service_labels`
* Changed attributes for resource [nebius_secretstash_v1_secret](./docs/resources/secretstash_v1_secret.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_secretstash_v1_secret_version](./docs/resources/secretstash_v1_secret_version.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `metadata.service_labels`, `smart_cache`
* Changed attributes for resource [nebius_storage_v1_inventory](./docs/resources/storage_v1_inventory.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_storage_v1_transfer](./docs/resources/storage_v1_transfer.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_storage_v1alpha1_transfer](./docs/resources/storage_v1alpha1_transfer.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_tunnel_v1_tunnel](./docs/resources/tunnel_v1_tunnel.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_allocation](./docs/resources/vpc_v1_allocation.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_network](./docs/resources/vpc_v1_network.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_pool](./docs/resources/vpc_v1_pool.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_route](./docs/resources/vpc_v1_route.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_route_table](./docs/resources/vpc_v1_route_table.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_security_group](./docs/resources/vpc_v1_security_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_security_rule](./docs/resources/vpc_v1_security_rule.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1_subnet](./docs/resources/vpc_v1_subnet.md):
    * Added: `metadata.service_labels`
* Changed attributes for resource [nebius_vpc_v1alpha1_allocation](./docs/resources/vpc_v1alpha1_allocation.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_ai_v1_endpoint](./docs/data-sources/ai_v1_endpoint.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_applications_v1alpha1_k8s_release](./docs/data-sources/applications_v1alpha1_k8s_release.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_billing_v1_pricing_policy](./docs/data-sources/billing_v1_pricing_policy.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_capacity_v1_capacity_allowance](./docs/data-sources/capacity_v1_capacity_allowance.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_capacity_v1_capacity_block_group](./docs/data-sources/capacity_v1_capacity_block_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_compute_v1_disk](./docs/data-sources/compute_v1_disk.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_compute_v1_disk_snapshot](./docs/data-sources/compute_v1_disk_snapshot.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_compute_v1_filesystem](./docs/data-sources/compute_v1_filesystem.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_compute_v1_gpu_cluster](./docs/data-sources/compute_v1_gpu_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_compute_v1_image](./docs/data-sources/compute_v1_image.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_compute_v1_instance](./docs/data-sources/compute_v1_instance.md):
    * Added: `metadata.service_labels`, `status.network_interfaces.subnet_id`
* Changed attributes for data source [nebius_compute_v1_nvl_instance_group](./docs/data-sources/compute_v1_nvl_instance_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_dns_v1_record](./docs/data-sources/dns_v1_record.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_dns_v1_zone](./docs/data-sources/dns_v1_zone.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_access_permit](./docs/data-sources/iam_v1_access_permit.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_auth_public_key](./docs/data-sources/iam_v1_auth_public_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_federated_credentials](./docs/data-sources/iam_v1_federated_credentials.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_federation](./docs/data-sources/iam_v1_federation.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_federation_certificate](./docs/data-sources/iam_v1_federation_certificate.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_group](./docs/data-sources/iam_v1_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_group_membership](./docs/data-sources/iam_v1_group_membership.md):
    * Added: `metadata.service_labels`, `status.group_member_metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_invitation](./docs/data-sources/iam_v1_invitation.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_project](./docs/data-sources/iam_v1_project.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_service_account](./docs/data-sources/iam_v1_service_account.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_tenant](./docs/data-sources/iam_v1_tenant.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v1_tenant_user_account](./docs/data-sources/iam_v1_tenant_user_account.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v2_access_key](./docs/data-sources/iam_v2_access_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v2_project](./docs/data-sources/iam_v2_project.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_iam_v2_tenant](./docs/data-sources/iam_v2_tenant.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_kms_v1_asymmetric_key](./docs/data-sources/kms_v1_asymmetric_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_kms_v1_symmetric_key](./docs/data-sources/kms_v1_symmetric_key.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_logging_v1_stream](./docs/data-sources/logging_v1_stream.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_mk8s_v1_cluster](./docs/data-sources/mk8s_v1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_mk8s_v1alpha1_cluster](./docs/data-sources/mk8s_v1alpha1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_mk8s_v1alpha1_node_group](./docs/data-sources/mk8s_v1alpha1_node_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_msp_mlflow_v1alpha1_cluster](./docs/data-sources/msp_mlflow_v1alpha1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_msp_postgresql_v1alpha1_cluster](./docs/data-sources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_mysterybox_v1_secret](./docs/data-sources/mysterybox_v1_secret.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_mysterybox_v1_secret_version](./docs/data-sources/mysterybox_v1_secret_version.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_quotas_v1_quota_allowance](./docs/data-sources/quotas_v1_quota_allowance.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_registry_v1_registry](./docs/data-sources/registry_v1_registry.md):
    * Added: `cleanup_policy`, `metadata.service_labels`
* Changed attributes for data source [nebius_secretstash_v1_secret](./docs/data-sources/secretstash_v1_secret.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_secretstash_v1_secret_version](./docs/data-sources/secretstash_v1_secret_version.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_storage_v1_bucket](./docs/data-sources/storage_v1_bucket.md):
    * Added: `metadata.service_labels`, `smart_cache`
* Changed attributes for data source [nebius_storage_v1_inventory](./docs/data-sources/storage_v1_inventory.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_storage_v1_transfer](./docs/data-sources/storage_v1_transfer.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_storage_v1alpha1_transfer](./docs/data-sources/storage_v1alpha1_transfer.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_tunnel_v1_tunnel](./docs/data-sources/tunnel_v1_tunnel.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_allocation](./docs/data-sources/vpc_v1_allocation.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_default_network](./docs/data-sources/vpc_v1_default_network.md):
    * Added: `network.metadata.service_labels`, `subnet.metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_network](./docs/data-sources/vpc_v1_network.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_pool](./docs/data-sources/vpc_v1_pool.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_route](./docs/data-sources/vpc_v1_route.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_route_table](./docs/data-sources/vpc_v1_route_table.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_security_group](./docs/data-sources/vpc_v1_security_group.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_security_rule](./docs/data-sources/vpc_v1_security_rule.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1_subnet](./docs/data-sources/vpc_v1_subnet.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1alpha1_allocation](./docs/data-sources/vpc_v1alpha1_allocation.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1alpha1_network](./docs/data-sources/vpc_v1alpha1_network.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1alpha1_pool](./docs/data-sources/vpc_v1alpha1_pool.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1alpha1_scope](./docs/data-sources/vpc_v1alpha1_scope.md):
    * Added: `metadata.service_labels`
* Changed attributes for data source [nebius_vpc_v1alpha1_subnet](./docs/data-sources/vpc_v1alpha1_subnet.md):
    * Added: `metadata.service_labels`

## 0.6.98 (December 14, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.106`.

## 0.6.97 (December 10, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.105`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_ai_v1_endpoint](./docs/resources/ai_v1_endpoint.md):
    * Added: `region`
* Changed attributes for resource [nebius_applications_v1alpha1_k8s_release](./docs/resources/applications_v1alpha1_k8s_release.md):
    * Added: `region`
* Changed attributes for resource [nebius_billing_v1_pricing_policy](./docs/resources/billing_v1_pricing_policy.md):
    * Added: `region`
* Changed attributes for resource [nebius_compute_v1_disk](./docs/resources/compute_v1_disk.md):
    * Added: `region`
* Changed attributes for resource [nebius_compute_v1_disk_snapshot](./docs/resources/compute_v1_disk_snapshot.md):
    * Added: `region`
* Changed attributes for resource [nebius_compute_v1_filesystem](./docs/resources/compute_v1_filesystem.md):
    * Added: `region`
* Changed attributes for resource [nebius_compute_v1_gpu_cluster](./docs/resources/compute_v1_gpu_cluster.md):
    * Added: `region`
* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Added: `region`
* Changed attributes for resource [nebius_compute_v1_nvl_instance_group](./docs/resources/compute_v1_nvl_instance_group.md):
    * Added: `region`
* Changed attributes for resource [nebius_dns_v1_zone](./docs/resources/dns_v1_zone.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_access_permit](./docs/resources/iam_v1_access_permit.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_auth_public_key](./docs/resources/iam_v1_auth_public_key.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_federated_credentials](./docs/resources/iam_v1_federated_credentials.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_federation](./docs/resources/iam_v1_federation.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_federation_certificate](./docs/resources/iam_v1_federation_certificate.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_group](./docs/resources/iam_v1_group.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_group_membership](./docs/resources/iam_v1_group_membership.md):
    * Added: `region`, `status.group_member_metadata.region`
* Changed attributes for resource [nebius_iam_v1_invitation](./docs/resources/iam_v1_invitation.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v1_service_account](./docs/resources/iam_v1_service_account.md):
    * Added: `region`
* Changed attributes for resource [nebius_iam_v2_access_key](./docs/resources/iam_v2_access_key.md):
    * Added: `region`
* Changed attributes for resource [nebius_kms_v1_asymmetric_key](./docs/resources/kms_v1_asymmetric_key.md):
    * Added: `region`
* Changed attributes for resource [nebius_kms_v1_symmetric_key](./docs/resources/kms_v1_symmetric_key.md):
    * Added: `region`
* Changed attributes for resource [nebius_mk8s_v1_cluster](./docs/resources/mk8s_v1_cluster.md):
    * Added: `region`
* Changed attributes for resource [nebius_msp_mlflow_v1alpha1_cluster](./docs/resources/msp_mlflow_v1alpha1_cluster.md):
    * Added: `region`
* Changed attributes for resource [nebius_msp_postgresql_v1alpha1_cluster](./docs/resources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `region`
* Changed attributes for resource [nebius_mysterybox_v1_secret](./docs/resources/mysterybox_v1_secret.md):
    * Added: `region`
* Changed attributes for resource [nebius_registry_v1_registry](./docs/resources/registry_v1_registry.md):
    * Added: `region`
* Changed attributes for resource [nebius_secretstash_v1_secret](./docs/resources/secretstash_v1_secret.md):
    * Added: `region`
* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `region`
* Changed attributes for resource [nebius_storage_v1_transfer](./docs/resources/storage_v1_transfer.md):
    * Added: `region`
* Changed attributes for resource [nebius_tunnel_v1_tunnel](./docs/resources/tunnel_v1_tunnel.md):
    * Added: `region`
* Changed attributes for resource [nebius_vpc_v1_allocation](./docs/resources/vpc_v1_allocation.md):
    * Added: `region`
* Changed attributes for resource [nebius_vpc_v1_network](./docs/resources/vpc_v1_network.md):
    * Added: `region`
* Changed attributes for resource [nebius_vpc_v1_pool](./docs/resources/vpc_v1_pool.md):
    * Added: `region`
* Changed attributes for resource [nebius_vpc_v1_route_table](./docs/resources/vpc_v1_route_table.md):
    * Added: `region`
* Changed attributes for resource [nebius_vpc_v1_security_group](./docs/resources/vpc_v1_security_group.md):
    * Added: `region`
* Changed attributes for resource [nebius_vpc_v1_subnet](./docs/resources/vpc_v1_subnet.md):
    * Added: `region`
* Changed attributes for data source [nebius_ai_v1_endpoint](./docs/data-sources/ai_v1_endpoint.md):
    * Added: `region`
* Changed attributes for data source [nebius_billing_v1_pricing_policy](./docs/data-sources/billing_v1_pricing_policy.md):
    * Added: `region`
* Changed attributes for data source [nebius_compute_v1_disk](./docs/data-sources/compute_v1_disk.md):
    * Added: `region`
* Changed attributes for data source [nebius_compute_v1_disk_snapshot](./docs/data-sources/compute_v1_disk_snapshot.md):
    * Added: `region`
* Changed attributes for data source [nebius_compute_v1_filesystem](./docs/data-sources/compute_v1_filesystem.md):
    * Added: `region`
* Changed attributes for data source [nebius_compute_v1_gpu_cluster](./docs/data-sources/compute_v1_gpu_cluster.md):
    * Added: `region`
* Changed attributes for data source [nebius_compute_v1_image](./docs/data-sources/compute_v1_image.md):
    * Added: `region`
* Changed attributes for data source [nebius_compute_v1_instance](./docs/data-sources/compute_v1_instance.md):
    * Added: `region`
* Changed attributes for data source [nebius_compute_v1_nvl_instance_group](./docs/data-sources/compute_v1_nvl_instance_group.md):
    * Added: `region`
* Changed attributes for data source [nebius_dns_v1_zone](./docs/data-sources/dns_v1_zone.md):
    * Added: `region`
* Changed attributes for data source [nebius_iam_v1_auth_public_key](./docs/data-sources/iam_v1_auth_public_key.md):
    * Added: `region`
* Changed attributes for data source [nebius_iam_v1_federated_credentials](./docs/data-sources/iam_v1_federated_credentials.md):
    * Added: `region`
* Changed attributes for data source [nebius_iam_v1_federation](./docs/data-sources/iam_v1_federation.md):
    * Added: `region`
* Changed attributes for data source [nebius_iam_v1_group](./docs/data-sources/iam_v1_group.md):
    * Added: `region`
* Changed attributes for data source [nebius_iam_v1_service_account](./docs/data-sources/iam_v1_service_account.md):
    * Added: `region`
* Changed attributes for data source [nebius_iam_v2_access_key](./docs/data-sources/iam_v2_access_key.md):
    * Added: `region`
* Changed attributes for data source [nebius_iam_v2_tenant](./docs/data-sources/iam_v2_tenant.md):
    * Added: `region`
* Changed attributes for data source [nebius_kms_v1_asymmetric_key](./docs/data-sources/kms_v1_asymmetric_key.md):
    * Added: `region`
* Changed attributes for data source [nebius_kms_v1_symmetric_key](./docs/data-sources/kms_v1_symmetric_key.md):
    * Added: `region`
* Changed attributes for data source [nebius_mk8s_v1_cluster](./docs/data-sources/mk8s_v1_cluster.md):
    * Added: `region`
* Changed attributes for data source [nebius_msp_mlflow_v1alpha1_cluster](./docs/data-sources/msp_mlflow_v1alpha1_cluster.md):
    * Added: `region`
* Changed attributes for data source [nebius_msp_postgresql_v1alpha1_cluster](./docs/data-sources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `region`
* Changed attributes for data source [nebius_mysterybox_v1_secret](./docs/data-sources/mysterybox_v1_secret.md):
    * Added: `region`
* Changed attributes for data source [nebius_registry_v1_registry](./docs/data-sources/registry_v1_registry.md):
    * Added: `region`
* Changed attributes for data source [nebius_secretstash_v1_secret](./docs/data-sources/secretstash_v1_secret.md):
    * Added: `region`
* Changed attributes for data source [nebius_storage_v1_bucket](./docs/data-sources/storage_v1_bucket.md):
    * Added: `region`
* Changed attributes for data source [nebius_storage_v1_transfer](./docs/data-sources/storage_v1_transfer.md):
    * Added: `region`
* Changed attributes for data source [nebius_vpc_v1_allocation](./docs/data-sources/vpc_v1_allocation.md):
    * Added: `region`
* Changed attributes for data source [nebius_vpc_v1_default_network](./docs/data-sources/vpc_v1_default_network.md):
    * Added: `network.metadata.region`, `region`, `subnet.metadata.region`
* Changed attributes for data source [nebius_vpc_v1_network](./docs/data-sources/vpc_v1_network.md):
    * Added: `region`
* Changed attributes for data source [nebius_vpc_v1_pool](./docs/data-sources/vpc_v1_pool.md):
    * Added: `region`
* Changed attributes for data source [nebius_vpc_v1_route_table](./docs/data-sources/vpc_v1_route_table.md):
    * Added: `region`
* Changed attributes for data source [nebius_vpc_v1_security_group](./docs/data-sources/vpc_v1_security_group.md):
    * Added: `region`
* Changed attributes for data source [nebius_vpc_v1_subnet](./docs/data-sources/vpc_v1_subnet.md):
    * Added: `region`

## 0.6.96 (December 9, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.104`.

IMPROVEMENTS:

* Deprecated resources and data sources: [nebius_mysterybox_v1_secret](./docs/resources/mysterybox_v1_secret.md), [nebius_mysterybox_v1_secret_version](./docs/resources/mysterybox_v1_secret_version.md).
* Changed attributes for resource [nebius_compute_v1_nvl_instance_group](./docs/resources/compute_v1_nvl_instance_group.md):
    * Added: `status.maintenance_event_id`
* Changed attributes for resource [nebius_kms_v1_asymmetric_key](./docs/resources/kms_v1_asymmetric_key.md):
    * Added: `key_material_provisioning`, `status.has_ever_had_material`
* Changed attributes for resource [nebius_kms_v1_symmetric_key](./docs/resources/kms_v1_symmetric_key.md):
    * Added: `key_material_provisioning`, `status.has_ever_had_material`
* Changed attributes for resource [nebius_msp_postgresql_v1alpha1_cluster](./docs/resources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `status.backup_replication`
* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `read_optimized`
* Changed attributes for data source [nebius_compute_v1_nvl_instance_group](./docs/data-sources/compute_v1_nvl_instance_group.md):
    * Added: `status.maintenance_event_id`
* Changed attributes for data source [nebius_kms_v1_asymmetric_key](./docs/data-sources/kms_v1_asymmetric_key.md):
    * Added: `key_material_provisioning`, `status.has_ever_had_material`
* Changed attributes for data source [nebius_kms_v1_symmetric_key](./docs/data-sources/kms_v1_symmetric_key.md):
    * Added: `key_material_provisioning`, `status.has_ever_had_material`
* Changed attributes for data source [nebius_msp_postgresql_v1alpha1_cluster](./docs/data-sources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `status.backup_replication`
* Changed attributes for data source [nebius_storage_v1_bucket](./docs/data-sources/storage_v1_bucket.md):
    * Added: `read_optimized`

## 0.6.95 (December 7, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.103`.

## 0.6.94 (December 3, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.102`.

## 0.6.93 (December 2, 2026)

NOTES:

* Internal improvements.

## 0.6.92 (December 1, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.101`.

FEATURES:

* Added new resources and data sources: [nebius_logging_v1_stream](./docs/resources/logging_v1_stream.md), [nebius_secretstash_v1_secret](./docs/resources/secretstash_v1_secret.md), [nebius_secretstash_v1_secret_version](./docs/resources/secretstash_v1_secret_version.md).
* Added new data sources: [nebius_secretstash_v1_secret_payload_entry](./docs/data-sources/secretstash_v1_secret_payload_entry.md).
* Added new ephemeral resources: [nebius_secretstash_v1_secret_payload](./docs/ephemeral-resources/secretstash_v1_secret_payload.md), [nebius_secretstash_v1_secret_payload_entry](./docs/ephemeral-resources/secretstash_v1_secret_payload_entry.md).

IMPROVEMENTS:

* Changed attributes for resource [nebius_iam_v1_federation](./docs/resources/iam_v1_federation.md):
    * Added: `default_group_ids`
* Changed attributes for resource [nebius_mysterybox_v1_secret](./docs/resources/mysterybox_v1_secret.md):
    * Added: `kms_key_id`
* Changed attributes for data source [nebius_iam_v1_federation](./docs/data-sources/iam_v1_federation.md):
    * Added: `default_group_ids`
* Changed attributes for data source [nebius_mysterybox_v1_secret](./docs/data-sources/mysterybox_v1_secret.md):
    * Added: `kms_key_id`

## 0.6.91 (November 25, 2026)

NOTES:

* deps: Update `buf.build/go/protovalidate` from `v1.4.0` to `v1.4.1`.
* provider: Update Nebius Go SDK to `v0.2.100`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_msp_postgresql_v1alpha1_cluster](./docs/resources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `backup.replication_interval`, `backup.replication_regions`
* Changed attributes for data source [nebius_msp_postgresql_v1alpha1_cluster](./docs/data-sources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `backup.replication_interval`, `backup.replication_regions`

## 0.6.90 (November 24, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.99`.

## 0.6.89 (November 23, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.98`.

FEATURES:

* Added new resources and data sources: [nebius_ai_v1_endpoint](./docs/resources/ai_v1_endpoint.md).

## 0.6.88 (November 19, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.97`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_gpu_cluster](./docs/resources/compute_v1_gpu_cluster.md):
    * Became optional: `infiniband_fabric`

## 0.6.87 (November 18, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.96`.

## 0.6.86 (November 17, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.95`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `autoscaling.initial_node_count`
* Changed attributes for resource [nebius_mk8s_v1alpha1_node_group](./docs/resources/mk8s_v1alpha1_node_group.md):
    * Added: `autoscaling.initial_node_count`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `autoscaling.initial_node_count`
* Changed attributes for data source [nebius_mk8s_v1alpha1_node_group](./docs/data-sources/mk8s_v1alpha1_node_group.md):
    * Added: `autoscaling.initial_node_count`

## 0.6.85 (November 16, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.94`.

## 0.6.84 (November 11, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.93`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_msp_mlflow_v1alpha1_cluster](./docs/resources/msp_mlflow_v1alpha1_cluster.md):
    * Became optional: `network_id`
    * Became computed: `network_id`

## 0.6.83 (November 10, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.92`.

FEATURES:

* Added new data sources: [nebius_vpc_v1_default_network](./docs/data-sources/vpc_v1_default_network.md).

## 0.6.82 (November 9, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.91`.
* deps: Update `google.golang.org/grpc` from `v1.84.0` to `v1.85.0`.

## 0.6.81 (November 5, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.90`.

## 0.6.80 (November 4, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.89`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_cluster](./docs/resources/mk8s_v1_cluster.md):
    * Added: `control_plane.authentication`
* Changed attributes for resource [nebius_msp_postgresql_v1alpha1_cluster](./docs/resources/msp_postgresql_v1alpha1_cluster.md):
    * Became optional: `network_id`
    * Became computed: `network_id`
* Changed attributes for data source [nebius_mk8s_v1_cluster](./docs/data-sources/mk8s_v1_cluster.md):
    * Added: `control_plane.authentication`

## 0.6.79 (November 3, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.88`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_vpc_v1_network](./docs/resources/vpc_v1_network.md):
    * Added: `status.default`
* Changed attributes for resource [nebius_vpc_v1_subnet](./docs/resources/vpc_v1_subnet.md):
    * Added: `status.default`
* Changed attributes for data source [nebius_iam_v1_auth_public_key](./docs/data-sources/iam_v1_auth_public_key.md):
    * Became optional: `id`, `name`, `parent_id`
    * Became computed: `id`
* Changed attributes for data source [nebius_iam_v2_access_key](./docs/data-sources/iam_v2_access_key.md):
    * Became optional: `id`, `name`, `parent_id`
    * Became computed: `id`
* Changed attributes for data source [nebius_vpc_v1_network](./docs/data-sources/vpc_v1_network.md):
    * Added: `status.default`
* Changed attributes for data source [nebius_vpc_v1_subnet](./docs/data-sources/vpc_v1_subnet.md):
    * Added: `status.default`
* Changed attributes for data source [nebius_vpc_v1alpha1_network](./docs/data-sources/vpc_v1alpha1_network.md):
    * Added: `status.default`
* Changed attributes for data source [nebius_vpc_v1alpha1_subnet](./docs/data-sources/vpc_v1alpha1_subnet.md):
    * Added: `status.default`

## 0.6.78 (November 2, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.87`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.container_runtime`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.container_runtime`

## 0.6.77 (October 29, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.86`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_cluster](./docs/resources/mk8s_v1_cluster.md):
    * Became optional: `control_plane.subnet_id`
    * Became computed: `control_plane.subnet_id`

## 0.6.76 (October 28, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.85`.

## 0.6.75 (October 27, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.84`.

## 0.6.74 (October 26, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.83`.

## 0.6.73 (October 19, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.81`.

## 0.6.72 (October 19, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.80`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `last_access`
* Changed attributes for data source [nebius_storage_v1_bucket](./docs/data-sources/storage_v1_bucket.md):
    * Added: `last_access`

## 0.6.71 (October 15, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.79`.

## 0.6.70 (October 14, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.78`.

## 0.6.69 (October 13, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.77`.

## 0.6.68 (October 12, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.76`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Became optional: `network_interfaces.subnet_id`

## 0.6.67 (October 7, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.75`.

## 0.6.66 (October 6, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.74`.

## 0.6.65 (October 5, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.73`.

## 0.6.64 (October 1, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.72`.

## 0.6.63 (September 29, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.71`.
* deps: Update `google.golang.org/grpc` from `v1.83.2` to `v1.84.0`.

## 0.6.62 (September 28, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.70`.

## 0.6.61 (September 23, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.69`.

## 0.6.60 (September 22, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.68`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.follows_spot_price`, `template.on_demand`, `template.spot_pricing_policy`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.follows_spot_price`, `template.on_demand`, `template.spot_pricing_policy`

## 0.6.59 (September 21, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.67`.

FEATURES:

* Added new resources and data sources: [nebius_billing_v1_pricing_policy](./docs/resources/billing_v1_pricing_policy.md).

IMPROVEMENTS:

* Deprecated data sources: [nebius_iam_v1_project](./docs/data-sources/iam_v1_project.md), [nebius_iam_v1_tenant](./docs/data-sources/iam_v1_tenant.md).
* Changed [provider](docs/index.md) attributes:
    * Added: `disable_preflight_checks`
* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Added: `follows_spot_price`, `on_demand`, `spot_pricing_policy`
* Changed attributes for data source [nebius_compute_v1_instance](./docs/data-sources/compute_v1_instance.md):
    * Added: `follows_spot_price`, `on_demand`, `spot_pricing_policy`

BREAKING CHANGES:

* Removed resources and data sources: `nebius_monitoring_v1_recording_rule`.

## 0.6.58 (September 16, 2026)

BUG FIXES:

* Revert the provider code changes from v0.6.57 and restore Nebius Go SDK v0.2.65.

## 0.6.57 (September 16, 2026)

NOTES:

* deps: Update `buf.build/go/protovalidate` from `v1.3.0` to `v1.4.0`.
* provider: Update Nebius Go SDK to `v0.2.66`.
* deps: Update `google.golang.org/genproto/googleapis/rpc` from `v0.0.0-20260526163538-3dc84a4a5aaa` to `v0.0.0-20260819154853-08b0e4226688`.

## 0.6.56 (September 14, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.65`.

BREAKING CHANGES:

* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Removed: `follows_spot_price`, `on_demand`, `spot_pricing_policy`
* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.gpu_settings.dra`, `template.instance_metadata`
    * Removed: `template.follows_spot_price`, `template.on_demand`, `template.spot_pricing_policy`
    * Became computed: `template.gpu_settings`
* Changed attributes for resource [nebius_vpc_v1_network](./docs/resources/vpc_v1_network.md):
    * Removed: `status.default`
* Changed attributes for resource [nebius_vpc_v1_subnet](./docs/resources/vpc_v1_subnet.md):
    * Removed: `status.default`
* Changed attributes for data source [nebius_compute_v1_instance](./docs/data-sources/compute_v1_instance.md):
    * Removed: `follows_spot_price`, `on_demand`, `spot_pricing_policy`
* Changed attributes for data source [nebius_iam_v1_project](./docs/data-sources/iam_v1_project.md):
    * Removed: `status.generation`
* Changed attributes for data source [nebius_iam_v1_tenant](./docs/data-sources/iam_v1_tenant.md):
    * Removed: `status.generation`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.gpu_settings.dra`, `template.instance_metadata`
    * Removed: `template.follows_spot_price`, `template.on_demand`, `template.spot_pricing_policy`
* Changed attributes for data source [nebius_vpc_v1_network](./docs/data-sources/vpc_v1_network.md):
    * Removed: `status.default`
* Changed attributes for data source [nebius_vpc_v1_subnet](./docs/data-sources/vpc_v1_subnet.md):
    * Removed: `status.default`

## 0.6.55 (September 10, 2026)

NOTES:

* deps: Update `github.com/grpc-ecosystem/go-grpc-middleware/v2` from `v2.3.3` to `v2.3.4`.
* provider: Update Nebius Go SDK to `v0.2.64`.

IMPROVEMENTS:

* Changed attributes for data source [nebius_monitoring_v1_recording_rule](./docs/data-sources/monitoring_v1_recording_rule.md):
    * Became optional: `id`, `name`, `parent_id`
    * Became computed: `id`

## 0.6.54 (September 8, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.63`.

FEATURES:

* Added new resources and data sources: [nebius_monitoring_v1_recording_rule](./docs/resources/monitoring_v1_recording_rule.md).

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Added: `follows_spot_price`, `on_demand`, `spot_pricing_policy`
* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.follows_spot_price`, `template.on_demand`, `template.spot_pricing_policy`
* Changed attributes for data source [nebius_compute_v1_instance](./docs/data-sources/compute_v1_instance.md):
    * Added: `follows_spot_price`, `on_demand`, `spot_pricing_policy`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.follows_spot_price`, `template.on_demand`, `template.spot_pricing_policy`

## 0.6.53 (September 7, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.62`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `filesystem_bucket`, `status.bucket_type`
* Changed attributes for data source [nebius_storage_v1_bucket](./docs/data-sources/storage_v1_bucket.md):
    * Added: `filesystem_bucket`, `status.bucket_type`

## 0.6.52 (September 3, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.61`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.boot_disk.disk_encryption`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.boot_disk.disk_encryption`

## 0.6.51 (September 2, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.60`.
* deps: Update `google.golang.org/grpc` from `v1.83.0` to `v1.83.2`.

## 0.6.50 (September 1, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.59`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Became optional: `template.gpu_settings.drivers_preset`

## 0.6.49 (August 31, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.58`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_tunnel_v1_tunnel](./docs/resources/tunnel_v1_tunnel.md):
    * Added: `status.connection_state`
* Changed attributes for data source [nebius_tunnel_v1_tunnel](./docs/data-sources/tunnel_v1_tunnel.md):
    * Added: `status.connection_state`

## 0.6.48 (August 27, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.57`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_storage_v1_inventory](./docs/resources/storage_v1_inventory.md):
    * Added: `status.error_code`, `status.last_success`
* Changed attributes for data source [nebius_storage_v1_inventory](./docs/data-sources/storage_v1_inventory.md):
    * Added: `status.error_code`, `status.last_success`

## 0.6.47 (August 26, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.56`.

IMPROVEMENTS:

* Changed attributes for data source [nebius_registry_v1_registry](./docs/data-sources/registry_v1_registry.md):
    * Became optional: `id`, `name`, `parent_id`
    * Became computed: `id`

## 0.6.46 (August 25, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.55`.
* deps: Update `github.com/osteele/liquid` from `v1.8.1` to `v1.9.2`.
* deps: Update `github.com/stretchr/testify` from `v1.11.1` to `v1.12.1`.
* deps: Update `google.golang.org/protobuf` from `v1.36.11` to `v1.36.12`.

FEATURES:

* Added new resources and data sources: [nebius_storage_v1_inventory](./docs/resources/storage_v1_inventory.md).

IMPROVEMENTS:

* Changed attributes for resource [nebius_tunnel_v1_tunnel](./docs/resources/tunnel_v1_tunnel.md):
    * Added: `status.services`
* Changed attributes for data source [nebius_tunnel_v1_tunnel](./docs/data-sources/tunnel_v1_tunnel.md):
    * Added: `status.services`

## 0.6.45 (August 24, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.54`.

## 0.6.44 (August 19, 2026)

NOTES:

* deps: Update `buf.build/go/protovalidate` from `v1.2.0` to `v1.3.0`.
* provider: Update Nebius Go SDK to `v0.2.53`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_vpc_v1_subnet](./docs/resources/vpc_v1_subnet.md):
    * Added: `status.default`
* Changed attributes for data source [nebius_iam_v1_project](./docs/data-sources/iam_v1_project.md):
    * Added: `status.generation`
* Changed attributes for data source [nebius_iam_v1_tenant](./docs/data-sources/iam_v1_tenant.md):
    * Added: `status.generation`
* Changed attributes for data source [nebius_vpc_v1_subnet](./docs/data-sources/vpc_v1_subnet.md):
    * Added: `status.default`

## 0.6.43 (August 18, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.52`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_vpc_v1_network](./docs/resources/vpc_v1_network.md):
    * Added: `status.default`
* Changed attributes for data source [nebius_vpc_v1_network](./docs/data-sources/vpc_v1_network.md):
    * Added: `status.default`

## 0.6.42 (August 13, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.51`.

## 0.6.41 (August 12, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.50`.

## 0.6.40 (August 11, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.49`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `status.insecure_endpoint`
* Changed attributes for data source [nebius_storage_v1_bucket](./docs/data-sources/storage_v1_bucket.md):
    * Added: `status.insecure_endpoint`

## 0.6.39 (August 10, 2026)

NOTES:

* deps: Update `github.com/hashicorp/terraform-plugin-log` from `v0.10.0` to `v0.11.0`.
* provider: Update Nebius Go SDK to `v0.2.48`.

## 0.6.38 (August 6, 2026)

NOTES:

* deps: Update `google.golang.org/genproto/googleapis/rpc` from `v0.0.0-20260414002931-afd174a4e478` to `v0.0.0-20260526163538-3dc84a4a5aaa`.
* deps: Update `google.golang.org/grpc` from `v1.82.1` to `v1.83.0`.

## 0.6.37 (August 4, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.47`.

IMPROVEMENTS:

* Changed attributes for data source [nebius_compute_v1_image](./docs/data-sources/compute_v1_image.md):
    * Added: `unsupported_presets`

## 0.6.36 (August 3, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.46`.

IMPROVEMENTS:

* Changed [provider](docs/index.md) attributes:
    * Added: `default_labels`
* Changed attributes for resource [nebius_applications_v1alpha1_k8s_release](./docs/resources/applications_v1alpha1_k8s_release.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_capacity_v1_capacity_allowance](./docs/resources/capacity_v1_capacity_allowance.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_compute_v1_disk](./docs/resources/compute_v1_disk.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_compute_v1_disk_snapshot](./docs/resources/compute_v1_disk_snapshot.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_compute_v1_filesystem](./docs/resources/compute_v1_filesystem.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_compute_v1_gpu_cluster](./docs/resources/compute_v1_gpu_cluster.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_compute_v1_nvl_instance_group](./docs/resources/compute_v1_nvl_instance_group.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_dns_v1_record](./docs/resources/dns_v1_record.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_dns_v1_zone](./docs/resources/dns_v1_zone.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_access_permit](./docs/resources/iam_v1_access_permit.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_auth_public_key](./docs/resources/iam_v1_auth_public_key.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_federated_credentials](./docs/resources/iam_v1_federated_credentials.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_federation](./docs/resources/iam_v1_federation.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_federation_certificate](./docs/resources/iam_v1_federation_certificate.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_group](./docs/resources/iam_v1_group.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_group_membership](./docs/resources/iam_v1_group_membership.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_invitation](./docs/resources/iam_v1_invitation.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v1_service_account](./docs/resources/iam_v1_service_account.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v2_access_key](./docs/resources/iam_v2_access_key.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_iam_v2_project](./docs/resources/iam_v2_project.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_kms_v1_asymmetric_key](./docs/resources/kms_v1_asymmetric_key.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_kms_v1_symmetric_key](./docs/resources/kms_v1_symmetric_key.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_mk8s_v1_cluster](./docs/resources/mk8s_v1_cluster.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_mk8s_v1alpha1_cluster](./docs/resources/mk8s_v1alpha1_cluster.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_mk8s_v1alpha1_node_group](./docs/resources/mk8s_v1alpha1_node_group.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_msp_mlflow_v1alpha1_cluster](./docs/resources/msp_mlflow_v1alpha1_cluster.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_msp_postgresql_v1alpha1_cluster](./docs/resources/msp_postgresql_v1alpha1_cluster.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_mysterybox_v1_secret](./docs/resources/mysterybox_v1_secret.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_mysterybox_v1_secret_version](./docs/resources/mysterybox_v1_secret_version.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_quotas_v1_quota_allowance](./docs/resources/quotas_v1_quota_allowance.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_registry_v1_registry](./docs/resources/registry_v1_registry.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_storage_v1_transfer](./docs/resources/storage_v1_transfer.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_storage_v1alpha1_transfer](./docs/resources/storage_v1alpha1_transfer.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_tunnel_v1_tunnel](./docs/resources/tunnel_v1_tunnel.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_allocation](./docs/resources/vpc_v1_allocation.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_network](./docs/resources/vpc_v1_network.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_pool](./docs/resources/vpc_v1_pool.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_route](./docs/resources/vpc_v1_route.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_route_table](./docs/resources/vpc_v1_route_table.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_security_group](./docs/resources/vpc_v1_security_group.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_security_rule](./docs/resources/vpc_v1_security_rule.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1_subnet](./docs/resources/vpc_v1_subnet.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`
* Changed attributes for resource [nebius_vpc_v1alpha1_allocation](./docs/resources/vpc_v1alpha1_allocation.md):
    * Added: `labels_all`
    * Became optional: `parent_id`
    * Became computed: `parent_id`

## 0.6.35 (July 29, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.45`.

## 0.6.34 (July 28, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.44`.

## 0.6.33 (July 27, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.43`.

## 0.6.32 (July 23, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.42`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Added: `status.network_interfaces.security_groups`
* Changed attributes for data source [nebius_compute_v1_instance](./docs/data-sources/compute_v1_instance.md):
    * Added: `status.network_interfaces.security_groups`

## 0.6.31 (July 22, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.41`.

## 0.6.30 (July 21, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.40`.

## 0.6.29 (July 20, 2026)

NOTES:

* deps: Update `google.golang.org/grpc` from `v1.82.0` to `v1.82.1`.

## 0.6.28 (July 16, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.39`.

FEATURES:

* Added new resources and data sources: [nebius_capacity_v1_capacity_allowance](./docs/resources/capacity_v1_capacity_allowance.md).

## 0.6.27 (July 14, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.38`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_disk](./docs/resources/compute_v1_disk.md):
    * Added: `source_snapshot_id`
* Changed attributes for data source [nebius_compute_v1_disk](./docs/data-sources/compute_v1_disk.md):
    * Added: `source_snapshot_id`
* Changed attributes for data source [nebius_compute_v1_instance](./docs/data-sources/compute_v1_instance.md):
    * Added: `boot_disk.managed_disk.spec.source_snapshot_id`, `secondary_disks.managed_disk.spec.source_snapshot_id`

BREAKING CHANGES:

* Changed attributes for resource [nebius_compute_v1_instance](./docs/resources/compute_v1_instance.md):
    * Added: `boot_disk.managed_disk.spec.source_snapshot_id`, `secondary_disks.managed_disk.spec.source_snapshot_id`
    * Became required: `boot_disk`

## 0.6.26 (July 8, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.37`.

IMPROVEMENTS:

* Changed attributes for data source [nebius_compute_v1_image](./docs/data-sources/compute_v1_image.md):
    * Added: `source_disk_snapshot_id`

## 0.6.25 (July 7, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.36`.
* deps: Update `google.golang.org/genproto/googleapis/rpc` from `v0.0.0-20260319201613-d00831a3d3e7` to `v0.0.0-20260414002931-afd174a4e478`.
* deps: Update `google.golang.org/grpc` from `v1.81.1` to `v1.82.0`.

## 0.6.24 (July 6, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.35`.

FEATURES:

* Added new resources and data sources: [nebius_compute_v1_disk_snapshot](./docs/resources/compute_v1_disk_snapshot.md).

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_disk](./docs/resources/compute_v1_disk.md):
    * Added: `status.lock_state.snapshots`
* Changed attributes for data source [nebius_compute_v1_disk](./docs/data-sources/compute_v1_disk.md):
    * Added: `status.lock_state.snapshots`

## 0.6.23 (July 2, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.34`.

## 0.6.22 (June 29, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.33`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.nvlink`
* Changed attributes for resource [nebius_vpc_v1_subnet](./docs/resources/vpc_v1_subnet.md):
    * Added: `status.ipv4_private_pools`, `status.ipv4_public_pools`
    * Deprecated: `status.ipv4_private_cidrs`, `status.ipv4_public_cidrs`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.nvlink`
* Changed attributes for data source [nebius_vpc_v1_subnet](./docs/data-sources/vpc_v1_subnet.md):
    * Added: `status.ipv4_private_pools`, `status.ipv4_public_pools`
    * Deprecated: `status.ipv4_private_cidrs`, `status.ipv4_public_cidrs`

## 0.6.21 (June 25, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.32`.

FEATURES:

* Added new resources and data sources: [nebius_tunnel_v1_tunnel](./docs/resources/tunnel_v1_tunnel.md).

## 0.6.20 (June 24, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.31`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_storage_v1_transfer](./docs/resources/storage_v1_transfer.md):
    * Added: `enable_deletes_in_destination`, `status.last_iteration.objects_deleted_count`
* Changed attributes for data source [nebius_storage_v1_transfer](./docs/data-sources/storage_v1_transfer.md):
    * Added: `enable_deletes_in_destination`, `status.last_iteration.objects_deleted_count`

## 0.6.19 (June 23, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.30`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_nvl_instance_group](./docs/resources/compute_v1_nvl_instance_group.md):
    * Added: `size`
* Changed attributes for data source [nebius_compute_v1_nvl_instance_group](./docs/data-sources/compute_v1_nvl_instance_group.md):
    * Added: `size`

## 0.6.18 (June 22, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.29`.

IMPROVEMENTS:

* Changed [provider](docs/index.md) attributes:
    * Added: `impersonate_service_account_id`
* Changed attributes for resource [nebius_kms_v1_symmetric_key](./docs/resources/kms_v1_symmetric_key.md):
    * Became computed: `rotation_period`

## 0.6.17 (June 18, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.28`.

## 0.6.16 (June 16, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.27`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_mk8s_v1_cluster](./docs/resources/mk8s_v1_cluster.md):
    * Added: `control_plane.endpoints.public_endpoint.allowed_cidrs`
* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.network_interfaces.security_groups`
* Changed attributes for data source [nebius_mk8s_v1_cluster](./docs/data-sources/mk8s_v1_cluster.md):
    * Added: `control_plane.endpoints.public_endpoint.allowed_cidrs`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.network_interfaces.security_groups`

## 0.6.15 (June 15, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.26`.

FEATURES:

* Added new resources and data sources: [nebius_kms_v1_asymmetric_key](./docs/resources/kms_v1_asymmetric_key.md), [nebius_kms_v1_symmetric_key](./docs/resources/kms_v1_symmetric_key.md).

## 0.6.14 (June 11, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.25`.

FEATURES:

* Added new resources: [nebius_dns_v1_record](./docs/resources/dns_v1_record.md), [nebius_dns_v1_zone](./docs/resources/dns_v1_zone.md).

IMPROVEMENTS:

* Changed attributes for resource [nebius_vpc_v1_route](./docs/resources/vpc_v1_route.md):
    * Added: `status.priority`
* Changed attributes for data source [nebius_vpc_v1_route](./docs/data-sources/vpc_v1_route.md):
    * Added: `status.priority`

## 0.6.13 (June 9, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.24`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_vpc_v1_allocation](./docs/resources/vpc_v1_allocation.md):
    * Added: `status.assignment.network_interface.type`
* Changed attributes for resource [nebius_vpc_v1alpha1_allocation](./docs/resources/vpc_v1alpha1_allocation.md):
    * Added: `status.assignment.network_interface.type`
* Changed attributes for data source [nebius_vpc_v1_allocation](./docs/data-sources/vpc_v1_allocation.md):
    * Added: `status.assignment.network_interface.type`
* Changed attributes for data source [nebius_vpc_v1alpha1_allocation](./docs/data-sources/vpc_v1alpha1_allocation.md):
    * Added: `status.assignment.network_interface.type`

## 0.6.12 (June 4, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.22`.

IMPROVEMENTS:

* Changed attributes for resource [nebius_compute_v1_disk](./docs/resources/compute_v1_disk.md):
    * Added: `status.managed_by`
* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `template.max_pods`
* Changed attributes for data source [nebius_compute_v1_disk](./docs/data-sources/compute_v1_disk.md):
    * Added: `status.managed_by`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `template.max_pods`

## 0.6.11 (June 3, 2026)

NOTES:

* Internal improvements.

## 0.6.10 (June 2, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.21`.

## 0.6.9 (June 1, 2026)

NOTES:

* Internal improvements.

## 0.6.8 (May 28, 2026)

NOTES:

* changelog: Add versioned changelog entries for recent Terraform Registry releases.
* release: Added release-notes extraction and appending.
* provider: Update Nebius Go SDK to `v0.2.20`.
* deps: Update `google.golang.org/grpc` from `v1.81.0` to `v1.81.1`.

IMPROVEMENTS:


* Changed attributes for resource [nebius_mk8s_v1_node_group](./docs/resources/mk8s_v1_node_group.md):
    * Added: `status.strategy`
* Changed attributes for resource [nebius_storage_v1_bucket](./docs/resources/storage_v1_bucket.md):
    * Added: `lifecycle_configuration.rules.filter.tags`
* Changed attributes for data source [nebius_mk8s_v1_node_group](./docs/data-sources/mk8s_v1_node_group.md):
    * Added: `status.strategy`
* Changed attributes for data source [nebius_storage_v1_bucket](./docs/data-sources/storage_v1_bucket.md):
    * Added: `lifecycle_configuration.rules.filter.tags`

BREAKING CHANGES:

* Removed resources and data sources: `nebius_compute_v1alpha1_disk`, `nebius_compute_v1alpha1_filesystem`, `nebius_compute_v1alpha1_gpu_cluster`, `nebius_compute_v1alpha1_instance`.
* Removed data sources: `nebius_compute_v1alpha1_image`.

## 0.6.7 (May 20, 2026)

NOTES:

* provider: Update Nebius Go SDK to `v0.2.17` [GH-26]
* docs: Remove the completed post-publication checklist from the public repository [GH-24]
* ci: Add workflow failure notifications for release, test, and sync auto-approval workflows [GH-25]
* ci: Run the main test workflow nightly and limit Terraform prerelease matrix checks to pull requests [GH-25]

## 0.6.6 (May 19, 2026)

NOTES:

* provider: Publish signed release assets for HashiCorp Terraform Registry ingestion [GH-23]

FEATURES:

* **New Resource:** `nebius_compute_v1_nvl_instance_group` [GH-23]
* **New Data Source:** `nebius_compute_v1_nvl_instance_group` [GH-23]

IMPROVEMENTS:

* resource/compute_v1_instance: Add `nvl_instance_group_id` for associating VMs with NVLink instance groups [GH-23]
* resource/compute_v1_instance: Mark preemptible `priority` as deprecated [GH-23]
* resource/mk8s_v1_cluster: Expose aggregated status events [GH-23]
* resource/storage_v1_bucket: Add the `FILESYSTEM` storage class [GH-23]
* resource/vpc_v1_route: Expose route type information for static and redistributed routes [GH-23]
* ci: Add Go tests, generated documentation checks, Terraform Registry documentation validation, and E2E test workflows [GH-17]
* ci: Enable auto-approval workflow for generated sync pull requests [GH-18]
* release: Enable the signed GoReleaser publishing workflow and manual release dispatch [GH-22]
