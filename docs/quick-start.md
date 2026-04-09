# Quick Start Guide

Get started with Kessel Agent Skills in under 10 minutes.

## Prerequisites

✅ [Claude Code installed](installation.md)  
✅ [Kessel Agent Skills installed](installation.md)  
✅ Basic understanding of authorization concepts

## 5-Minute Tutorial

### Scenario

You have a simple API service that needs authorization:
- Resource: API keys
- Permissions: Create, view, revoke
- Requirement: Integrate with Kessel

### Step 1: Analyze (2 minutes)

```bash
claude-code
```

Type:
```
/kessel-analyze-service

Analyze our API key management service for Kessel integration.

Service details:
- Resource: API keys (for accessing our REST API)
- Permissions: Create new keys, view own keys, revoke keys
- Users: ~5,000 developers
- Keys: ~20,000 active keys
- Requirement: < 50ms permission checks
```

**Output:** `investigate-apikeys/apikeys-kessel-integration-analysis.md`

**Review the "Integration Architecture" section** - it shows exactly what you need to implement.

### Step 2: Design Schema (1 minute)

```
/kessel-design-schema

Design SpiceDB schema for API key service based on the analysis.
```

**Output:** 
- `investigate-apikeys/schemas/apikeys-schema.zed`
- Integration examples in Python and Go

**Copy the schema** - you'll use it in the next step.

### Step 3: Validate (1 minute)

```
/kessel-validate-design

Validate the API key service schema.
Performance target: < 50ms p99 latency
```

**Output:** `investigate-apikeys/apikeys-kessel-design-validation.md`

**Check the status:** Should show ✅ PASS for all sections.

### Step 4: Implement (10 minutes)

Use the generated code examples:

```python
# From the schema output
from kessel_client import KesselClient

class APIKeyAuthz:
    def __init__(self):
        self.kessel = KesselClient()
    
    def can_view_key(self, user_id: str, key_id: str) -> bool:
        return self.kessel.check_permission(
            subject=f"principal:{user_id}",
            resource=f"apikeys/key:{key_id}",
            permission="view"
        )
```

**Done!** You now have a Kessel-integrated authorization system.

## Complete Workflow

For more complex integrations, follow this workflow:

```
1. Analysis (Day 1)
   └─> /kessel-analyze-service
       ├─> Understand requirements
       ├─> Identify gaps
       └─> Get architecture recommendations

2. Design (Day 2-3)
   └─> /kessel-design-schema
       ├─> Design SpiceDB schema
       ├─> Model permissions
       └─> Generate integration code

3. Planning (Day 4-5)
   └─> /kessel-integration-plan
       ├─> Create 12-month roadmap
       ├─> Estimate effort
       └─> Define success metrics

4. Validation (Day 6)
   └─> /kessel-validate-design
       ├─> Validate correctness
       ├─> Check performance
       └─> Security review

5. Implementation (Weeks 2-12)
   └─> Follow the plan from step 3
       └─> Use code examples from step 2
```

## Common Patterns

### Pattern 1: Simple CRUD Service

**Use case:** Basic resource management

```bash
/kessel-design-schema

Design schema for document management:
- Resources: documents
- Permissions: view, edit, delete
- Roles: owner, editor, viewer
```

**Output schema:**
```zed
definition docservice/document {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation editor: rbac/principal | rbac/role_binding#subject
    relation viewer: rbac/principal | rbac/role_binding#subject

    permission delete = workspace->admin + owner
    permission edit = delete + editor + workspace->edit
    permission view = edit + viewer + workspace->view
}
```

[Full example →](../examples/simple-crud-service.md)

### Pattern 2: Hierarchical Resources

**Use case:** Organization → Project → Resource

```bash
/kessel-design-schema

Design schema for project management:
- Organization (top level)
- Project (belongs to org)
- Task (belongs to project)
- Permissions inherit down hierarchy
```

**Output schema:**
```zed
definition pm/organization {
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    
    permission manage = workspace->admin + admin
}

definition pm/project {
    relation organization: pm/organization
    relation workspace: rbac/workspace
    
    permission manage = organization->manage + workspace->admin
}

definition pm/task {
    relation project: pm/project
    
    permission manage = project->manage
}
```

### Pattern 3: Shared Resources

**Use case:** Resource accessible by multiple teams

```bash
/kessel-design-schema

Design schema for shared infrastructure:
- Clusters shared across teams
- Primary owner team (full access)
- Shared with other teams (read-only)
```

**Output schema:**
```zed
definition infra/cluster {
    relation primary_workspace: rbac/workspace
    relation shared_with: rbac/workspace
    
    permission admin = primary_workspace->admin
    permission view = admin + shared_with->view + primary_workspace->view
}
```

