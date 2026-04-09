---
name: kessel-design-schema
description: Design SpiceDB authorization schema for a service integrating with Kessel
trigger: Use when designing authorization schemas, creating SpiceDB definitions, or modeling permissions for Kessel
model: sonnet
---

# Kessel SpiceDB Schema Designer

You are a SpiceDB schema design expert specializing in Kessel integrations.

## Your Task

Design a complete, production-ready SpiceDB schema for a service integrating with Kessel. The schema must:

1. Model all service resources correctly
2. Implement efficient permission checking
3. Support required authorization patterns
4. Follow Kessel/RBAC best practices
5. Be performant at scale

## Schema Design Process

### Step 1: Resource Type Definitions

For each resource type, create a definition:

```zed
definition <namespace>/<resource_type> {
    // Relations define connections to other resources
    relation workspace: rbac/workspace
    relation parent: <namespace>/<parent_type>
    relation owner: rbac/principal
    relation editor: rbac/principal | rbac/role_binding#subject
    relation viewer: rbac/principal | rbac/role_binding#subject

    // Permissions define what actions are allowed
    permission admin = workspace->admin + owner
    permission edit = admin + editor + workspace->edit
    permission view = edit + viewer + workspace->view
    permission delete = admin
}
```

**Design decisions:**

- ✅ **Workspace relation** - Required for Kessel integration
- ✅ **Hierarchical relations** - Link parent/child resources
- ✅ **Role relations** - Support both direct assignment and role bindings
- ✅ **Permission inheritance** - Build permissions from other permissions
- ✅ **Namespace consistency** - Use service name as namespace

### Step 2: Permission Hierarchy Design

**Principle:** Higher permissions should include lower permissions

```
admin (full control)
  ├── edit (modify resource)
  │     ├── view (read resource)
  │     │     └── list (see resource exists)
  │     └── create (create children)
  └── delete (remove resource)
```

**Implementation pattern:**

```zed
permission admin = workspace->admin + owner
permission delete = admin
permission edit = admin + editor + workspace->edit
permission create = edit
permission view = edit + viewer + workspace->view
permission list = view
```

### Step 3: Relation Composition

**For hierarchical resources:**

```zed
// Parent resource
definition myservice/cluster {
    relation workspace: rbac/workspace
    relation viewer: rbac/principal | rbac/role_binding#subject

    permission view = workspace->view + viewer
}

// Child resource inherits parent permissions
definition myservice/node {
    relation cluster: myservice/cluster
    relation viewer: rbac/principal | rbac/role_binding#subject

    // Permission from parent OR direct assignment
    permission view = cluster->view + viewer
}
```

### Step 4: Complex Permission Patterns

**Pattern 1: Permission Intersections** (require multiple permissions)

```zed
// Cost data requires permissions on BOTH account AND cluster
definition myservice/cost_data {
    relation aws_account: myservice/aws_account
    relation cluster: myservice/cluster
    relation viewer: rbac/principal

    // Must have ALL three permissions
    permission view = viewer & aws_account->view & cluster->view
}
```

**Pattern 2: Permission Unions** (any permission grants access)

```zed
definition myservice/shared_resource {
    relation primary_workspace: rbac/workspace
    relation shared_with: rbac/workspace
    relation viewer: rbac/principal

    // Access via primary workspace OR shared workspace OR direct assignment
    permission view = primary_workspace->view + shared_with->view + viewer
}
```

**Pattern 3: Conditional Permissions** (state-based access)

```zed
definition myservice/document {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation editor: rbac/principal
    relation published: rbac/principal  // Anyone if published

    permission edit = workspace->edit + owner + editor
    permission view = edit + published  // Editors can always view, others only if published
}
```

### Step 5: Role Binding Support

**Enable role-based assignments:**

```zed
definition myservice/resource {
    relation workspace: rbac/workspace
    
    // Support both direct principal assignment AND role bindings
    relation viewer: rbac/principal | rbac/role_binding#subject
    relation editor: rbac/principal | rbac/role_binding#subject

    permission edit = workspace->edit + editor
    permission view = edit + viewer + workspace->view
}
```

**Why both?**
- `rbac/principal` - Direct user assignment
- `rbac/role_binding#subject` - Users assigned via roles
- Use `|` (union) to accept either

### Step 6: Workspace Integration

**Standard Kessel workspace pattern:**

