# Detailed Workflow Examples

This document provides comprehensive, step-by-step workflow examples for using the TIM MCP server effectively.

## Table of Contents

1. [Example 1: User Wants VPC Examples](#example-1-user-wants-vpc-examples)
2. [Example 2: User Wants to Build Custom VPC Configuration](#example-2-user-wants-to-build-custom-vpc-configuration)
3. [Example 3: Complete Infrastructure Solution](#example-3-complete-infrastructure-solution)
4. [Example 4: Finding and Using Working Examples](#example-4-finding-and-using-working-examples)
5. [Example 5: Comparing Different Approaches](#example-5-comparing-different-approaches)

## Content Retrieval Patterns

When using `get_content` to retrieve files, use these patterns for efficiency:

**All Terraform files:**

```
get_content(..., "examples/basic", ["*.tf"])
```

**Specific files:**

```
get_content(..., "examples/basic", ["main.tf", "variables.tf", "outputs.tf"])
```

**Documentation:**

```
get_content(..., path=".", ["README.md", "*.md"])
```

**Exclude test files (default):**

```
exclude_patterns: [".*test.*", ".*\\.tftest$", ".*_test\\..*"]
```

---

---

## Example 1: User Wants VPC Examples

**User Request:** "Show me a VPC example"

**Intent Detection:** Examples/Samples workflow (keywords: "show me", "example")

**Workflow:**

### Step 1: Check Module Index

```
Access: catalog://terraform-ibm-modules-index
Purpose: Browse the index to identify relevant VPC modules
Result: Identify landing-zone-vpc module as primary VPC solution
```

### Step 2: Get Module Details

```
Tool: get_module_details("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Understand module capabilities, inputs, outputs
Result: Learn about VPC creation, subnet management, security groups
```

### Step 3: List Available Content

```
Tool: list_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Find available examples
Result: Discover examples/basic, examples/default, examples/landing_zone, etc.
```

### Step 4: Get Example Configuration

```
Tool: get_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0", "examples/basic", ["*.tf"])
Purpose: Get configuration files showing module usage and provider setup
Result: Retrieve main.tf, provider.tf, version.tf, variables.tf, outputs.tf
```

**Key Insights from Example Files:**

- **main.tf**: Shows how to use the module with others
- **provider.tf**: Demonstrates proper provider configuration
- **version.tf**: Shows required provider versions and constraints
- **variables.tf**: Defines module interface
- **outputs.tf**: Shows available values

---

## Example 2: User Wants to Build Custom VPC Configuration

**User Request:** "I need to create a VPC with custom settings, what inputs does the module take?"

**Intent Detection:** Development workflow (keywords: "create", "inputs")

**Workflow:**

### Step 1: Check Module Index

```
Access: catalog://terraform-ibm-modules-index
Purpose: Browse the index to identify relevant VPC modules
Result: Identify landing-zone-vpc module
```

### Step 2: Get Module Details

```
Tool: get_module_details("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Get detailed inputs, outputs, and module interface
Result: Complete list of input variables with types, descriptions, defaults
```

### Step 3: List Available Content

```
Tool: list_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Check available examples for usage patterns
Result: See examples/basic, examples/default, examples/custom_security_group
```

### Step 4: Study Example Usage

```
Tool: get_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0", "examples/basic", ["*.tf"])
Purpose: Study example usage and provider configuration
Result: Understand how to structure custom configuration
```

### Step 5: Generate Custom Configuration

Based on module interface and example patterns:

- Use verified module inputs from step 2
- Follow provider setup from step 4
- Apply custom values for user's specific requirements
- Include proper version constraints
- Add meaningful variable descriptions

---

## Example 3: Complete Infrastructure Solution

**User Request:** "Create a VPC with subnets, security groups, and a cluster"

**Intent Detection:** Development workflow (keywords: "create")

**Workflow:**

### Step 1: Check Module Index

```
Access: catalog://terraform-ibm-modules-index
Purpose: Browse the index to identify relevant modules for VPC, security groups, and clusters
Result: Identify multiple modules needed for complete solution
```

### Step 2: Search for Security Group Modules (Optional)

```
Tool: search_modules("security group")
Purpose: Find specific security group modules if needed
Result: Discover terraform-ibm-modules/security-group/ibm
```

### Step 3: Search for Cluster Modules (Optional)

```
Tool: search_modules("cluster")
Purpose: Find specific cluster modules if needed
Result: Discover terraform-ibm-modules/base-ocp-vpc/ibm
```

### Step 4: Get VPC Module Details

```
Tool: get_module_details("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Understand VPC module interface
Result: VPC inputs, outputs, subnet configuration options
```

### Step 5: Get Security Group Module Details

```
Tool: get_module_details("terraform-ibm-modules/security-group/ibm/2.7.0")
Purpose: Understand security group module interface
Result: Security group rules, target configuration
```

### Step 6: Get Cluster Module Details

```
Tool: get_module_details("terraform-ibm-modules/base-ocp-vpc/ibm/3.62.0")
Purpose: Understand cluster module interface
Result: Cluster configuration, worker pool settings, VPC integration
```

### Step 7: List Content for Each Module

```
Tool: list_content() for each module
Purpose: Find relevant examples showing module integration
Result: Identify examples that demonstrate module composition
```

### Step 8: Examine Example Files

```
Tool: get_content() for selected examples
Purpose: Examine example files showing module integration
Result: Understand how to connect VPC, security groups, and cluster
```

### Step 9: Generate Complete Configuration

Combine all modules with proper:

- Provider setup
- Module dependencies (VPC ID passed to security group and cluster)
- Variable definitions
- Output values
- Version constraints
- Comments explaining integration points

---

## Example 4: Finding and Using Working Examples

**User Request:** "Show me how to deploy a complete VPC setup"

**Intent Detection:** Examples/Samples workflow (keywords: "show me", "deploy")

**Workflow:**

### Step 1: Check Module Index

```
Access: catalog://terraform-ibm-modules-index
Purpose: Browse the index to identify relevant VPC modules
Result: Identify landing-zone-vpc module
```

### Step 2: Get Module Details

```
Tool: get_module_details("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Understand what the module does and its capabilities
Result: Learn about VPC features, subnet management, security options
```

### Step 3: List Available Examples

```
Tool: list_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Find examples
Result: Discover examples/basic, examples/default, examples/landing_zone, etc.
```

### Step 4: Get Comprehensive Example

```
Tool: get_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0", "examples/default", ["*.tf"])
Purpose: Get comprehensive example showing full VPC setup with provider configuration
Result: Complete working example ready to deploy
```

**What to Look For in Examples:**

- **Complete configuration**: All required variables defined
- **Provider setup**: Proper IBM Cloud provider configuration
- **Version constraints**: Terraform and provider version requirements
- **Module composition**: How multiple resources work together
- **Output values**: What information is exposed after deployment

---

## Example 5: Comparing Different Approaches

**User Request:** "What's the difference between basic and default VPC examples?"

**Intent Detection:** Examples/Samples workflow (keywords: "example")

**Workflow:**

### Step 1: Check Module Index

```
Access: catalog://terraform-ibm-modules-index
Purpose: Browse the index to identify relevant VPC modules
Result: Identify landing-zone-vpc module
```

### Step 2: Get Module Details

```
Tool: get_module_details("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: Understand module interface
Result: Learn about available configuration options
```

### Step 3: List All Examples

```
Tool: list_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0")
Purpose: See all available examples
Result: Discover examples/basic, examples/default, examples/custom_security_group, etc.
```

### Step 4: Get Basic Example

```
Tool: get_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0", "examples/basic", ["*.tf"])
Purpose: Get basic example files
Result: Minimal VPC configuration with essential settings
```

### Step 5: Get Default Example

```
Tool: get_content("terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0", "examples/default", ["*.tf"])
Purpose: Get default example files for comparison
Result: More comprehensive VPC configuration with additional features
```

### Step 6: Compare and Explain

Analyze differences:

- **Complexity**: Basic vs comprehensive configuration
- **Features**: What additional features are enabled in default
- **Use cases**: When to use each approach
- **Resource count**: Number of resources created
- **Configuration options**: Which variables are set differently

**Comparison Framework:**

1. **Scope**: What resources are created
2. **Configuration**: Which options are enabled
3. **Complexity**: How many variables are required
4. **Use case**: Best suited for what scenarios
5. **Dependencies**: What other modules or resources are needed

---

## General Workflow Patterns

### Pattern 1: Quick Example Retrieval

For users who want to see working code quickly:

1. Module index → 2. Module details → 3. List content → 4. Get example

### Pattern 2: Custom Development

For users building custom solutions:

1. Module index → 2. Search (if needed) → 3. Module details → 4. Study examples → 5. Generate custom code

### Pattern 3: Complex Solutions

For multi-module infrastructure:

1. Module index → 2. Identify all needed modules → 3. Get details for each → 4. Study integration examples → 5. Generate composed solution

### Pattern 4: Comparison and Learning

For users exploring options:

1. Module index → 2. Module details → 3. List all examples → 4. Get multiple examples → 5. Compare and explain

## Optimization Tips

1. **Start with module index** - Get comprehensive overview before specific searches
2. **Be specific in searches** - Use targeted terms to minimize API calls
3. **Prefer single example** - Don't fetch all examples unless comparing
4. **Use line ranges** - When reading large files, specify relevant sections
5. **Exclude test files** - Focus on production code patterns
6. **Follow example patterns** - Examples show proven integration approaches

## Common Pitfalls to Avoid

1. **Hallucinating modules** - Always verify module existence first
2. **Skipping module index** - Start with overview before diving into specifics
3. **Fetching too much content** - Be selective about what files to retrieve
4. **Ignoring example patterns** - Examples show best practices for module usage
5. **Not validating generated code** - Always run terraform init/validate/plan
