# Alternative Discovery Workflows Without MCP Server

This document provides workflows for discovering and using Terraform IBM Modules (TIM) when the MCP server is not available.

## Table of Contents

1. [Overview](#overview)
2. [Terraform Registry API](#terraform-registry-api)
3. [GitHub API](#github-api)
4. [GitHub Raw Content](#github-raw-content)
5. [Complete Workflow Examples](#complete-workflow-examples)

---

## Overview

All TIM modules are publicly available and can be discovered through:

- **Terraform Registry**: <https://registry.terraform.io/namespaces/terraform-ibm-modules>
- **GitHub Organization**: <https://github.com/terraform-ibm-modules>

The MCP server provides an optimized interface, but you can achieve the same results using direct API calls.

---

## Terraform Registry API

### Base URL

<https://registry.terraform.io/v1/modules>

### Search for Modules

**Endpoint**: `GET /search`

**Query Parameters**:

- `q` (required): Search query
- `namespace` (optional): Filter by namespace (use `terraform-ibm-modules`)
- `provider` (optional): Filter by provider (use `ibm`)
- `limit` (optional): Number of results (default: 10, max: 50)
- `offset` (optional): Pagination offset

**Example Request**:

```bash
curl "https://registry.terraform.io/v1/modules/search?q=vpc&namespace=terraform-ibm-modules&limit=10"
```

**Example Response**:

```json
{
  "meta": {
    "limit": 10,
    "current_offset": 0,
    "next_offset": 10
  },
  "modules": [
    {
      "id": "terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0",
      "namespace": "terraform-ibm-modules",
      "name": "landing-zone-vpc",
      "provider": "ibm",
      "version": "8.4.0",
      "description": "Creates VPC with subnets, security groups, and network ACLs",
      "downloads": 12543,
      "published_at": "2024-01-15T10:30:00Z"
    }
  ]
}
```

### Get Module Details

**Endpoint**: `GET /:namespace/:name/:provider`

**Example Request**:

```bash
curl "https://registry.terraform.io/v1/modules/terraform-ibm-modules/landing-zone-vpc/ibm"
```

**Example Response**:

```json
{
  "id": "terraform-ibm-modules/landing-zone-vpc/ibm",
  "namespace": "terraform-ibm-modules",
  "name": "landing-zone-vpc",
  "provider": "ibm",
  "description": "Creates VPC with subnets, security groups, and network ACLs",
  "source": "https://github.com/terraform-ibm-modules/terraform-ibm-landing-zone-vpc",
  "versions": ["8.4.0", "8.3.0", "8.2.0"],
  "downloads": 12543
}
```

### Get Specific Version Details

**Endpoint**: `GET /:namespace/:name/:provider/:version`

**Example Request**:

```bash
curl "https://registry.terraform.io/v1/modules/terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0"
```

**Example Response**:

```json
{
  "id": "terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0",
  "version": "8.4.0",
  "root": {
    "inputs": [
      {
        "name": "vpc_name",
        "type": "string",
        "description": "Name of the VPC",
        "required": true
      }
    ],
    "outputs": [
      {
        "name": "vpc_id",
        "description": "ID of the created VPC"
      }
    ],
    "dependencies": [],
    "resources": []
  },
  "submodules": []
}
```

---

## GitHub API

### Github Base URL

```text
https://api.github.com
```

### List Organization Repositories

**Endpoint**: `GET /orgs/:org/repos`

**Example Request**:

```bash
curl "https://api.github.com/orgs/terraform-ibm-modules/repos?per_page=100"
```

**Example Response**:

```json
[
  {
    "name": "terraform-ibm-landing-zone-vpc",
    "full_name": "terraform-ibm-modules/terraform-ibm-landing-zone-vpc",
    "description": "Creates VPC with subnets, security groups, and network ACLs",
    "html_url": "https://github.com/terraform-ibm-modules/terraform-ibm-landing-zone-vpc",
    "default_branch": "main",
    "topics": ["terraform", "ibm-cloud", "vpc"]
  }
]
```

### Get Repository Contents

**Endpoint**: `GET /repos/:owner/:repo/contents/:path`

**Example Request** (list examples directory):

```bash
curl "https://api.github.com/repos/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/contents/examples"
```

**Example Response**:

```json
[
  {
    "name": "basic",
    "path": "examples/basic",
    "type": "dir",
    "url": "https://api.github.com/repos/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/contents/examples/basic"
  },
  {
    "name": "default",
    "path": "examples/default",
    "type": "dir"
  }
]
```

**Example Request** (get file content):

```bash
curl "https://api.github.com/repos/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/contents/examples/basic/main.tf"
```

**Example Response**:

```json
{
  "name": "main.tf",
  "path": "examples/basic/main.tf",
  "content": "base64 encoded content",
  "encoding": "base64",
  "download_url": "https://raw.githubusercontent.com/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/main/examples/basic/main.tf"
}
```

**Note**: Content is base64 encoded. Decode it or use the `download_url` for raw content.

---

## GitHub Raw Content

### Direct File Access

**URL Pattern**:

```text
https://raw.githubusercontent.com/:owner/:repo/:branch/:path
```

**Example** (get main.tf from basic example):

```bash
curl "https://raw.githubusercontent.com/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/main/examples/basic/main.tf"
```

**Response**: Raw file content (not base64 encoded)

```terraform
module "vpc" {
  source  = "../.."
  vpc_name = var.vpc_name
  region   = var.region
}
```

### Common File Paths

**README**:

```text
https://raw.githubusercontent.com/terraform-ibm-modules/<repo>/main/README.md
```

**Module Variables**:

```text
https://raw.githubusercontent.com/terraform-ibm-modules/<repo>/main/variables.tf
```

**Module Outputs**:

```text
https://raw.githubusercontent.com/terraform-ibm-modules/<repo>/main/outputs.tf
```

**Example Files**:

```text
https://raw.githubusercontent.com/terraform-ibm-modules/<repo>/main/examples/<example-name>/<file>
```

---

## Complete Workflow Examples

### Example 1: Search and Discover VPC Module

**Step 1: Search Terraform Registry**

```bash
curl "https://registry.terraform.io/v1/modules/search?q=vpc&namespace=terraform-ibm-modules&limit=5"
```

**Step 2: Get Module Details**

```bash
curl "https://registry.terraform.io/v1/modules/terraform-ibm-modules/landing-zone-vpc/ibm/8.4.0"
```

**Step 3: List Examples via GitHub API**

```bash
curl "https://api.github.com/repos/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/contents/examples"
```

**Step 4: Get Example Files via Raw Content**

```bash
# Get main.tf
curl "https://raw.githubusercontent.com/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/main/examples/basic/main.tf"

# Get variables.tf
curl "https://raw.githubusercontent.com/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/main/examples/basic/variables.tf"

# Get outputs.tf
curl "https://raw.githubusercontent.com/terraform-ibm-modules/terraform-ibm-landing-zone-vpc/main/examples/basic/outputs.tf"
```

### Example 2: Find Security Group Module

**Step 1: Search**

```bash
curl "https://registry.terraform.io/v1/modules/search?q=security+group&namespace=terraform-ibm-modules"
```

**Step 2: Get Latest Version**

```bash
curl "https://registry.terraform.io/v1/modules/terraform-ibm-modules/security-group/ibm"
```

**Step 3: Get README**

```bash
curl "https://raw.githubusercontent.com/terraform-ibm-modules/terraform-ibm-security-group/main/README.md"
```

### Example 3: Discover All TIM Modules

**Step 1: List All Repositories**

```bash
curl "https://api.github.com/orgs/terraform-ibm-modules/repos?per_page=100&page=1"
```

**Step 2: Filter for Terraform Modules**
Look for repositories starting with `terraform-ibm-` in the name.

**Step 3: Get Module Details from Registry**
For each module found, query the Terraform Registry:

```bash
curl "https://registry.terraform.io/v1/modules/terraform-ibm-modules/<module-name>/ibm"
```

---

## Best Practices

### When Using APIs Directly

1. **Rate Limiting**
   - GitHub API: 60 requests/hour (unauthenticated), 5000/hour (authenticated)
   - Terraform Registry: No published limits, but be respectful
   - Use authentication tokens when possible

2. **Caching**
   - Cache module lists and details locally
   - Refresh periodically (e.g., daily)
   - Reduces API calls and improves performance

3. **Error Handling**
   - Check HTTP status codes
   - Handle 404 (not found) gracefully
   - Retry on 5xx errors with exponential backoff

4. **Module Verification**
   - Always verify module exists before using
   - Check version availability
   - Validate module inputs/outputs match your needs

5. **Content Retrieval**
   - Prefer GitHub Raw Content for file downloads (faster, no decoding)
   - Use GitHub API for directory listings
   - Use Terraform Registry API for module metadata

---

## Comparison: MCP vs Direct API

| Feature | MCP Server | Direct API |
|---------|-----------|------------|
| **Setup** | Requires installation | No setup needed |
| **Performance** | Optimized, cached | Depends on API rate limits |
| **Ease of Use** | Simple tool calls | Manual API requests |
| **Module Index** | Pre-built, comprehensive | Must build yourself |
| **Search** | Optimized search | Basic keyword search |
| **Content Retrieval** | Efficient batching | Individual requests |
| **Rate Limits** | Managed internally | Must handle yourself |
| **Best For** | Regular use, automation | One-off queries, no setup |

**Recommendation**: Use MCP server when possible for better performance and ease of use. Use direct APIs when MCP is not available or for simple one-off queries.