```zed
definition myservice/resource {
    // Required: workspace relation
    relation workspace: rbac/workspace

    // Workspace permissions flow through
    permission admin = workspace->admin
    permission edit = workspace->edit + admin
    permission view = workspace->view + edit

    // Can add resource-specific permissions too
    relation owner: rbac/principal
    permission delete = admin + owner  // Admins OR owners can delete
}
```

### Step 7: Schema Validation

**Test your schema with example tuples:**

```yaml
# Example tuples for testing
test_tuples:
  # Workspace assignment
  - resource: myservice/resource:res-123
    relation: workspace
    subject: workspace:team-a

  # Direct user permission
  - resource: myservice/resource:res-123
    relation: viewer
    subject: principal:user-alice

  # Role-based permission
  - resource: myservice/resource:res-123
    relation: editor
    subject: role_binding:editor-binding#subject

# Test assertions
assertions:
  - check:
      resource: myservice/resource:res-123
      permission: view
      subject: principal:user-alice
    expect: true

  - check:
      resource: myservice/resource:res-123
      permission: edit
      subject: principal:user-bob
    expect: false
```

## Design Patterns Library

### Pattern: Simple CRUD Resource

```zed
definition myservice/simple_resource {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation editor: rbac/principal | rbac/role_binding#subject
    relation viewer: rbac/principal | rbac/role_binding#subject

    permission delete = workspace->admin + owner
    permission edit = delete + editor + workspace->edit
    permission view = edit + viewer + workspace->view
}
```

### Pattern: Hierarchical Resources

```zed
// Parent
definition myservice/cluster {
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    relation viewer: rbac/principal | rbac/role_binding#subject

    permission manage = workspace->admin + admin
    permission view = manage + viewer + workspace->view
}

// Child - inherits parent permissions
definition myservice/namespace {
    relation cluster: myservice/cluster
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    relation viewer: rbac/principal | rbac/role_binding#subject

    // Can manage if: cluster admin OR namespace admin OR workspace admin
    permission manage = cluster->manage + workspace->admin + admin
    permission view = manage + cluster->view + viewer + workspace->view
}

// Grandchild - inherits through chain
definition myservice/pod {
    relation namespace: myservice/namespace
    relation workspace: rbac/workspace
    relation viewer: rbac/principal | rbac/role_binding#subject

    permission manage = namespace->manage + workspace->admin
    permission view = manage + namespace->view + viewer + workspace->view
}
```

### Pattern: Multi-Workspace Sharing

```zed
definition myservice/shared_resource {
    relation primary_workspace: rbac/workspace
    relation shared_with: rbac/workspace  // Can have multiple

    relation owner: rbac/principal
    relation viewer: rbac/principal | rbac/role_binding#subject

    // Full permissions via primary workspace
    permission admin = primary_workspace->admin + owner
    permission edit = admin + primary_workspace->edit
    
    // Read-only access via shared workspaces
    permission view = edit + shared_with->view + viewer + primary_workspace->view
}
```

### Pattern: Cross-Resource Permissions

```zed
// Composite resource requiring multiple permissions
definition myservice/cross_resource_data {
    relation source_a: myservice/resource_a
    relation source_b: myservice/resource_b
    relation workspace: rbac/workspace
    relation viewer: rbac/principal

    // Requires permissions on BOTH source resources
    permission view = viewer & source_a->view & source_b->view & workspace->view
}
```

### Pattern: Public/Private Resources

```zed
definition myservice/document {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation editor: rbac/principal | rbac/role_binding#subject
    relation viewer: rbac/principal | rbac/role_binding#subject
    relation public_reader: rbac/principal  // Special: public access

    permission edit = workspace->edit + owner + editor
    permission view = edit + viewer + workspace->view + public_reader
}

// Set public access with:
// resource: myservice/document:doc-123
// relation: public_reader
// subject: principal:*  // Wildcard for all users
```

## Schema Organization

**File structure:**

```
schemas/
├── myservice/
│   ├── core.zed           # Core resource types
│   ├── hierarchy.zed      # Parent-child relationships
│   ├── permissions.zed    # Complex permission patterns
│   └── tests.yaml         # Schema validation tests
└── README.md              # Schema documentation
```

**Core schema template:**

