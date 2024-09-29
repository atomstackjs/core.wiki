# Tenancy Overview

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

## Interservice Communication Across Tenants

Services can communicate with other services across tenants by specifying the **tenant ID** when using Moleculer's service communication. This allows developers to target services in specific tenants dynamically.

### Service Call Format:
To address a specific tenant's service, you would use the service name and tenant ID. This allows for targeting services across different tenants without requiring hardcoded routing.

### Example Use Case:
In a multi-tenant web application, a single front-end can communicate with tenant-specific services based on the subdomain (e.g., `tenant1.example.com` communicates with `tenant1`) or based on the authenticated user's tenant. This design ensures that tenant isolation is preserved while allowing cross-tenant communication when necessary.

### No Tenant Address:
If no tenant ID is specified in the service call, **Atomstack** infers that the request should be addressed to the tenant the broker is currently running on. This behavior allows services to default to the broker’s current tenant environment, simplifying service calls when no cross-tenant communication is needed.

## Data Isolation with Database-per-Service Architecture

Atomstack adopts a **database-per-service** architecture, where each service operates on its own independent database. This allows for easy **data isolation per tenant** and supports scaling and security across different tenants. In a multi-tenant setup, services within each tenant can either:

1. **Share a database across tenants but isolate data using tenant IDs** – This approach uses a single shared database, but every table includes a tenant identifier (like a CUID) to distinguish records for different tenants.
  
2. **Use separate databases per tenant** – Each tenant’s services connect to a unique database instance, which provides complete data isolation at the database level. This method offers the highest degree of isolation and is more scalable but comes with the overhead of managing multiple database instances.

With the **database-per-service** model, Atomstack allows for each tenant’s services to maintain strict isolation. Whether the shared database or separate database per tenant approach is chosen depends on the specific use case and the level of isolation required.

### Advantages of Data Isolation

- **Security**: Complete separation of tenant data minimizes the risk of cross-tenant data leaks.
- **Scalability**: Tenants can scale independently, with their databases growing or shrinking based on their resource usage.
- **Performance**: Isolating data per tenant prevents resource contention between tenants, improving performance for each tenant’s services.

For scenarios where stricter data isolation is needed, developers can opt for the **separate database per tenant** model. This allows each tenant to scale and manage its data independently, ensuring better security and performance.

## Developer Responsibility

Developers are responsible for managing how tenant IDs are assigned and how tenants are used. This involves:

- Deciding how tenants are identified (by **CUID**, **account ID**, **organization ID**, etc.).
- Determining how tenant information is passed to services (e.g., via environment variables).
- Ensuring tenant isolation to prevent cross-tenant data leakage.

## Conclusion

Tenancy provides an effective way to isolate services by namespace, supporting multi-tenant systems while maintaining flexibility and scalability. Developers can choose to run all services on **tenant 0** if multi-tenancy isn't required, or they can take advantage of the tenancy feature for more complex systems. By using the **`TENANT_ID`** environment variable and proper service call formats, developers can manage tenant-specific service operations easily. When no tenant is specified, Atomstack defaults to the current tenant the broker is running on, simplifying service management for single-tenant and hybrid environments.

For more information about CUIDs and their use in tenancy management, refer to the [CUID documentation](https://github.com/paralleldrive/cuid#readme).