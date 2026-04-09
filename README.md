# Kessel Agent Skills for Claude Code

<div align="center">

**Production-ready Claude agent skills for integrating services with Kessel RBAC**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude-Code-purple)](https://claude.ai/code)
[![Kessel](https://img.shields.io/badge/Kessel-RBAC-green)](https://github.com/project-kessel)

[Features](#features) • [Installation](#installation) • [Quick Start](#quick-start) • [Skills](#skills) • [Examples](#examples) • [Contributing](#contributing)

</div>

## Overview

This repository contains specialized Claude agent skills for designing, implementing, and validating [Kessel](https://github.com/project-kessel) RBAC integrations. These skills leverage production patterns from real-world integrations and provide end-to-end support from initial analysis through production deployment.

**Kessel** is Red Hat's unified authorization system built on SpiceDB, providing relationship-based access control (ReBAC) for cloud services.

## Features

✅ **Comprehensive Analysis** - Understand your service's authorization requirements and identify integration gaps

✅ **Production-Ready Schemas** - Generate validated SpiceDB schemas with performance optimization

✅ **Implementation Plans** - Get detailed 12-month rollout plans with risk mitigation strategies

✅ **Design Validation** - Validate correctness, performance, security, and best practices

✅ **Real-World Patterns** - Based on production integrations handling millions of resources

✅ **Performance Focused** - Built-in caching strategies, bulk operations, and SLA guidance

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) CLI or Desktop app
- Basic understanding of Kessel/SpiceDB concepts
- Service with authorization requirements

### Install Skills

1. Clone this repository:

```bash
git clone https://github.com/yourusername/kessel-agent-skills.git
cd kessel-agent-skills
```

2. Copy skills to your Claude Code skills directory:

```bash
# For Claude Code CLI
cp skills/*.md ~/.claude/skills/

# Or create a project-specific skills directory
mkdir -p .claude/skills
cp skills/*.md .claude/skills/
```

3. Verify installation:

```bash
claude-code
# Type: /kessel-analyze-service
# You should see the skill available
```

## Quick Start

### End-to-End Integration Workflow

```bash
# 1. Analyze your service
/kessel-analyze-service
"Analyze the Asset Inventory service for Kessel integration"

# 2. Design SpiceDB schema
/kessel-design-schema
"Design authorization schema based on the analysis"

# 3. Create implementation plan
/kessel-integration-plan
"Create a 6-month integration plan with 2 backend engineers"

# 4. Validate design
/kessel-validate-design
"Validate the schema and architecture for production readiness"
```

### Simple Integration (< 1 day)

For basic CRUD services:

```bash
/kessel-analyze-service
# Read "Integration Architecture" section

/kessel-design-schema
# Use "Simple CRUD Resource" pattern

# Implement using generated code examples

/kessel-validate-design
# Verify before deploying
```

## Skills

### 🔍 kessel-analyze-service

**Analyzes service authorization requirements**

```bash
/kessel-analyze-service
```

**Outputs:**
- Complete resource model
- Permission requirements analysis
- Kessel integration gaps (HIGH/MEDIUM/LOW)
- Architecture recommendations
- Implementation strategy

**Use when:**
- Starting new Kessel integration
- Evaluating feasibility
- Understanding authorization complexity

[📖 Full Documentation](docs/kessel-analyze-service.md)

---

### 🎨 kessel-design-schema

**Designs production-ready SpiceDB schemas**

```bash
/kessel-design-schema
```

**Outputs:**
- Complete SpiceDB schema (`.zed`)
- Test cases and validation
- Integration code examples (Python, Go)
- Performance optimization guidance

**Includes patterns for:**
- Simple CRUD resources
- Hierarchical inheritance
- Multi-workspace sharing
- Permission intersections
- Cross-resource permissions

**Use when:**
- Modeling authorization logic
- Creating SpiceDB definitions
- Implementing complex permission patterns

[📖 Full Documentation](docs/kessel-design-schema.md)

---

### 📋 kessel-integration-plan

**Creates comprehensive implementation plans**

```bash
/kessel-integration-plan
```

**Outputs:**
- 12-month phased rollout plan
- Technical architecture design
- Risk mitigation strategies
- Resource estimates (team, timeline, effort)
- Success metrics and KPIs

**Plan includes:**
- Phase 1: Foundation (POC, validation)
- Phase 2: Core Integration (dual-mode authz)
- Phase 3: Advanced Features (complex patterns)
- Phase 4: Production Rollout (full migration)

**Use when:**
- Planning integration project
- Getting stakeholder approval
- Estimating effort and timeline

[📖 Full Documentation](docs/kessel-integration-plan.md)

---

### ✅ kessel-validate-design

**Validates integration design**

```bash
/kessel-validate-design
```

**Validates:**
- ✓ Schema correctness and completeness
- ✓ Architecture and data flows
- ✓ Performance (latency, throughput, caching)
- ✓ Security (access control, audit logging)
- ✓ Migration safety (dual-mode, rollback)

**Outputs:**
- Validation report (PASS/FAIL)
- Detailed findings (✅ strengths, ⚠️ concerns, ❌ issues)
- Actionable recommendations
- Test results with evidence

**Use when:**
- Before starting implementation
- During design reviews
- Before production deployment

[📖 Full Documentation](docs/kessel-validate-design.md)

## Examples

### Example 1: Simple CRUD Service

**Scenario:** Document management service with basic permissions

```bash
/kessel-analyze-service

Our document service needs:
- Create, read, update, delete documents
- Owner and viewer roles
- Workspace-based isolation
```

**Generated schema:**
```zed
definition docservice/document {
    relation workspace: rbac/workspace
    relation owner: rbac/principal
    relation viewer: rbac/principal | rbac/role_binding#subject

    permission delete = workspace->admin + owner
    permission edit = delete + workspace->edit
    permission view = edit + viewer + workspace->view
}
```

[See full example →](examples/simple-crud-service.md)

---

### Example 2: Hierarchical Resources

**Scenario:** Cloud infrastructure with organization → project → cluster

```bash
/kessel-design-schema

Design schema for hierarchical cloud resources:
- Organization (top level)
- Project (belongs to org)
- Cluster (belongs to project)
- Permissions inherit down the hierarchy
```

**Generated schema:**
```zed
definition cloudservice/organization {
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    
    permission manage = workspace->admin + admin
}

definition cloudservice/project {
    relation organization: cloudservice/organization
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    
    permission manage = organization->manage + workspace->admin + admin
}

definition cloudservice/cluster {
    relation project: cloudservice/project
    relation workspace: rbac/workspace
    
    permission manage = project->manage + workspace->admin
    permission view = manage + workspace->view
}
```

[See full example →](examples/hierarchical-resources.md)

---

### Example 3: Multi-Cloud Cost Management

**Scenario:** Complex authorization with permission intersections

```bash
/kessel-analyze-service

Cost management service with:
- Multi-cloud resources (AWS, Azure, GCP, OpenShift)
- Permission intersections (need AWS account AND cluster access)
- Dynamic resource discovery (new resources auto-inherit permissions)
- Multi-workspace sharing (clusters shared across teams)
```

This is a real-world example. See the complete analysis:
- [Cost Management Analysis](examples/cost-management-integration.md)
- [Authorization Patterns](examples/cost-management-patterns.md)
- [Implementation Recommendations](examples/cost-management-recommendations.md)

---

[View all examples →](examples/)

## Architecture

### Kessel Stack

```
┌─────────────────────────────────────────────────────────────┐
│                      Your Service                            │
├─────────────────────────────────────────────────────────────┤
│              Authorization Middleware                        │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              Kessel Client Library                      │ │
│  └────────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                   Cache Layer (Redis)                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐    ┌──────────────────┐              │
│  │ Kessel Inventory │    │ Kessel Relations │              │
│  │  (Resources)     │    │  (Permissions)   │              │
│  └──────────────────┘    └──────────────────┘              │
├─────────────────────────────────────────────────────────────┤
│                       SpiceDB                                │
└─────────────────────────────────────────────────────────────┘
```

### Integration Pattern

These skills guide you through implementing:

1. **Resource Registration** - Register resources in Kessel Inventory
2. **Permission Management** - Create relations in Kessel Relations API
3. **Authorization Checks** - Check permissions via SpiceDB
4. **Caching Strategy** - Multi-tier caching for performance
5. **Migration** - Dual-mode operation for safe rollout

## Common Patterns

### Pattern: Simple CRUD

**When:** Basic create/read/update/delete permissions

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

### Pattern: Hierarchical Inheritance

**When:** Permissions granted at parent level flow to children

**Example:** Cluster admin → can manage all nodes in cluster

**Schema:**
```zed
definition myservice/cluster {
    relation workspace: rbac/workspace
    relation admin: rbac/principal | rbac/role_binding#subject
    
    permission manage = workspace->admin + admin
}

definition myservice/node {
    relation cluster: myservice/cluster
    
    permission manage = cluster->manage
}
```

### Pattern: Multi-Workspace Sharing

**When:** Resources belong to multiple workspaces/teams

**Example:** Shared cluster used by multiple teams

**Schema:**
```zed
definition myservice/shared_resource {
    relation primary_workspace: rbac/workspace
    relation shared_with: rbac/workspace
    
    permission admin = primary_workspace->admin
    permission view = admin + shared_with->view + primary_workspace->view
}
```

### Pattern: Permission Intersections

**When:** Access requires multiple permissions

**Example:** View cost data for specific account + cluster combination

**Schema:**
```zed
definition myservice/cost_data {
    relation aws_account: myservice/aws_account
    relation cluster: myservice/cluster
    relation viewer: rbac/principal
    
    permission view = viewer & aws_account->view & cluster->view
}
```

[View all patterns →](docs/patterns.md)

## Performance Guidelines

### Target SLAs

```yaml
Latency:
  P50: < 10ms
  P99: < 100ms
  P99.9: < 500ms

Throughput:
  Min: 1000 checks/second
  Peak: 10000 checks/second

Cache:
  Hit_Ratio: > 95%
  TTL: 300 seconds
```

### Optimization Strategies

1. **Multi-Tier Caching**
   ```python
   # L1: In-memory cache (< 1ms)
   # L2: Redis cache (< 5ms)
   # L3: Kessel API (< 50ms)
   ```

2. **Bulk Operations**
   ```python
   # Check 100 resources in one API call
   kessel.bulk_check_permissions(user, resources, permission)
   ```

3. **Permission Prefetching**
   ```python
   # Warm cache for common queries
   cache_warmer.prefetch_user_permissions(user)
   ```

[Performance best practices →](docs/performance.md)

## Documentation

- [Installation Guide](docs/installation.md)
- [Quick Start Tutorial](docs/quick-start.md)
- [Skill Reference](docs/skills-reference.md)
- [Pattern Library](docs/patterns.md)
- [Performance Guide](docs/performance.md)
- [Migration Strategies](docs/migration.md)
- [Troubleshooting](docs/troubleshooting.md)
- [FAQ](docs/faq.md)

## Real-World Use Cases

These skills are based on production integrations:

- **Cost Management** - Multi-cloud authorization with complex intersections
- **Asset Inventory** - Hierarchical resource management
- **Notification Service** - Multi-workspace sharing
- **CI/CD Platform** - Organization → project → pipeline hierarchy

[Read case studies →](docs/case-studies.md)

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for:

- How to add new patterns
- How to improve existing skills
- How to submit bug reports
- How to request features

## Community

- **Issues:** [GitHub Issues](https://github.com/yourusername/kessel-agent-skills/issues)
- **Discussions:** [GitHub Discussions](https://github.com/yourusername/kessel-agent-skills/discussions)
- **Kessel Project:** [project-kessel](https://github.com/project-kessel)
- **SpiceDB:** [authzed/spicedb](https://github.com/authzed/spicedb)

## License

This project is licensed under the Apache License 2.0 - see [LICENSE](LICENSE) file for details.

## Acknowledgments

- Based on production patterns from Red Hat's Kessel integrations
- Inspired by the [Cost Management Kessel integration](https://github.com/project-kessel)
- Built for use with [Claude Code](https://claude.ai/code)
- Powered by [SpiceDB](https://github.com/authzed/spicedb)

## Roadmap

- [ ] Additional pattern library (ABAC, PBAC)
- [ ] Performance benchmarking tools
- [ ] Migration automation scripts
- [ ] Integration testing frameworks
- [ ] Monitoring dashboard templates
- [ ] Cost optimization guidance

---

<div align="center">

**Built with ❤️ for teams integrating with Kessel**

[Get Started](#quick-start) • [View Examples](examples/) • [Read Docs](docs/)

</div>