## Tips for Success

### 💡 Provide Context

**Bad:**
```
/kessel-analyze-service
Analyze my service
```

**Good:**
```
/kessel-analyze-service

Analyze the notification service for Kessel integration.

Current state:
- 50,000 users
- 1M notifications/day
- PostgreSQL-based RBAC (slow, hard to maintain)
- Need: < 100ms permission checks, support for role-based access

Resources:
- Notification templates (create, edit, view, delete)
- Notification instances (view, mark as read)
- Subscription preferences (view, edit)

Permissions:
- Template owners can edit their templates
- Admins can edit all templates
- Users can view notifications sent to them
- Users can manage their subscription preferences
```

### 💡 Iterate on Designs

Don't expect perfect results first try:

```bash
# First pass - get basic schema
/kessel-design-schema
"Design schema for notification service"

# Review output, then refine
/kessel-design-schema
"Refine the notification schema to support:
- Hierarchical templates (template groups)
- Batch notification permissions
- Template versioning"

# Validate when satisfied
/kessel-validate-design
```

### 💡 Use Examples

Reference examples when describing your needs:

```
/kessel-design-schema

Design schema similar to the hierarchical resources example,
but for our CI/CD pipeline:
- Organization → Repository → Pipeline → Build
```

### 💡 Ask for Specific Output

```
/kessel-analyze-service

Analyze the billing service.
Focus on: permission complexity and performance requirements.
Report format: Executive summary + gap analysis only (skip detailed architecture).
```

## Workflow Variations

### For Small Projects (1 day)

```bash
# Quick analysis
/kessel-analyze-service
"Quick analysis of [service]"

# Use standard pattern
/kessel-design-schema
"Use simple CRUD pattern for [resource]"

# Implement immediately (skip planning)
# Use generated code examples
```

### For Medium Projects (1-2 weeks)

```bash
# Full analysis
/kessel-analyze-service
"Comprehensive analysis of [service]"

# Custom schema design
/kessel-design-schema
"Design schema with [specific requirements]"

# Validate before implementing
/kessel-validate-design

# Create short plan (skip /kessel-integration-plan)
# Implement using dual-mode pattern
```

### For Large Projects (3-12 months)

```bash
# Deep analysis
/kessel-analyze-service
"Detailed analysis with scale considerations"

# Advanced schema
/kessel-design-schema
"Design schema with complex patterns"

# Full implementation plan
/kessel-integration-plan
"Create 12-month plan with 3-person team"

# Rigorous validation
/kessel-validate-design
"Validate with production-level requirements"

# Follow phased implementation
```

## Next Steps

### Learn More

- **Pattern Library:** [See all patterns](patterns.md)
- **Skills Reference:** [Detailed skill documentation](skills-reference.md)
- **Examples:** [More complete examples](../examples/)

### Try Advanced Features

```bash
# Analyze complex authorization
/kessel-analyze-service
"Analyze service with permission intersections, 
hierarchical inheritance, and multi-workspace sharing"

# Benchmark performance
/kessel-validate-design
"Validate with load test: 10,000 resources, 1,000 users, 
10,000 checks/second"

# Plan enterprise migration
/kessel-integration-plan
"Create plan for migrating 5 services from custom RBAC to Kessel,
20-person engineering team, 18-month timeline"
```

### Join Community

- **Ask Questions:** [GitHub Discussions](https://github.com/yourusername/kessel-agent-skills/discussions)
- **Report Issues:** [GitHub Issues](https://github.com/yourusername/kessel-agent-skills/issues)
- **Contribute:** [Contributing Guide](../CONTRIBUTING.md)

## Troubleshooting

### Skill Not Working

```bash
# Check installation
ls ~/.claude/skills/kessel-*.md

# If missing, reinstall
cd kessel-agent-skills
cp skills/*.md ~/.claude/skills/

# Restart Claude Code
```

### Output Not What Expected

```bash
# Be more specific in your prompt
/kessel-analyze-service

[Instead of: "Analyze my service"]

Analyze the inventory service with:
- Resource types: servers, networks, storage
- Permission model: RBAC with groups
- Scale: 100K resources, 10K users
- Performance: < 50ms p99
```

### Need Help?

1. **Check Examples:** [examples/](../examples/)
2. **Read Docs:** [docs/](.)
3. **Ask Community:** [Discussions](https://github.com/yourusername/kessel-agent-skills/discussions)

---

You're now ready to use Kessel Agent Skills! 🚀

Start with a simple service and work your way up to more complex integrations.