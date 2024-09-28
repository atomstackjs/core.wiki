## Overview

In service-oriented architectures, **tenancy** refers to the isolation of services within specific **namespaces**, called **tenants**. This allows services to be separated by unique identifiers, typically a **CUID** (Collision-Resistant Unique Identifier). Tenancy enables services to operate independently, providing scalability and isolation for different environments or customers.

For more details on CUIDs, refer to the [CUID documentation](https://github.com/paralleldrive/cuid#readme).

## What is a Tenant?

A **tenant** is a **namespace** in which services operate. Each tenant can host its own set of services, ensuring isolation between tenants. This isolation is crucial for multi-tenant architectures, where different customers or organizations use the same platform without interference from one another.

- **Tenant 0**: By default, all services are associated with **tenant 0**, the system's default namespace.
- **Custom Tenants**: Developers can create additional tenants by specifying a **tenant ID** through an environment variable.

### Optional Use of Tenancy

While the tenancy feature provides flexibility and isolation for multi-tenant systems, **it does not need to be used**. If desired, all services can run within **tenant 0** by default. This approach works well for simpler, single-tenant systems where multi-tenancy isn’t necessary. Developers have the freedom to choose whether to use the tenancy feature or not.

## Default Tenant Behavior

- All services run under **tenant 0** unless explicitly configured otherwise.
- If no tenant ID is specified, the system defaults to **tenant 0**, allowing all services to operate within that shared namespace.

This setup simplifies management for single-tenant systems or smaller applications where multi-tenancy is not required.

## Defining Custom Tenants

For multi-tenant systems, developers can create custom tenants by setting the **`TENANT_ID`** environment variable. This allows services to operate in different namespaces, ensuring isolation between tenants.

### Managing Tenants Using CUID

Each tenant is identified by a unique **CUID**, providing global uniqueness. 

### Examples of Tenant Management:

- **By Account**: Tenants may represent different user accounts, where each account has a unique tenant ID.
- **By Organization**: Tenants may represent organizations, ensuring each organization's services are isolated within their own namespace.

Developers are responsible for determining the strategy to assign tenant IDs, whether by account, organization, or another logical grouping.

## Using the `TENANT_ID` Environment Variable

The **`TENANT_ID`** environment variable specifies which tenant the services should run under. If set, the services will operate in that tenant's namespace. If not, services will default to **tenant 0**.

### Example:
```bash
export TENANT_ID=<CUID>