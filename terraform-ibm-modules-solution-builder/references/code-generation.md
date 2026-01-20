# Code Generation Guidelines

Comprehensive guidelines for generating high-quality Terraform configurations using Terraform IBM Modules.

## Table of Contents

1. [Core Principles](#core-principles)
2. [Module Verification](#module-verification)
3. [Configuration Structure](#configuration-structure)
4. [Provider Configuration](#provider-configuration)
5. [Variable Management](#variable-management)
6. [Output Management](#output-management)
7. [Module Composition](#module-composition)
8. [Comments and Documentation](#comments-and-documentation)

## Quick Checklist

Before delivering any Terraform configuration, verify:

- [ ] All modules verified to exist via search or module index
- [ ] Module versions pinned to specific versions
- [ ] Complete file set: main.tf, variables.tf, outputs.tf, provider.tf, version.tf, README.md
- [ ] All required variables defined with types and descriptions
- [ ] Sensitive variables marked as sensitive
- [ ] terraform init runs successfully
- [ ] terraform validate passes
- [ ] Only requested features included (no scope creep)
- [ ] Meaningful comments explaining configuration
- [ ] README includes usage instructions

---

## Core Principles

### 1. Generate Complete Working Logic

Always generate complete, deployable Terraform configurations:

- All required files (main.tf, variables.tf, outputs.tf, provider.tf, version.tf)
- All necessary provider configurations
- All required variables with proper types and descriptions
- All relevant outputs
- Proper version constraints

### 2. Follow Module Example Patterns

Use module examples as templates:

- Study how examples structure configurations
- Follow provider setup patterns from examples
- Use similar variable naming conventions
- Apply consistent formatting and organization

### 3. Ensure Proper Versioning

Pin module versions for stability:

```terraform
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"  # Always pin to specific version
  # ...
}
```

### 4. Include Meaningful Comments

Explain purpose and configuration:

```terraform
# Create VPC with 3 subnets across availability zones
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"

  # VPC configuration
  vpc_name = var.vpc_name
  region   = var.region

  # Subnet configuration for multi-zone deployment
  subnets = {
    zone-1 = {
      name = "${var.vpc_name}-subnet-1"
      cidr = "10.10.10.0/24"
      zone = "${var.region}-1"
    }
    # Additional subnets...
  }
}
```

### 5. Stay Focused on Requirements

Avoid adding unrequested features:

- Don't add user_data blocks unless requested
- Don't add monitoring/logging unless asked
- Don't add security groups beyond basic requirements
- Don't implement backup strategies unless specified

### 6. Generate Vanilla Terraform

Create straightforward configurations:

- Standard `.tf` files
- README.md for documentation
- Optional: template tfvars file
- No scripts, Makefiles, or automation tools unless requested

---

## Module Verification

**CRITICAL**: Always verify modules exist before using them

### Verification Workflow

1. **Search for modules**:

```
search_modules("vpc")
```

1. **Verify results**:

- Confirm module exists in search results
- Note exact module ID
- Check version availability

1. **Use ONLY verified modules**:

```terraform
# CORRECT - Verified module
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"
}

# WRONG - Hallucinated module
module "log_analysis" {
  source  = "terraform-ibm-modules/log-analysis/ibm"  # Does not exist!
  version = "1.9.2"
}
```

1. **Get module details**:

```
get_module_details("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
```

1. **Generate code with confidence**

### Common Verification Mistakes

❌ **Assuming similar modules exist**:

```terraform
# Seeing cloud-monitoring exists, assuming log-analysis exists
# WRONG - Always verify first
```

❌ **Using modules from training data**:

```terraform
# Using modules from outdated documentation
# WRONG - Always verify current availability
```

❌ **Inferring version numbers**:

```terraform
# Assuming version 2.0.0 exists because 1.0.0 does
# WRONG - Verify exact versions available
```

✅ **Correct approach**:

1. Search or check module index
2. Verify module exists
3. Use exact module ID from results
4. Get details to verify interface
5. Generate code

---

## Configuration Structure

### Standard File Organization

```
terraform-project/
├── main.tf           # Primary resource definitions
├── variables.tf      # Input variable declarations
├── outputs.tf        # Output value declarations
├── provider.tf       # Provider configuration
├── version.tf        # Terraform and provider version constraints
├── terraform.tfvars.template  # Example variable values (optional)
└── README.md         # Documentation
```

### main.tf Structure

```terraform
##############################################################################
# VPC Module
##############################################################################

module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"

  vpc_name = var.vpc_name
  region   = var.region
  # Additional configuration...
}

##############################################################################
# Security Group Module
##############################################################################

module "security_group" {
  source  = "terraform-ibm-modules/security-group/ibm"
  version = "2.7.0"

  vpc_id = module.vpc.vpc_id
  # Additional configuration...
}
```

---

## Provider Configuration

### provider.tf

```terraform
##############################################################################
# IBM Cloud Provider Configuration
##############################################################################

provider "ibm" {
  ibmcloud_api_key = var.ibmcloud_api_key # pragma: allowlist secret
  region           = var.region
}
```

### version.tf

```terraform
##############################################################################
# Terraform Version Constraints
##############################################################################

terraform {
  required_version = ">= 1.3.0"

  required_providers {
    ibm = {
      source  = "IBM-Cloud/ibm"
      version = ">= 1.60.0, < 2.0.0"
    }
  }
}
```

---

## Variable Management

### Variable Declaration Best Practices

```terraform
##############################################################################
# Required Variables
##############################################################################

variable "ibmcloud_api_key" {
  description = "IBM Cloud API key for authentication"
  type        = string
  sensitive   = true
}

variable "region" {
  description = "IBM Cloud region where resources will be deployed"
  type        = string

  validation {
    condition     = can(regex("^(us-south|us-east|eu-gb|eu-de|jp-tok|au-syd)$", var.region))
    error_message = "Region must be a valid IBM Cloud region."
  }
}

##############################################################################
# Optional Variables with Defaults
##############################################################################

variable "vpc_name" {
  description = "Name of the VPC to create"
  type        = string
  default     = "my-vpc"
}

variable "tags" {
  description = "List of tags to apply to resources"
  type        = list(string)
  default     = []
}
```

### Variable Types

```terraform
# String
variable "name" {
  type = string
}

# Number
variable "worker_count" {
  type = number
}

# Boolean
variable "enable_feature" {
  type = bool
}

# List
variable "zones" {
  type = list(string)
}

# Map
variable "subnet_config" {
  type = map(object({
    cidr = string
    zone = string
  }))
}

# Object
variable "cluster_config" {
  type = object({
    name    = string
    version = string
    workers = number
  })
}
```

---

## Output Management

### Output Declaration Best Practices

```terraform
##############################################################################
# VPC Outputs
##############################################################################

output "vpc_id" {
  description = "ID of the created VPC"
  value       = module.vpc.vpc_id
}

output "vpc_crn" {
  description = "CRN of the created VPC"
  value       = module.vpc.vpc_crn
}

output "subnet_ids" {
  description = "Map of subnet names to subnet IDs"
  value       = module.vpc.subnet_ids
}

##############################################################################
# Cluster Outputs
##############################################################################

output "cluster_id" {
  description = "ID of the OpenShift cluster"
  value       = module.cluster.cluster_id
}

output "cluster_ingress_hostname" {
  description = "Ingress hostname for the cluster"
  value       = module.cluster.ingress_hostname
}

##############################################################################
# Sensitive Outputs
##############################################################################

output "cluster_admin_password" {
  description = "Admin password for the cluster"
  value       = module.cluster.admin_password
  sensitive   = true
}
```

---

## Module Composition

### Passing Values Between Modules

```terraform
# VPC module creates the network
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"

  vpc_name = var.vpc_name
  region   = var.region
}

# Security group uses VPC ID from vpc module
module "security_group" {
  source  = "terraform-ibm-modules/security-group/ibm"
  version = "2.7.0"

  vpc_id = module.vpc.vpc_id  # Reference vpc module output
  name   = "${var.vpc_name}-sg"
}

# Cluster uses VPC ID and subnet IDs from vpc module
module "cluster" {
  source  = "terraform-ibm-modules/base-ocp-vpc/ibm"
  version = "3.62.0"

  vpc_id     = module.vpc.vpc_id           # Reference vpc module output
  subnet_ids = module.vpc.subnet_ids       # Reference vpc module output
  region     = var.region
}
```

### Dependency Management

```terraform
# Explicit dependency when needed
module "cluster" {
  source  = "terraform-ibm-modules/base-ocp-vpc/ibm"
  version = "3.62.0"

  # Implicit dependency through output reference
  vpc_id = module.vpc.vpc_id

  # Explicit dependency when no output reference exists
  depends_on = [module.security_group]
}
```

---

## Comments and Documentation

### Inline Comments

```terraform
# Create VPC with multi-zone subnets for high availability
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"

  vpc_name = var.vpc_name
  region   = var.region

  # Configure 3 subnets across availability zones
  # Each subnet uses /24 CIDR for 256 IP addresses
  subnets = {
    zone-1 = {
      name = "${var.vpc_name}-subnet-1"
      cidr = "10.10.10.0/24"
      zone = "${var.region}-1"
    }
    zone-2 = {
      name = "${var.vpc_name}-subnet-2"
      cidr = "10.10.20.0/24"
      zone = "${var.region}-2"
    }
    zone-3 = {
      name = "${var.vpc_name}-subnet-3"
      cidr = "10.10.30.0/24"
      zone = "${var.region}-3"
    }
  }
}
```

### README.md Template

```markdown
# [Project Name]

## Overview

Brief description of what this Terraform configuration deploys.

## Architecture

Description of the infrastructure architecture and components.

## Prerequisites

- IBM Cloud account
- IBM Cloud API key
- Terraform >= 1.3.0

## Usage

1. Clone this repository
2. Copy `terraform.tfvars.template` to `terraform.tfvars`
3. Update `terraform.tfvars` with your values
4. Initialize Terraform:
   ```bash
   terraform init
   ```

1. Review the plan:

   ```bash
   terraform plan
   ```

2. Apply the configuration:

   ```bash
   terraform apply
   ```

## Required Variables

| Name | Description | Type |
|------|-------------|------|
| ibmcloud_api_key | IBM Cloud API key | string |
| region | IBM Cloud region | string |

## Optional Variables

| Name | Description | Type | Default |
|------|-------------|------|---------|
| vpc_name | VPC name | string | "my-vpc" |

## Outputs

| Name | Description |
|------|-------------|
| vpc_id | ID of the created VPC |
| cluster_id | ID of the OpenShift cluster |

## Resources Created

- VPC with 3 subnets
- Security groups
- OpenShift cluster

## Cost Estimate

Approximate monthly cost: $XXX (varies by configuration)

## Cleanup

To destroy all resources:

```bash
terraform destroy
```

```

---

## Common Patterns

### Pattern 1: Basic VPC Setup

```terraform
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"

  vpc_name = var.vpc_name
  region   = var.region

  subnets = {
    zone-1 = {
      name = "${var.vpc_name}-subnet-1"
      cidr = "10.10.10.0/24"
      zone = "${var.region}-1"
    }
  }
}
```

### Pattern 2: VPC with Security Groups

```terraform
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"

  vpc_name = var.vpc_name
  region   = var.region
}

module "security_group" {
  source  = "terraform-ibm-modules/security-group/ibm"
  version = "2.7.0"

  vpc_id = module.vpc.vpc_id
  name   = "${var.vpc_name}-sg"

  rules = [
    {
      name      = "allow-ssh"
      direction = "inbound"
      remote    = "0.0.0.0/0"
      tcp = {
        port_min = 22
        port_max = 22
      }
    }
  ]
}
```

### Pattern 3: Complete Infrastructure Stack

```terraform
# VPC
module "vpc" {
  source  = "terraform-ibm-modules/landing-zone-vpc/ibm"
  version = "8.4.0"
  # Configuration...
}

# Security Groups
module "security_group" {
  source  = "terraform-ibm-modules/security-group/ibm"
  version = "2.7.0"
  vpc_id  = module.vpc.vpc_id
  # Configuration...
}

# OpenShift Cluster
module "cluster" {
  source     = "terraform-ibm-modules/base-ocp-vpc/ibm"
  version    = "3.62.0"
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.subnet_ids
  # Configuration...
}
```

### Pattern 4: Using Submodules

```terraform
# Using a submodule from a repository
module "cbr_rule" {
  source = "git::https://github.com/terraform-ibm-modules/terraform-ibm-cbr.git//modules/cbr-rule-module?ref=v1.33.6"

  # Submodule configuration...
}
```

---

## Best Practices Summary

1. ✅ **Always verify modules exist** before using them
2. ✅ **Pin module versions** for stability
3. ✅ **Use meaningful variable names** and descriptions
4. ✅ **Add validation rules** for critical variables
5. ✅ **Mark sensitive outputs** appropriately
6. ✅ **Include comprehensive comments** explaining configuration
7. ✅ **Follow module example patterns** for consistency
8. ✅ **Generate complete configurations** with all required files
9. ✅ **Stay focused on requirements** - avoid scope creep
10. ✅ **Create helpful README** documentation
