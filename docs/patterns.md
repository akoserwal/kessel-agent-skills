# Kessel Authorization Patterns

A comprehensive library of authorization patterns for Kessel integrations.

## Pattern Index

- [Simple CRUD](#simple-crud)
- [Hierarchical Resources](#hierarchical-resources)
- [Multi-Workspace Sharing](#multi-workspace-sharing)
- [Permission Intersections](#permission-intersections)
- [Conditional Permissions](#conditional-permissions)
- [Temporal Access](#temporal-access)
- [Delegated Permissions](#delegated-permissions)

## Simple CRUD

**Use Case:** Basic resource management with create, read, update, delete

**When to Use:**
- Single resource type
- Standard permission levels (viewer, editor, admin)
- No complex hierarchies

**Schema:**
```zed
definition myservice/resource {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation editor: rbac/principal | rbac/role_binding#subject
    relation viewer: rbac/principal | rbac/role_binding#subject

    permission delete = workspace->admin + owner
    permission edit = delete + editor + workspace->edit
    permission view = edit + viewer + workspace->view
}
```

**Examples:**
- Document management
- API key management
- Configuration storage

[Full example →](../examples/simple-crud-service.md)

---

## Hierarchical Resources

**Use Case:** Parent-child resource relationships with inherited permissions

**When to Use:**
- Resources naturally organize in hierarchies
- Permissions should flow from parent to child
- Multi-level access control

**Schema:**
```zed
// Parent resource
definition myservice/organization {
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    
    permission manage = workspace->admin + admin
}

// Child resource - inherits parent permissions
definition myservice/project {
    relation organization: myservice/organization
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    
    permission manage = organization->manage + workspace->admin + admin
    permission view = manage + workspace->view
}

// Grandchild resource - inherits through chain
definition myservice/resource {
    relation project: myservice/project
    
    permission manage = project->manage
    permission view = project->view
}
```

**Examples:**
- Organization → Project → Resource
- Folder → Subfolder → Document
- Cluster → Namespace → Pod

**Performance Considerations:**
- Keep hierarchy depth ≤ 3 levels
- Cache frequently accessed parent permissions
- Consider denormalization for deep hierarchies

---

## Multi-Workspace Sharing

**Use Case:** Resources accessible by multiple workspaces/teams

**When to Use:**
- Shared infrastructure
- Cross-team collaboration
- Resource pooling

**Schema:**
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

**Implementation:**
```python
def share_resource_with_workspace(resource_id, workspace_id):
    kessel_relations.create_tuple(
        resource=f"myservice/shared_resource:{resource_id}",
        relation="shared_with",
        subject=f"workspace:{workspace_id}"
    )
```

**Examples:**
- Shared Kubernetes clusters
- Common CI/CD pipelines
- Shared database instances

---

## Permission Intersections

**Use Case:** Access requires multiple permissions (AND logic)

**When to Use:**
- Complex authorization requirements
- Multi-dimensional access control
- Compliance requirements

**Schema:**
```zed
definition myservice/composite_data {
    relation source_a: myservice/resource_a
    relation source_b: myservice/resource_b
    relation workspace: rbac/workspace
    relation viewer: rbac/principal
    
    // Requires ALL permissions
    permission view = viewer & source_a->view & source_b->view & workspace->view
}
```

**Real-World Example - Cost Data:**
```zed
definition costmgmt/cost_data {
    relation aws_account: costmgmt/aws_account
    relation openshift_cluster: costmgmt/openshift_cluster
    relation openshift_project: costmgmt/openshift_project
    relation viewer: rbac/principal
    
    // Must have permission on ALL resources
    permission view = viewer & 
                     aws_account->view & 
                     openshift_cluster->view & 
                     openshift_project->view
}
```

**Performance Warning:**
- Intersections are slower than unions
- Cache intersection results aggressively
- Consider denormalization for common intersections

---

## Conditional Permissions

**Use Case:** Permissions based on resource state or attributes

**When to Use:**
- Published vs draft content
- Active vs archived resources
- Public vs private resources

**Schema:**
```zed
definition myservice/document {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation editor: rbac/principal | rbac/role_binding#subject
    relation public_reader: rbac/principal  // Set for public documents
    
    permission edit = workspace->edit + owner + editor
    permission view = edit + public_reader  // Public if published
}
```

**Implementation:**
```python
def publish_document(doc_id):
    # Set to public by granting to wildcard principal
    kessel_relations.create_tuple(
        resource=f"myservice/document:{doc_id}",
        relation="public_reader",
        subject="principal:*"
    )

def unpublish_document(doc_id):
    kessel_relations.delete_tuple(
        resource=f"myservice/document:{doc_id}",
        relation="public_reader",
        subject="principal:*"
    )
```

---

## Temporal Access

**Use Case:** Time-limited access grants

**When to Use:**
- Temporary contractor access
- Emergency access grants
- Time-boxed delegations

**Schema:**
```zed
definition myservice/resource {
    relation workspace: rbac/workspace
    relation temporary_viewer: rbac/principal  // Has expiration
    relation viewer: rbac/principal | rbac/role_binding#subject
    
    permission view = workspace->view + viewer + temporary_viewer
}
```

**Implementation:**
```python
def grant_temporary_access(user_id, resource_id, hours):
    kessel_relations.create_tuple(
        resource=f"myservice/resource:{resource_id}",
        relation="temporary_viewer",
        subject=f"principal:{user_id}",
        expiration=datetime.now() + timedelta(hours=hours)
    )
```

**Cleanup:**
- SpiceDB automatically removes expired tuples
- Monitor for expired access attempts
- Audit log all temporary grants

---

## Delegated Permissions

**Use Case:** Users can delegate their permissions to others

**When to Use:**
- Proxy access
- Service accounts
- Delegation chains

**Schema:**
```zed
definition myservice/resource {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation delegate: rbac/principal
    
    // Delegates have same permissions as owner
    permission admin = workspace->admin + owner + delegate
    permission view = admin + workspace->view
}
```

**Implementation:**
```python
def delegate_access(from_user_id, to_user_id, resource_id):
    # Verify delegator has permission
    if not check_permission(from_user_id, resource_id, "admin"):
        raise PermissionError("Cannot delegate without admin permission")
    
    # Grant delegation
    kessel_relations.create_tuple(
        resource=f"myservice/resource:{resource_id}",
        relation="delegate",
        subject=f"principal:{to_user_id}"
    )
    
    # Audit log
    audit_log.record({
        "action": "delegate",
        "from": from_user_id,
        "to": to_user_id,
        "resource": resource_id
    })
```

---

## Pattern Selection Guide

| Use Case | Pattern | Complexity | Performance |
|----------|---------|------------|-------------|
| Simple API service | Simple CRUD | Low | High |
| Folder structure | Hierarchical | Medium | Medium |
| Shared infrastructure | Multi-Workspace | Medium | Medium |
| Cost reporting | Permission Intersections | High | Low |
| Draft/Published content | Conditional | Low | High |
| Contractor access | Temporal | Low | High |
| Service accounts | Delegated | Medium | Medium |

## Combining Patterns

Patterns can be combined for complex requirements:

```zed
// Hierarchical + Multi-Workspace + Temporal
definition myservice/resource {
    // Hierarchical
    relation parent: myservice/parent_resource
    
    // Multi-Workspace
    relation primary_workspace: rbac/workspace
    relation shared_with: rbac/workspace
    
    // Temporal
    relation temporary_viewer: rbac/principal
    
    // Standard roles
    relation owner: rbac/principal
    relation viewer: rbac/principal | rbac/role_binding#subject
    
    // Combined permissions
    permission admin = primary_workspace->admin + owner
    permission view = admin + 
                     parent->view + 
                     primary_workspace->view + 
                     shared_with->view + 
                     viewer + 
                     temporary_viewer
}
```

## Best Practices

1. **Start Simple** - Begin with Simple CRUD, add complexity as needed
2. **Test Thoroughly** - Validate with `spicedb validate` and test cases
3. **Document Patterns** - Explain why each pattern was chosen
4. **Monitor Performance** - Track permission check latencies
5. **Review Regularly** - Patterns should evolve with requirements

## Additional Resources

- [SpiceDB Schema Language](https://authzed.com/docs/spicedb/modeling/schema)
- [Authorization Patterns Blog](https://authzed.com/blog)
- [Kessel Documentation](https://github.com/project-kessel/docs)

---

Need a pattern not listed here? [Open an issue](https://github.com/yourusername/kessel-agent-skills/issues) or [contribute](../CONTRIBUTING.md)!