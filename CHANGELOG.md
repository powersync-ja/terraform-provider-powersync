# Changelog

## [0.1.4](https://github.com/powersync-ja/terraform-provider-powersync/compare/v0.1.3...v0.1.4) (2026-07-02)


### Bug Fixes

* update PowerSync dashboard link in documentation and README for clarity ([4565d57](https://github.com/powersync-ja/terraform-provider-powersync/commit/4565d57127bb02d04637619bc9d6ceec410142a5))

## [0.1.3](https://github.com/powersync-ja/terraform-provider-powersync/compare/v0.1.2...v0.1.3) (2026-06-25)


### Bug Fixes

* update instance resource to handle 'provisioned' state more reliably, avoiding phantom drift by recording deploy-time values ([ccacbbb](https://github.com/powersync-ja/terraform-provider-powersync/commit/ccacbbb5ff51e2df5a90a0920ade819db85c60d6))
* used terraform-plugin-framework-validators for some schema validation, and refine Supabase connection guide ([3cbc5fa](https://github.com/powersync-ja/terraform-provider-powersync/commit/3cbc5fae168fed665f0b761bc9c3bd908a39842b))

## [0.1.2](https://github.com/powersync-ja/terraform-provider-powersync/compare/v0.1.1...v0.1.2) (2026-06-03)


### Bug Fixes

* update PAT token and provider version in documentation and examples to reflect correct naming convention ([cee2a9e](https://github.com/powersync-ja/terraform-provider-powersync/commit/cee2a9e0ec6b75ed9aa30d84ded4535b76ff79eb))

## [0.1.1](https://github.com/powersync-ja/terraform-provider-powersync/compare/v0.1.0...v0.1.1) (2026-06-03)


### Bug Fixes

* correct Terraform Registry badge link format in README.md ([557f278](https://github.com/powersync-ja/terraform-provider-powersync/commit/557f278c2565caa6d7cda819b9752851223cbe7c))
* update provider address and configuration to reflect new naming convention ([b7301bd](https://github.com/powersync-ja/terraform-provider-powersync/commit/b7301bd3a9043c42f325862a15499e98806a5bb1))

## 0.1.0 (2026-06-02)


### Features

* add initial Terraform provider structure with example .env, README, and documentation ([810cbbe](https://github.com/powersync-ja/terraform-provider-powersync/commit/810cbbec3eab501cfb19bb251f6e73ad39bf1b8d))
* add instance management functionality and update .gitignore ([8f4414e](https://github.com/powersync-ja/terraform-provider-powersync/commit/8f4414ee01ab859702c461af69766c8915db7829))
* add Instances data source and ListInstances method for lightweight instance summaries ([8e565e4](https://github.com/powersync-ja/terraform-provider-powersync/commit/8e565e4bf77187e8e3f384f7cdc1b591ec547e6d))
* implement instance and projects data sources with pagination support ([c5791b2](https://github.com/powersync-ja/terraform-provider-powersync/commit/c5791b2fc78e3613d6313fc6d2a822b8cc031623))
* initial setup ([547a4f5](https://github.com/powersync-ja/terraform-provider-powersync/commit/547a4f59def9fdbf0c711ac89f799bf0168e962b))
* initial Terraform provider release ([c3ec2aa](https://github.com/powersync-ja/terraform-provider-powersync/commit/c3ec2aa5cecdb7f4baba2b6a1ce65d8c090ac376))
* introduce Project resource management with create, read, update, and delete operations ([00c0906](https://github.com/powersync-ja/terraform-provider-powersync/commit/00c09060de6d5bf7199044087518f50f9a57c0fa))
* Organization and Project data sources are working ([4e4e3ca](https://github.com/powersync-ja/terraform-provider-powersync/commit/4e4e3cae643a64d4839959b1d15254f196c3510e))