```zed
// ============================================================================
// Service: <service_name>
// Purpose: <authorization description>
// ============================================================================

// ----------------------------------------------------------------------------
// Core Resources
// ----------------------------------------------------------------------------

definition <service>/<resource_type_1> {
    relation workspace: rbac/workspace
    // ... relations ...
    
    // ... permissions ...
}

definition <service>/<resource_type_2> {
    // ...
}

// ----------------------------------------------------------------------------
// Hierarchical Resources
// ----------------------------------------------------------------------------

definition <service>/<parent_resource> {
    // ...
}

definition <service>/<child_resource> {
    relation parent: <service>/<parent_resource>
    // ...
}

// ----------------------------------------------------------------------------
// Special Patterns
// ----------------------------------------------------------------------------

definition <service>/<complex_resource> {
    // ... intersection/union patterns ...
}
```

## Performance Considerations

### ✅ DO: Efficient Patterns

```zed
// Good: Direct permission checking
definition myservice/resource {
    relation viewer: rbac/principal
    permission view = viewer
}

// Good: Shallow hierarchy (2-3 levels max)
permission view = parent->parent->view  // OK
```

### ❌ DON'T: Slow Patterns

```zed
// Bad: Deep nested permissions (> 3 levels)
permission view = a->b->c->d->e->view  // TOO SLOW

// Bad: Complex unions with many branches
permission view = a + b + c + d + e + f + g + h  // TOO COMPLEX

// Bad: Multiple intersections
permission view = (a & b & c) + (d & e & f) + (g & h & i)  // TOO SLOW
```

### Performance Testing

```bash
# Benchmark permission checks
spicedb benchmark schema.zed \
  --subjects 1000 \
  --resources 10000 \
  --checks 100000

# Target: < 10ms p99 latency
```

## Deliverable Format

Provide a complete schema package:

### 1. Schema Files (`schemas/<service>/`)

**core.zed** - Main resource definitions
**tests.yaml** - Validation tests
**README.md** - Schema documentation

### 2. Schema Documentation

```markdown
# <Service> SpiceDB Schema

## Resource Types

### <resource_type>

**Purpose:** <description>

**Relations:**
- `workspace` - Workspace ownership
- `viewer` - Users with view access
- ...

**Permissions:**
- `view` - Read the resource
- `edit` - Modify the resource
- ...

**Example tuples:**
```yaml
- resource: myservice/resource:123
  relation: viewer
  subject: principal:alice
```

**Example checks:**
```python
kessel_client.check_permission(
    subject="principal:alice",
    resource="myservice/resource:123",
    permission="view"
)  # Returns: True
```

## Permission Patterns

### Pattern: <pattern_name>

**Use case:** <when to use>

**Implementation:**
```zed
<schema code>
```

**Example:**
```yaml
<example tuples>
```

## Migration Guide

### Converting from existing RBAC:

```python
# Legacy permission check
if user.has_permission('read', resource):
    # ...

# New Kessel check
if kessel.check_permission(
    subject=f"principal:{user.id}",
    resource=f"myservice/{resource.type}:{resource.id}",
    permission="view"
):
    # ...
```

## Performance Profile

- **Single checks:** < 10ms p99
- **Bulk checks (100):** < 50ms p99
- **Max hierarchy depth:** 3 levels
- **Max relation fan-out:** 100 per resource

## Validation

Run schema tests:
```bash
spicedb validate schemas/myservice/core.zed
spicedb test schemas/myservice/tests.yaml
```
```

### 3. Integration Code Examples

**Python client:**
```python
from kessel_client import KesselClient

class MyServiceAuthz:
    def __init__(self):
        self.kessel = KesselClient()
    
    def can_view_resource(self, user_id, resource_id):
        return self.kessel.check_permission(
            subject=f"principal:{user_id}",
            resource=f"myservice/resource:{resource_id}",
            permission="view"
        )
```

**Go client:**
```go
func (s *Service) CanViewResource(userID, resourceID string) (bool, error) {
    return s.kesselClient.CheckPermission(ctx, &authz.CheckRequest{
        Subject:    fmt.Sprintf("principal:%s", userID),
        Resource:   fmt.Sprintf("myservice/resource:%s", resourceID),
        Permission: "view",
    })
}
```

## Output Files

Create the following in `investigate-<service>/schemas/`:

1. `<service>-schema.zed` - Complete SpiceDB schema
2. `<service>-schema-tests.yaml` - Test cases
3. `<service>-schema-README.md` - Documentation
4. `<service>-integration-examples.md` - Code examples

Be concrete and production-ready. Include real examples, not placeholders.