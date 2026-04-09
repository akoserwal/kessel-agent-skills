# Installation Guide

This guide covers installing and setting up Kessel Agent Skills for Claude Code.

## Prerequisites

### Required

- **Claude Code** (CLI, Desktop, or Web)
  - CLI: [Install Claude Code CLI](https://claude.ai/code)
  - Desktop: [Download Claude Code Desktop](https://claude.ai/code)
  - Web: [Access claude.ai/code](https://claude.ai/code)

- **Git** (for cloning repository)
  ```bash
  git --version
  # Should show git version 2.x or higher
  ```

### Optional but Recommended

- **SpiceDB CLI** (for schema validation)
  ```bash
  # macOS
  brew install authzed/tap/spicedb
  
  # Linux
  curl -L https://github.com/authzed/spicedb/releases/latest/download/spicedb_linux_amd64.tar.gz | tar -xz
  sudo mv spicedb /usr/local/bin/
  
  # Verify
  spicedb version
  ```

- **Docker** (for local Kessel testing)
  ```bash
  docker --version
  # Should show Docker version 20.x or higher
  ```

## Installation Methods

### Method 1: Global Installation (Recommended)

Install skills globally so they're available in all projects:

```bash
# Clone repository
git clone https://github.com/yourusername/kessel-agent-skills.git
cd kessel-agent-skills

# Copy skills to global Claude Code directory
mkdir -p ~/.claude/skills
cp skills/*.md ~/.claude/skills/

# Verify installation
ls ~/.claude/skills
# Should show: kessel-analyze-service.md, kessel-design-schema.md, etc.
```

### Method 2: Project-Specific Installation

Install skills for a specific project only:

```bash
# Navigate to your project
cd /path/to/your/project

# Clone repository
git clone https://github.com/yourusername/kessel-agent-skills.git

# Create project skills directory
mkdir -p .claude/skills

# Copy skills
cp kessel-agent-skills/skills/*.md .claude/skills/

# Add to .gitignore if you don't want to commit skills
echo ".claude/skills/" >> .gitignore
```

### Method 3: Symlink Installation (For Development)

Symlink skills if you're developing or contributing:

```bash
# Clone repository
git clone https://github.com/yourusername/kessel-agent-skills.git
cd kessel-agent-skills

# Create global skills directory
mkdir -p ~/.claude/skills

# Symlink each skill
ln -s $(pwd)/skills/kessel-analyze-service.md ~/.claude/skills/
ln -s $(pwd)/skills/kessel-design-schema.md ~/.claude/skills/
ln -s $(pwd)/skills/kessel-integration-plan.md ~/.claude/skills/
ln -s $(pwd)/skills/kessel-validate-design.md ~/.claude/skills/

# Now changes to the repo are immediately reflected
```

## Verify Installation

### 1. Check Files Exist

```bash
# Global installation
ls ~/.claude/skills/kessel-*.md

# Project installation
ls .claude/skills/kessel-*.md
```

Expected output:
```
kessel-analyze-service.md
kessel-design-schema.md
kessel-integration-plan.md
kessel-validate-design.md
```

### 2. Test in Claude Code

**CLI:**
```bash
claude-code

# At the prompt, type:
/kessel-analyze-service

# You should see skill information or be prompted for input
```

**Desktop:**
1. Open Claude Code Desktop
2. Type `/kessel-analyze-service`
3. Skill should appear in autocomplete

**Web:**
1. Go to [claude.ai/code](https://claude.ai/code)
2. Type `/kessel-analyze-service`
3. Skill should be available

### 3. Run Test Analysis

```bash
claude-code

# Test with simple prompt
/kessel-analyze-service

Our notification service needs:
- Send notifications to users
- Owner and recipient roles
- Basic CRUD permissions
```

If the skill generates an analysis document, installation is successful!

## Configuration

### Skill Settings

Skills use Claude Code's default settings. You can configure:

#### Model Selection

Skills default to `sonnet`. To override:

1. **Via prompt:**
   ```bash
   /kessel-analyze-service --model opus
   ```

2. **Via Claude Code settings:**
   ```json
   // ~/.claude/config.json
   {
     "defaultModel": "opus"
   }
   ```

#### Output Directory

By default, skills create `investigate-{service}/` directories. To customize:

```bash
# Specify in your prompt
/kessel-analyze-service

Analyze the notification service.
Output directory: analysis/notifications/
```

### Environment Setup

For local Kessel testing:

```bash
# Create docker-compose.yml
cat > docker-compose.yml <<EOF
version: '3.8'
services:
  spicedb:
    image: authzed/spicedb:latest
    command: serve --grpc-preshared-key "secretkey"
    ports:
      - "50051:50051"
      - "8443:8443"
    environment:
      - SPICEDB_GRPC_PRESHARED_KEY=secretkey
      - SPICEDB_DATASTORE_ENGINE=memory
EOF

# Start SpiceDB
docker-compose up -d

# Verify
spicedb validate --endpoint localhost:50051 --token secretkey schema.zed
```

## Updating Skills

### Update Global Installation

```bash
cd kessel-agent-skills

# Pull latest changes
git pull origin main

# Update skills
cp skills/*.md ~/.claude/skills/
```

### Update Project Installation

```bash
cd /path/to/your/project

# Update repository
cd kessel-agent-skills
git pull origin main
cd ..

# Update skills
cp kessel-agent-skills/skills/*.md .claude/skills/
```

### Update Symlinked Installation

```bash
cd kessel-agent-skills

# Just pull latest - symlinks automatically use new version
git pull origin main
```

## Troubleshooting

### Skills Not Found

**Problem:** Claude Code doesn't recognize `/kessel-analyze-service`

**Solutions:**

1. **Check file location:**
   ```bash
   ls ~/.claude/skills/kessel-*.md
   # Or for project: ls .claude/skills/kessel-*.md
   ```

2. **Check file names:**
   Skills must end in `.md` and match the `name:` in frontmatter

3. **Restart Claude Code:**
   ```bash
   # CLI: Exit and restart
   # Desktop: Quit and reopen application
   # Web: Refresh browser
   ```

4. **Check permissions:**
   ```bash
   chmod 644 ~/.claude/skills/kessel-*.md
   ```

### Skills Error on Execution

**Problem:** Skill runs but produces errors

**Solutions:**

1. **Check Claude Code version:**
   ```bash
   claude-code --version
   # Update if < v1.0
   ```

2. **Check skill syntax:**
   ```bash
   # Validate frontmatter
   head -n 10 ~/.claude/skills/kessel-analyze-service.md
   ```

3. **Enable debug mode:**
   ```bash
   export CLAUDE_DEBUG=1
   claude-code
   ```

### Permission Denied

**Problem:** Cannot write to `~/.claude/skills/`

**Solutions:**

```bash
# Create directory with correct permissions
mkdir -p ~/.claude/skills
chmod 755 ~/.claude/skills

# Copy with correct permissions
cp skills/*.md ~/.claude/skills/
chmod 644 ~/.claude/skills/kessel-*.md
```

### SpiceDB Validation Fails

**Problem:** `spicedb validate` command not found

**Solutions:**

1. **Install SpiceDB CLI:**
   ```bash
   # macOS
   brew install authzed/tap/spicedb
   
   # Linux
   curl -L https://github.com/authzed/spicedb/releases/latest/download/spicedb_linux_amd64.tar.gz | tar -xz
   sudo mv spicedb /usr/local/bin/
   ```

2. **Use Docker instead:**
   ```bash
   docker run --rm -v $(pwd):/work authzed/spicedb validate /work/schema.zed
   ```

## Uninstallation

### Remove Global Installation

```bash
rm ~/.claude/skills/kessel-*.md
```

### Remove Project Installation

```bash
rm -rf .claude/skills/kessel-*.md
# Or remove entire directory
rm -rf .claude/
```

### Remove Symlinked Installation

```bash
# Remove symlinks
rm ~/.claude/skills/kessel-*.md

# Optionally remove cloned repository
rm -rf kessel-agent-skills/
```

## Next Steps

After installation:

1. **Read the Quick Start:** [Quick Start Guide](quick-start.md)
2. **Try an Example:** [Simple CRUD Example](../examples/simple-crud-service.md)
3. **Explore Patterns:** [Pattern Library](patterns.md)
4. **Review Skills:** [Skills Reference](skills-reference.md)

## Getting Help

- **Installation Issues:** [GitHub Issues](https://github.com/yourusername/kessel-agent-skills/issues)
- **General Questions:** [GitHub Discussions](https://github.com/yourusername/kessel-agent-skills/discussions)
- **Claude Code Help:** [Claude Code Documentation](https://claude.ai/code/docs)