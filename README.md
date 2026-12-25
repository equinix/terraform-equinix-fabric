# terraform-equinix-fabric
[![Maintainer](https://img.shields.io/badge/maintained%20by-equinix-red?style=flat-square)](https://www.equinix.com/)
[![License](https://img.shields.io/github/license/equinix/terraform-equinix-fabric?style=flat-square)](LICENSE)
[![Release](https://img.shields.io/github/v/release/equinix/terraform-equinix-fabric?style=flat-square)](https://github.com/equinix/terraform-equinix-fabric/releases)
[![Terraform version](https://img.shields.io/badge/terraform-%3E%3D1.5.4-623CE4.svg?style=flat-square&logo=terraform)](https://github.com/hashicorp/terraform)
[![Terraform registry](https://img.shields.io/badge/terraform-registry-623CE4.svg?style=flat-square&logo=terraform)](https://registry.terraform.io/modules/equinix/fabric/equinix/latest)

> This is an empty module that houses multiple submodules for Equinix Fabric Terraform usage. Please view the Submodules
> and the Examples in this module's registry to view details on what they are and how to leverage them.

## Equinix Fabric Developer Documentation

To see the documentation for the APIs that the Fabric Terraform Provider is built on
and to learn how to procure your own Client_Id and Client_Secret follow the link below:
[Equinix Fabric Developer Portal](https://developer.equinix.com/docs?page=/dev-docs/fabric/overview)

## Modules

This repository consists of a collection of modules that will accelerate your adoption of Equinix Terraform for Fabric use cases.
Each module is fully independent and it is dedicated to be used as its own module. They are placed here for organization of
all of Fabric's use cases as well as efficient discovery and selection of the product offerings outside of the base Fabric
Data Sources and Resources.

Each module has:

* Terraform source code to be used as a module
* README.md file containing instructions and specific notes to work with the module

## Examples

Each example is a specific use case in Equinix Fabric that the specific sub-module can be used for. Each example has the following:

* Terraform code leveraging the module for a simple use case
* Example definition of .tfvars file
* README.md explaining multiple ways the example can be leveraged.
