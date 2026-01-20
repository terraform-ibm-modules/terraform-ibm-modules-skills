# Validation and Quality Assurance

Comprehensive guidelines for validating Terraform configurations, managing scope, and ensuring quality.

## Table of Contents

1. [MCP Server Prerequisites](#mcp-server-prerequisites)
2. [Terraform Validation](#terraform-validation)
3. [Scope Management](#scope-management)
4. [Clarification Best Practices](#clarification-best-practices)
5. [IBM Cloud MCP Integration](#ibm-cloud-mcp-integration)
6. [Quality Checklist](#quality-checklist)

---

## MCP Server Prerequisites

### Verify TIM MCP Server is Available

Before starting any Terraform generation work, verify the TIM MCP server is installed and accessible.

**Check for the module index resource**:

- `catalog://terraform-ibm-modules-index` - Module index resource

**If MCP server is not available**:

1. Inform the user that the TIM MCP server is required
2. Provide installation instructions (see mcp-setup.md)
3. Explain that without the server, you cannot:
   - Verify module existence
   - Access module details
   - Generate accurate configurations
   - Follow the skill's workflows

**Installation verification**:

- User should see 🔨 icon in their IDE
- Test with: "What IBM Cloud VPC modules are available?"
- Confirm tools are responding correctly

---

## Terraform Validation

### Always Validate Generated Configurations

**Every generated Terraform configuration should be validated before delivery.**

### Validation Workflow

#### Step 1: Initialize Terraform

```bash
terraform init
```

**Purpose**: Ensure proper provider and module initialization

**What to check**:

- ✅ All modules download successfully
- ✅ Provider plugins install correctly
- ✅ No version conflicts
- ✅ Backend configuration is valid (if used)

**Common issues**:

- Module source URLs incorrect
- Version constraints too restrictive
- Provider version incompatibilities
- Network connectivity problems

#### Step 2: Validate Syntax

```bash
terraform validate
```

**Purpose**: Check syntax and configuration validity

**What to check**:

- ✅ All HCL syntax is correct
- ✅ Variable references are valid
- ✅ Module inputs match declarations
- ✅ Resource dependencies are correct
- ✅ No circular dependencies

**Common issues**:

- Typos in variable names
- Missing required variables
- Invalid resource references
- Incorrect attribute names
- Type mismatches

#### Step 3: Review Plan (When Possible)

```bash
terraform plan
```

**Purpose**: Verify logical correctness

**What to check**:

- ✅ Resources will be created as expected
- ✅ Dependencies are in correct order
- ✅ No unexpected resource changes
- ✅ Output values are correct

**Note**: Authentication errors are acceptable if you don't have valid credentials. Focus on syntax and logical correctness.

**Common issues**:

- Resources created in wrong order
- Missing dependencies
- Incorrect resource counts
- Wrong attribute values

### Handling Validation Errors

When validation fails:

1. **Read the error message carefully**
   - Identify the specific file and line number
   - Understand what Terraform expects

2. **Fix the issue**
   - Correct syntax errors
   - Add missing variables
   - Fix resource references
   - Resolve type mismatches

3. **Re-validate**
   - Run validation again
   - Ensure the fix resolved the issue
   - Check for any new errors

4. **Provide corrected configuration**
   - Include the fixed code
   - Explain what was wrong
   - Explain what was changed

### Example Validation Workflow

```bash
# Initialize
$ terraform init
Initializing modules...
Downloading terraform-ibm-modules/landing-zone-vpc/ibm 8.4.0...
Initializing provider plugins...
- Installing IBM-Cloud/ibm v1.60.0...
Terraform has been successfully initialized!

# Validate
$ terraform validate
Success! The configuration is valid.

# Plan (if credentials available)
$ terraform plan
Terraform will perform the following actions:
  # module.vpc.ibm_is_vpc.vpc will be created
  + resource "ibm_is_vpc" "vpc" {
      + name = "my-vpc"
      ...
    }
Plan: 5 to add, 0 to change, 0 to destroy.
```

---

## Scope Management

### Focus Strictly on User Requirements

**Do not add unrequested features or configurations.**

### Common Examples of Scope Creep to Avoid

#### ❌ Adding User Data Blocks

```terraform
# User asked for: "Create a VSI"
# WRONG - Adding unrequested user_data
resource "ibm_is_instance" "vsi" {
  name    = "my-vsi"
  profile = "cx2-2x4"

  # DON'T ADD THIS unless requested
  user_data = <<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
  EOF
}
```

**Correct approach**: Only add user_data if explicitly requested.

#### ❌ Adding Monitoring/Logging

```terraform
# User asked for: "Create a VPC"
# WRONG - Adding unrequested monitoring
module "vpc" {
  source = "terraform-ibm-modules/landing-zone-vpc/ibm"
  # ...
}

# DON'T ADD THIS unless requested
module "monitoring" {
  source = "terraform-ibm-modules/observability-instances/ibm"
  # ...
}
```

**Correct approach**: Only add monitoring if explicitly requested.

#### ❌ Adding Extra Security Groups

```terraform
# User asked for: "Create a VPC with basic security"
# WRONG - Adding multiple unrequested security groups
module "web_sg" { }      # Requested
module "app_sg" { }      # NOT requested
module "db_sg" { }       # NOT requested
module "admin_sg" { }    # NOT requested
```

**Correct approach**: Only create security groups that were requested.

#### ❌ Adding Backup Strategies

```terraform
# User asked for: "Create a database"
# WRONG - Adding unrequested backup configuration
module "database" {
  source = "terraform-ibm-modules/icd-postgresql/ibm"
  # ...

  # DON'T ADD THIS unless requested
  backup_schedule = "daily"
  backup_retention = 30
}
```

**Correct approach**: Only add backup configuration if explicitly requested.

### When in Doubt, Ask

**It's better to clarify requirements than assume additional needs.**

If the user's request is ambiguous or could be interpreted multiple ways:

1. Ask a targeted question
2. Provide context to help them decide
3. Suggest options based on common patterns
4. Wait for clarification before proceeding

---

## Clarification Best Practices

### Ask Targeted Questions

When user requests are ambiguous, ask specific questions that help you understand their needs.

### Common Clarification Areas

#### 1. Region Requirements

```
Question: "Which IBM Cloud region would you like to deploy to?"

Context: Different regions have different:
- Service availability
- Pricing
- Compliance requirements
- Latency characteristics

Common options:
- us-south (Dallas) - Most services, lowest latency for US
- us-east (Washington DC) - Financial Services validated
- eu-gb (London) - GDPR compliance
- eu-de (Frankfurt) - GDPR compliance
- jp-tok (Tokyo) - Asia-Pacific
- au-syd (Sydney) - Asia-Pacific
```

#### 2. Network Configuration

```
Question: "What CIDR blocks would you like for your subnets?"

Context: Consider:
- Number of IP addresses needed
- Future growth
- Integration with existing networks
- Avoiding conflicts with on-premises networks

Common patterns:
- Small: 10.10.10.0/24 (256 IPs)
- Medium: 10.10.0.0/16 (65,536 IPs)
- Large: 10.0.0.0/8 (16,777,216 IPs)
```

#### 3. Security Requirements

```
Question: "What security requirements do you have?"

Context: Consider:
- Compliance needs (PCI-DSS, HIPAA, SOC 2)
- Data sensitivity
- Access control requirements
- Encryption requirements

Options:
- Basic: Standard security groups
- Enhanced: Private endpoints, encryption
- Financial Services: HPCS, audit logging, compliance controls
```

#### 4. Resource Sizing

```
Question: "What are your performance requirements?"

Context: Consider:
- Expected workload
- Number of users
- Data volume
- Budget constraints

Options:
- Development: Minimal resources (cx2-2x4)
- Production: Balanced resources (cx2-4x8)
- High-performance: Large resources (cx2-8x16)
```

#### 5. Integration Points

```
Question: "Do you need to integrate with existing infrastructure?"

Context: Consider:
- Existing VPCs or networks
- On-premises connectivity
- Other cloud services
- Third-party integrations

Options:
- Standalone: New isolated infrastructure
- Integrated: Connect to existing VPC
- Hybrid: VPN or Direct Link to on-premises
```

### Question Format Template

```
Question: [Specific question about requirement]

Context: [Why this matters and what to consider]

Options:
- Option 1: [Description and use case]
- Option 2: [Description and use case]
- Option 3: [Description and use case]
```

### Example Clarification Dialogue

**User**: "Create a VPC for my application"

**Assistant**: "I'd be happy to help create a VPC. To ensure I configure it correctly, I need a few details:

1. **Region**: Which IBM Cloud region would you like to deploy to?
   - us-south (Dallas) - Most services available
   - us-east (Washington DC) - Financial Services validated
   - eu-gb (London) - GDPR compliance

2. **Subnets**: How many availability zones do you need?
   - Single zone: Basic setup, lower cost
   - Multi-zone (3 zones): High availability, recommended for production

3. **Network size**: What CIDR block would you like?
   - Small (10.10.10.0/24): ~250 IPs
   - Medium (10.10.0.0/16): ~65,000 IPs

Please let me know your preferences and I'll generate the configuration."

---

## IBM Cloud MCP Integration

### Leverage IBM Cloud MCP When Available

If you have access to IBM Cloud MCP tools, use them to verify cloud-specific information.

### Use Cases for IBM Cloud MCP

#### 1. Region Verification

```
Tool: List available regions
Purpose: Verify region exists and is available
Use: Before generating region-specific configurations
```

#### 2. Image ID Verification

```
Tool: Get image IDs for region
Purpose: Verify correct image ID for VSI creation
Use: When generating VSI configurations
Note: Image IDs are region-specific
```

#### 3. Availability Zone Verification

```
Tool: List availability zones for region
Purpose: Verify zones exist in selected region
Use: When configuring multi-zone deployments
```

#### 4. Service Availability

```
Tool: Check service availability in region
Purpose: Verify service is available in target region
Use: Before generating service-specific configurations
```

#### 5. Resource Limits

```
Tool: Get account resource limits
Purpose: Verify account can support requested resources
Use: When generating large-scale deployments
```

### Cross-Reference Pattern

```
1. User requests: "Create a VSI in us-south"

2. Verify with IBM Cloud MCP:
   - Confirm us-south region exists
   - Get available image IDs for us-south
   - Check availability zones in us-south

3. Generate configuration:
   - Use verified region
   - Use verified image ID
   - Use verified availability zone

4. Validate:
   - Run terraform init
   - Run terraform validate
   - Confirm configuration is correct
```

---

## Quality Checklist

### Pre-Delivery Checklist

Before delivering any Terraform configuration, verify:

#### MCP Server Availability

- [ ] TIM MCP server is installed and accessible
- [ ] MCP tools are responding correctly
- [ ] Module index resource is available
- [ ] User has been guided through installation if needed

#### Module Verification

- [ ] All modules verified to exist via search or module index
- [ ] Exact module IDs used from search results
- [ ] Module versions pinned to specific versions
- [ ] No hallucinated or assumed modules

#### File Completeness

- [ ] main.tf with all resource definitions
- [ ] variables.tf with all variable declarations
- [ ] outputs.tf with all output declarations
- [ ] provider.tf with provider configuration
- [ ] version.tf with version constraints
- [ ] README.md with documentation
- [ ] terraform.tfvars.template (optional)

#### Configuration Quality

- [ ] All required variables defined
- [ ] Variable types specified correctly
- [ ] Variable descriptions provided
- [ ] Validation rules added where appropriate
- [ ] Sensitive variables marked as sensitive
- [ ] Default values provided where appropriate

#### Module Composition

- [ ] Module dependencies correct
- [ ] Output references valid
- [ ] No circular dependencies
- [ ] Proper dependency ordering

#### Comments and Documentation

- [ ] Meaningful comments explaining configuration
- [ ] Section headers for organization
- [ ] Complex logic explained
- [ ] README includes all necessary information

#### Validation

- [ ] terraform init runs successfully
- [ ] terraform validate passes
- [ ] terraform plan reviewed (if possible)
- [ ] No syntax errors
- [ ] No logical errors

#### Scope Compliance

- [ ] Only requested features included
- [ ] No unrequested monitoring/logging
- [ ] No unrequested security configurations
- [ ] No unrequested backup strategies
- [ ] No unrequested user_data blocks

#### Best Practices

- [ ] Follows module example patterns
- [ ] Uses IBM Cloud best practices
- [ ] Implements security hardening
- [ ] Follows naming conventions
- [ ] Uses consistent formatting

### Post-Delivery Support

After delivering configuration:

1. **Be available for questions**
   - Clarify any unclear aspects
   - Explain design decisions
   - Provide additional context

2. **Support modifications**
   - Help adjust configurations
   - Add requested features
   - Fix any issues

3. **Provide guidance**
   - Explain deployment steps
   - Suggest improvements
   - Share best practices

---

## Common Validation Scenarios

### Scenario 1: Module Not Found

**Error**:

```
Error: Failed to download module
Module not found in registry
```

**Cause**: Module name hallucinated or incorrect

**Fix**:

1. Search for correct module
2. Verify module exists
3. Use exact module ID from search
4. Update configuration

### Scenario 2: Variable Type Mismatch

**Error**:

```
Error: Invalid value for variable
Expected string, got number
```

**Cause**: Variable type doesn't match usage

**Fix**:

1. Check variable declaration
2. Check variable usage
3. Correct type or value
4. Re-validate

### Scenario 3: Missing Required Variable

**Error**:

```
Error: Missing required variable
Variable "region" must be set
```

**Cause**: Required variable not provided

**Fix**:

1. Add variable to variables.tf
2. Provide default value or
3. Document in README as required
4. Re-validate

### Scenario 4: Invalid Resource Reference

**Error**:

```
Error: Reference to undeclared resource
Resource "ibm_is_vpc.vpc" not found
```

**Cause**: Referencing resource that doesn't exist

**Fix**:

1. Check resource name
2. Verify resource exists
3. Correct reference
4. Re-validate

---

## Best Practices Summary

1. ✅ **Always validate** with terraform init and validate
2. ✅ **Stay focused** on user requirements
3. ✅ **Ask questions** when requirements are unclear
4. ✅ **Use IBM Cloud MCP** when available for verification
5. ✅ **Follow checklist** before delivery
6. ✅ **Provide support** after delivery
7. ✅ **Fix issues** promptly and thoroughly
8. ✅ **Explain changes** clearly
9. ✅ **Document decisions** in comments and README
10. ✅ **Maintain quality** throughout the process
