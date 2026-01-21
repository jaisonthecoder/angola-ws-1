# Nx Workspace Scripts - Complete Reference Guide

## Table of Contents
1. [Workspace Management](#workspace-management)
2. [Application Generation](#application-generation)
3. [Library Generation](#library-generation)
4. [Component Generation](#component-generation)
5. [Build Commands](#build-commands)
6. [Serve Commands](#serve-commands)
7. [Test Commands](#test-commands)
8. [Lint Commands](#lint-commands)
9. [Affected Commands](#affected-commands)
10. [Dependency Graph](#dependency-graph)
11. [Migration Commands](#migration-commands)
12. [Docker Commands](#docker-commands)
13. [Optimization Commands](#optimization-commands)

---

## Workspace Management

### `npx create-nx-workspace`
**Purpose:** Initialize a new Nx workspace

**Usage:**
```bash
npx create-nx-workspace@latest <workspace-name> [options]
```

**When to Use:**
- Starting a new project from scratch
- Creating a new monorepo structure
- Setting up micro-frontend architecture

**Common Options:**
- `--preset=empty` - Empty workspace
- `--preset=angular-monorepo` - Angular-specific workspace
- `--packageManager=npm` - Specify package manager (npm, yarn, pnpm)
- `--nxCloud=false` - Disable Nx Cloud integration

**Examples:**
```bash
# Create empty workspace with npm
npx create-nx-workspace@latest my-workspace --preset=empty --packageManager=npm

# Create Angular workspace
npx create-nx-workspace@latest my-workspace --preset=angular-monorepo --packageManager=npm
```

**Best Practice:** Always use `--preset=empty` for maximum flexibility in configuring your workspace.

---

### `nx reset`
**Purpose:** Clear cached Nx artifacts and daemon

**Usage:**
```bash
nx reset
```

**When to Use:**
- After upgrading Nx or Angular versions
- When experiencing cache-related build issues
- After changing workspace configuration
- When builds produce unexpected results
- Troubleshooting workspace issues

**What It Clears:**
- `.nx/cache` directory
- `node_modules/.cache`
- Daemon socket connections

**Example Workflow:**
```bash
nx reset
npm install
nx build --all
```

**Best Practice:** Run `nx reset` after major dependency updates.

---

### `nx repair`
**Purpose:** Repair workspace configuration and fix common issues

**Usage:**
```bash
nx repair
```

**When to Use:**
- After manual edits to workspace configuration
- When project.json files are out of sync
- After failed migrations
- Fixing corrupted workspace structure

**What It Repairs:**
- Project configuration files
- Workspace configuration
- Cache configuration
- Plugin installations

**Best Practice:** Run before opening issues on Nx GitHub repository.

---

## Application Generation

### `nx g @nx/angular:host`
**Purpose:** Generate a Module Federation host application (shell)

**Usage:**
```bash
nx g @nx/angular:host <app-name> [options]
```

**When to Use:**
- Creating the main container application for micro-frontends
- Setting up the shell that will load remote applications
- Building the entry point for your micro-frontend architecture

**Key Options:**
- `--directory=<path>` - Specify directory (e.g., apps/shell-apps)
- `--routing` - Add Angular routing
- `--style=scss|css|less` - Stylesheet format
- `--standalone` - Use standalone components (Angular 14+)
- `--port=<number>` - Development server port (default: 4200)
- `--dynamic` - Enable dynamic module federation

**Examples:**
```bash
# Basic host application
nx g @nx/angular:host shell --directory=apps/shell-apps --style=scss --standalone

# Host with dynamic federation
nx g @nx/angular:host shell --directory=apps/shell-apps --dynamic --port=4200

# Host with specific remotes
nx g @nx/angular:host shell --directory=apps/shell-apps --remotes=team-a-app,team-b-app
```

**When NOT to Use:**
- When you need a standalone application without module federation
- For remote applications (use `nx g @nx/angular:remote` instead)

**Best Practice:** Use `--standalone` flag for Angular 14+ to leverage standalone components.

---

### `nx g @nx/angular:remote`
**Purpose:** Generate a Module Federation remote application (micro-app)

**Usage:**
```bash
nx g @nx/angular:remote <app-name> [options]
```

**When to Use:**
- Creating micro-frontend applications loaded by a host
- Building team-specific applications
- Developing independently deployable features

**Key Options:**
- `--host=<host-name>` - Specify the host application
- `--directory=<path>` - Specify directory (e.g., apps/micro-apps)
- `--port=<number>` - Development server port
- `--style=scss|css|less` - Stylesheet format
- `--standalone` - Use standalone components

**Examples:**
```bash
# Remote linked to host
nx g @nx/angular:remote team-a-app --host=shell --directory=apps/micro-apps --port=4201

# Standalone remote (no host)
nx g @nx/angular:remote team-a-app --directory=apps/micro-apps --port=4201 --standalone

# Remote with SCSS styling
nx g @nx/angular:remote team-b-app --host=shell --directory=apps/micro-apps --style=scss
```

**Best Practice:** Always specify `--directory=apps/micro-apps` to organize micro-apps separately.

---

### `nx g @nx/angular:application`
**Purpose:** Generate a standard Angular application (non-federated)

**Usage:**
```bash
nx g @nx/angular:app <app-name> [options]
```

**When to Use:**
- Creating a standalone Angular application
- Building applications that don't require module federation
- Developing monolithic applications

**Key Options:**
- `--directory=<path>` - Specify directory
- `--routing` - Add Angular routing
- `--style=scss|css|less` - Stylesheet format
- `--standalone` - Use standalone components
- `--prefix=<prefix>` - Component selector prefix
- `--skipTests` - Skip test file generation

**Examples:**
```bash
# Basic application
nx g @nx/angular:app my-app --routing --style=scss

# Application with custom prefix
nx g @nx/angular:app admin-portal --prefix=admin --standalone

# Application in subdirectory
nx g @nx/angular:app dashboard --directory=apps/internal --routing
```

**When NOT to Use:**
- When building micro-frontends (use `nx g @nx/angular:host` or `nx g @nx/angular:remote`)

**Best Practice:** Use for admin panels, internal tools, or standalone applications.

---

## Library Generation

### `nx g @nx/angular:library`
**Purpose:** Generate a shared library

**Usage:**
```bash
nx g @nx/angular:lib <library-name> [options]
```

**When to Use:**
- Creating shared UI component libraries
- Building data access libraries
- Creating utility libraries
- Organizing domain-specific code
- Sharing code between applications

**Key Options:**
- `--directory=<path>` - Library directory (e.g., libs/shared)
- `--importPath=<path>` - TypeScript import path (e.g., @workspace/ui)
- `--buildable` - Make library independently buildable
- `--publishable` - Make library publishable to npm
- `--standalone` - Use standalone components
- `--style=scss|css|less` - Stylesheet format
- `--skipModule` - Skip module generation

**Examples:**
```bash
# Shared UI components library
nx g @nx/angular:lib ui-components \
  --directory=libs/shared \
  --importPath=@workspace/shared/ui-components \
  --buildable \
  --standalone \
  --style=scss

# Data access library
nx g @nx/angular:lib data-access \
  --directory=libs/shared \
  --importPath=@workspace/shared/data-access \
  --buildable

# Publishable library
nx g @nx/angular:lib design-system \
  --publishable \
  --importPath=@myorg/design-system

# Utility library (no Angular dependencies)
nx g @nx/angular:lib utils \
  --directory=libs/shared \
  --importPath=@workspace/shared/utils \
  --skipModule
```

**When to Use Each Flag:**
- `--buildable`: When you want faster incremental builds
- `--publishable`: When sharing library outside the monorepo
- `--standalone`: For Angular 14+ with standalone components
- `--skipModule`: For utility libraries without Angular components

**Best Practice:** Use `--directory=libs/shared` for truly shared libraries, and `--directory=libs/feature` for feature-specific libraries.

---

## Component Generation

### `nx g @nx/angular:component`
**Purpose:** Generate an Angular component

**Usage:**
```bash
nx g @nx/angular:component <component-name> [options]
```

**When to Use:**
- Adding new UI components to applications or libraries
- Creating reusable component modules
- Building feature components

**Key Options:**
- `--project=<project-name>` - Target project
- `--path=<path>` - Component location
- `--export` - Export from module
- `--standalone` - Create standalone component
- `--changeDetection=OnPush|Default` - Change detection strategy
- `--skipTests` - Skip test generation
- `--style=scss|css|less` - Stylesheet format
- `--inlineStyle` - Use inline styles
- `--inlineTemplate` - Use inline template
- `--flat` - Create component in directory without subfolder

**Examples:**
```bash
# Standalone component with separate files
nx g @nx/angular:component button \
  --project=ui-components \
  --standalone \
  --changeDetection=OnPush \
  --style=scss

# Component in specific path
nx g @nx/angular:component features/user-profile \
  --project=team-a-app \
  --standalone

# Component with inline template and styles
nx g @nx/angular:component loading-spinner \
  --project=ui-components \
  --inlineStyle \
  --inlineTemplate

# Exported component
nx g @nx/angular:component card \
  --project=ui-components \
  --export \
  --standalone
```

**Critical Requirements for Angular 20:**
- ✅ Always use `--standalone` flag
- ✅ Never use `--inlineTemplate` or `--inlineStyle` (use separate files)
- ✅ Use `--changeDetection=OnPush` for performance
- ✅ Use `--style=scss` for consistency

**Best Practice:** Generate components in shared libraries for reusability.

---

### `nx g @nx/angular:service`
**Purpose:** Generate an Angular service

**Usage:**
```bash
nx g @nx/angular:service <service-name> [options]
```

**When to Use:**
- Creating business logic services
- Building data access layers
- Implementing state management
- Creating utility services

**Key Options:**
- `--project=<project-name>` - Target project
- `--path=<path>` - Service location
- `--skipTests` - Skip test generation
- `--flat` - Create without subfolder

**Examples:**
```bash
# Service in data-access library
nx g @nx/angular:service user \
  --project=data-access \
  --path=libs/shared/data-access/src/lib/services

# API service
nx g @nx/angular:service api/products \
  --project=data-access

# State management service
nx g @nx/angular:service store/cart \
  --project=team-a-app
```

**Best Practice:** Place services in data-access libraries, not in component libraries.

---

### `nx g @nx/angular:guard`
**Purpose:** Generate an Angular route guard

**Usage:**
```bash
nx g @nx/angular:guard <guard-name> [options]
```

**When to Use:**
- Implementing route protection
- Adding authentication checks
- Creating authorization logic
- Implementing role-based access control

**Key Options:**
- `--project=<project-name>` - Target project
- `--implements=CanActivate|CanActivateChild|CanDeactivate|CanLoad` - Guard type
- `--functional` - Generate functional guard (recommended)

**Examples:**
```bash
# Authentication guard
nx g @nx/angular:guard auth \
  --project=auth \
  --implements=CanActivate \
  --functional

# Admin role guard
nx g @nx/angular:guard guards/admin \
  --project=auth \
  --implements=CanActivate \
  --functional
```

**Best Practice:** Use functional guards (Angular 14+) and place in auth library.

---

## Build Commands

### `nx build`
**Purpose:** Build a project

**Usage:**
```bash
nx build <project-name> [options]
```

**When to Use:**
- Creating production builds
- Generating distributable artifacts
- Preparing for deployment
- Validating build configuration

**Key Options:**
- `--configuration=production|development` - Build configuration
- `--prod` - Shorthand for production configuration
- `--outputPath=<path>` - Custom output directory
- `--optimization` - Enable/disable optimizations
- `--sourceMap` - Generate source maps
- `--watch` - Watch mode for continuous builds
- `--verbose` - Show detailed build information

**Examples:**
```bash
# Development build
nx build shell

# Production build
nx build shell --configuration=production
nx build shell --prod  # Shorthand

# Build with custom output
nx build team-a-app --outputPath=dist/custom

# Watch mode for development
nx build team-a-app --watch

# Production build with source maps (debugging)
nx build shell --configuration=production --sourceMap
```

**When to Use Each Configuration:**
- Development: During active development, includes source maps
- Production: For deployment, fully optimized

**Best Practice:** Always use `--configuration=production` for deployments.

---

### `nx run-many --target=build`
**Purpose:** Build multiple projects in parallel

**Usage:**
```bash
nx run-many --target=build [options]
```

**When to Use:**
- Building all applications at once
- CI/CD pipeline builds
- Full workspace builds
- Preparing multiple deployments
- Validating entire workspace

**Key Options:**
- `--all` - Build all projects
- `--projects=<p1,p2>` - Specific projects (comma-separated)
- `--parallel=<number>` - Number of parallel processes
- `--configuration=<config>` - Build configuration
- `--skip-nx-cache` - Skip Nx cache
- `--verbose` - Show detailed output
- `--exclude=<projects>` - Exclude specific projects

**Examples:**
```bash
# Build all projects
nx run-many --target=build --all

# Build specific projects
nx run-many --target=build --projects=shell,team-a-app,team-b-app

# Parallel builds (4 processes)
nx run-many --target=build --all --parallel=4

# Production build all
nx run-many --target=build --all --configuration=production

# Build with maximum parallelization (use all CPU cores)
nx run-many --target=build --all --parallel=$(nproc)

# Build all except specific projects
nx run-many --target=build --all --exclude=team-c-app
```

**Performance Tips:**
- Use `--parallel` to speed up builds
- Set parallel value to number of CPU cores or slightly less
- Use `--skip-nx-cache` only when debugging cache issues

**Best Practice:** Use in CI/CD pipelines with `--configuration=production --parallel`.

---

### `nx affected --target=build`
**Purpose:** Build only affected projects

**Usage:**
```bash
nx affected --target=build [options]
```

**When to Use:**
- CI/CD builds to save time
- Feature branch builds
- Pull request validation
- Incremental builds
- When only specific changes matter

**Key Options:**
- `--base=<branch>` - Base branch for comparison (default: main)
- `--head=<branch>` - Head branch for comparison (default: HEAD)
- `--parallel=<number>` - Parallel execution
- `--configuration=<config>` - Build configuration
- `--exclude=<projects>` - Exclude projects
- `--only-failed` - Only build previously failed projects

**Examples:**
```bash
# Build affected projects
nx affected --target=build

# Compare against specific branch
nx affected --target=build --base=main --head=feature-branch

# Parallel affected builds
nx affected --target=build --parallel=4

# Production build affected
nx affected --target=build --configuration=production

# Affected since last commit
nx affected --target=build --base=HEAD~1

# Affected with specific base
nx affected --target=build --base=origin/main --head=HEAD
```

**How It Works:**
1. Compares current branch against base branch
2. Identifies changed files
3. Uses dependency graph to find affected projects
4. Builds only those projects

**Best Practice:** Use in CI/CD to significantly reduce build times.

---

## Serve Commands

### `nx serve`
**Purpose:** Serve an application in development mode

**Usage:**
```bash
nx serve <project-name> [options]
```

**When to Use:**
- Local development
- Testing features
- Debugging
- Hot reload development

**Key Options:**
- `--port=<number>` - Development server port
- `--host=<host>` - Hostname (default: localhost)
- `--open` - Open browser automatically
- `--ssl` - Serve over HTTPS
- `--proxy-config=<path>` - Proxy configuration file
- `--hmr` - Enable hot module replacement
- `--configuration=<config>` - Serve configuration
- `--verbose` - Show detailed output

**Examples:**
```bash
# Basic serve
nx serve shell

# Custom port
nx serve team-a-app --port=4300

# Open browser automatically
nx serve shell --open

# HTTPS with HMR
nx serve shell --ssl --hmr

# With proxy configuration (for API calls)
nx serve shell --proxy-config=proxy.conf.json

# Serve with production configuration (testing)
nx serve shell --configuration=production
```

**Proxy Configuration Example (proxy.conf.json):**
```json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false,
    "changeOrigin": true
  }
}
```

**Best Practice:** Use `--hmr` for faster development experience.

---

### `nx run-many --target=serve`
**Purpose:** Serve multiple applications simultaneously

**Usage:**
```bash
nx run-many --target=serve [options]
```

**When to Use:**
- Developing micro-frontends (host + remotes)
- Testing application integration
- Full-stack development
- Multi-application debugging
- End-to-end testing setup

**Key Options:**
- `--projects=<p1,p2>` - Specific projects (comma-separated)
- `--parallel=<number>` - Number of parallel serves
- `--all` - Serve all projects (use with caution - port conflicts)

**Examples:**
```bash
# Serve host and all remotes for micro-frontend
nx run-many --target=serve \
  --projects=shell,team-a-app,team-b-app,team-c-app \
  --parallel=4

# Serve host and one remote
nx run-many --target=serve --projects=shell,team-a-app --parallel=2

# Serve all apps (careful with port conflicts)
nx run-many --target=serve --all --parallel=3
```

**Best Practice:** Create npm scripts for common serve combinations:
```json
{
  "scripts": {
    "start:all": "nx run-many --target=serve --projects=shell,team-a-app,team-b-app,team-c-app --parallel=4",
    "start:team-a": "nx run-many --target=serve --projects=shell,team-a-app --parallel=2",
    "start:team-b": "nx run-many --target=serve --projects=shell,team-b-app --parallel=2"
  }
}
```

---

## Test Commands

### `nx test`
**Purpose:** Run unit tests for a project

**Usage:**
```bash
nx test <project-name> [options]
```

**When to Use:**
- Running unit tests during development
- Validating code changes
- Test-driven development (TDD)
- Pre-commit validation
- Debugging failing tests

**Key Options:**
- `--watch` - Watch mode (re-run on file changes)
- `--code-coverage` - Generate coverage report
- `--bail` - Stop on first test failure
- `--maxWorkers=<number>` - Jest workers
- `--testPathPattern=<pattern>` - Test file pattern
- `--updateSnapshot` - Update Jest snapshots
- `--verbose` - Show detailed output

**Examples:**
```bash
# Run tests
nx test shell

# Watch mode for TDD
nx test shell --watch

# With coverage
nx test shell --code-coverage

# Specific test file
nx test shell --testPathPattern=user.service

# Update snapshots
nx test shell --updateSnapshot

# Single run with coverage and bail
nx test shell --code-coverage --bail

# Debug with verbose output
nx test shell --verbose --maxWorkers=1
```

**Coverage Thresholds:** Set in `jest.config.js`:
```javascript
module.exports = {
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

**Best Practice:** Use `--watch` during development, `--code-coverage` in CI/CD.

---

### `nx run-many --target=test`
**Purpose:** Run tests for multiple projects

**Usage:**
```bash
nx run-many --target=test [options]
```

**When to Use:**
- CI/CD test suites
- Pre-deployment validation
- Full workspace testing
- Regression testing
- Quality gates

**Key Options:**
- `--all` - Test all projects
- `--projects=<p1,p2>` - Specific projects
- `--parallel=<number>` - Parallel execution
- `--code-coverage` - Coverage for all
- `--skip-nx-cache` - Skip cache

**Examples:**
```bash
# Test all projects
nx run-many --target=test --all

# Test specific projects
nx run-many --target=test --projects=shell,team-a-app

# Parallel testing
nx run-many --target=test --all --parallel=4

# All with coverage
nx run-many --target=test --all --code-coverage

# Test without cache
nx run-many --target=test --all --skip-nx-cache
```

**Best Practice:** Use `--parallel` in CI/CD to speed up test execution.

---

### `nx affected --target=test`
**Purpose:** Test only affected projects

**Usage:**
```bash
nx affected --target=test [options]
```

**When to Use:**
- CI/CD optimization
- Pull request validation
- Quick feedback loops
- Incremental testing
- Feature branch testing

**Key Options:**
- `--base=<branch>` - Base branch
- `--head=<branch>` - Head branch
- `--parallel=<number>` - Parallel execution
- `--code-coverage` - Generate coverage

**Examples:**
```bash
# Test affected
nx affected --target=test

# Affected with coverage
nx affected --target=test --code-coverage

# Parallel affected tests
nx affected --target=test --parallel=4

# Affected since last commit
nx affected --target=test --base=HEAD~1

# Affected in PR
nx affected --target=test --base=origin/main --head=HEAD
```

**Best Practice:** Essential for CI/CD to reduce testing time in large monorepos.

---

### `nx e2e`
**Purpose:** Run end-to-end tests

**Usage:**
```bash
nx e2e <project-name-e2e> [options]
```

**When to Use:**
- Integration testing
- User flow validation
- Regression testing
- Pre-release testing
- Cross-application testing

**Key Options:**
- `--watch` - Watch mode (Cypress)
- `--headed` - Show browser (Cypress)
- `--browser=<browser>` - Specific browser (chrome, firefox, edge)
- `--baseUrl=<url>` - Custom base URL
- `--devServerTarget=<target>` - Dev server to start

**Examples:**
```bash
# Run e2e tests
nx e2e shell-e2e

# Cypress interactive mode
nx e2e shell-e2e --watch

# Headed mode with browser visible
nx e2e shell-e2e --headed --browser=chrome

# Against staging environment
nx e2e shell-e2e --baseUrl=https://staging.example.com

# Without starting dev server
nx e2e shell-e2e --devServerTarget=
```

**Best Practice:** Run in CI/CD against deployed environments, use `--watch` locally.

---

## Lint Commands

### `nx lint`
**Purpose:** Lint a project for code quality issues

**Usage:**
```bash
nx lint <project-name> [options]
```

**When to Use:**
- Code quality checks
- Pre-commit validation
- CI/CD quality gates
- Code review preparation
- Enforcing code standards

**Key Options:**
- `--fix` - Auto-fix issues
- `--format=<format>` - Output format (stylish, json, checkstyle)
- `--quiet` - Report errors only
- `--max-warnings=<number>` - Maximum warnings allowed
- `--cache` - Enable caching

**Examples:**
```bash
# Lint project
nx lint shell

# Lint with auto-fix
nx lint shell --fix

# Lint with JSON output (for CI/CD)
nx lint shell --format=json

# Errors only
nx lint shell --quiet

# Fail on any warnings
nx lint shell --max-warnings=0

# Disable cache
nx lint shell --cache=false
```

**ESLint Configuration:** Customize in `.eslintrc.json`:
```json
{
  "extends": ["@nx/angular"],
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@angular-eslint/directive-selector": [
      "error",
      { "type": "attribute", "prefix": "app", "style": "camelCase" }
    ]
  }
}
```

**Best Practice:** Run with `--fix` during development, without `--fix` in CI/CD.

---

### `nx run-many --target=lint`
**Purpose:** Lint multiple projects

**Usage:**
```bash
nx run-many --target=lint [options]
```

**When to Use:**
- Full workspace linting
- CI/CD quality checks
- Code cleanup sessions
- Pre-release validation
- Enforcing standards across workspace

**Examples:**
```bash
# Lint all projects
nx run-many --target=lint --all

# Lint and fix all
nx run-many --target=lint --all --fix

# Parallel linting
nx run-many --target=lint --all --parallel=4

# Specific projects
nx run-many --target=lint --projects=shell,team-a-app

# Fail on warnings
nx run-many --target=lint --all --max-warnings=0
```

**Best Practice:** Run in pre-commit hooks and CI/CD pipelines.

---

### `nx affected --target=lint`
**Purpose:** Lint only affected projects

**Usage:**
```bash
nx affected --target=lint [options]
```

**When to Use:**
- PR validation
- Quick quality checks
- Incremental linting
- CI/CD optimization
- Feature branch validation

**Examples:**
```bash
# Lint affected
nx affected --target=lint

# Lint and fix affected
nx affected --target=lint --fix

# Parallel affected linting
nx affected --target=lint --parallel=4

# Affected with no warnings allowed
nx affected --target=lint --max-warnings=0
```

**Best Practice:** Use in PR pipelines to check only changed code.

---

## Affected Commands

### `nx affected:apps`
**Purpose:** Show affected applications

**Usage:**
```bash
nx affected:apps [options]
```

**When to Use:**
- Understanding change impact
- Planning deployments
- CI/CD decision making
- Change analysis
- Impact assessment

**Key Options:**
- `--base=<branch>` - Base branch
- `--head=<branch>` - Head branch
- `--plain` - Plain output format

**Examples:**
```bash
# Show affected apps
nx affected:apps

# Compare branches
nx affected:apps --base=main --head=feature-branch

# Plain format (for scripts)
nx affected:apps --plain
```

**Output Example:**
```
shell
team-a-app
```

**Best Practice:** Use in CI/CD scripts to determine which applications to deploy.

---

### `nx affected:libs`
**Purpose:** Show affected libraries

**Usage:**
```bash
nx affected:libs [options]
```

**When to Use:**
- Library change impact analysis
- Understanding dependencies
- Planning library updates
- Version management
- Breaking change assessment

**Examples:**
```bash
# Show affected libraries
nx affected:libs

# Compare against main
nx affected:libs --base=main

# Since last commit
nx affected:libs --base=HEAD~1
```

**Best Practice:** Review before publishing libraries or making breaking changes.

---

### `nx print-affected`
**Purpose:** Show detailed information about affected projects

**Usage:**
```bash
nx print-affected [options]
```

**When to Use:**
- Debugging affected calculations
- Understanding dependency changes
- CI/CD scripting
- Detailed change analysis
- Troubleshooting

**Key Options:**
- `--base=<branch>` - Base branch
- `--head=<branch>` - Head branch
- `--select=<field>` - Select specific fields (projects, tasks)

**Examples:**
```bash
# Print all affected details
nx print-affected

# Select only project names
nx print-affected --select=projects

# Compare specific branches
nx print-affected --base=main --head=develop

# JSON output for parsing
nx print-affected --select=projects | jq -r '.[]'
```

**Best Practice:** Use with `--select=projects` in CI/CD scripts.

---

## Dependency Graph

### `nx graph` (formerly `nx dep-graph`)
**Purpose:** Visualize project dependencies

**Usage:**
```bash
nx graph [options]
```

**When to Use:**
- Understanding project relationships
- Planning refactoring
- Identifying circular dependencies
- Architecture visualization
- Onboarding new developers
- Debugging build issues

**Key Options:**
- `--file=<path>` - Output to HTML file
- `--focus=<project>` - Focus on specific project
- `--exclude=<projects>` - Exclude projects
- `--groupByFolder` - Group by folder structure
- `--affected` - Show only affected projects
- `--watch` - Watch mode

**Examples:**
```bash
# Open interactive graph in browser
nx graph

# Focus on specific project
nx graph --focus=shell

# Show only affected projects
nx graph --affected

# Export to file
nx graph --file=dependency-graph.html

# Group by folder structure
nx graph --groupByFolder

# Exclude test projects
nx graph --exclude=*-e2e

# Watch mode (updates on file changes)
nx graph --watch
```

**What to Look For:**
- Circular dependencies (highlighted in red)
- Unexpected dependencies
- Library coupling
- Impact of changes

**Best Practice:** Review regularly to maintain clean architecture.

---

### `nx list`
**Purpose:** List installed and available plugins

**Usage:**
```bash
nx list [plugin-name]
```

**When to Use:**
- Discovering available generators
- Checking installed plugins
- Finding plugin capabilities
- Planning workspace extensions
- Troubleshooting

**Examples:**
```bash
# List all plugins
nx list

# Show Angular plugin capabilities
nx list @nx/angular

# Show React plugin
nx list @nx/react

# Show workspace plugin
nx list @nx/workspace
```

**Output Shows:**
- Available generators
- Available executors
- Plugin version
- Plugin description

**Best Practice:** Run before using generators to see available options.

---

## Migration Commands

### `nx migrate latest`
**Purpose:** Migrate workspace to latest Nx version

**Usage:**
```bash
nx migrate latest
```

**When to Use:**
- Updating to latest Nx version
- Getting new features
- Security updates
- Performance improvements
- Bug fixes

**Migration Process:**
1. Generates `migrations.json` file
2. Review migrations
3. Run `nx migrate --run-migrations`
4. Test workspace
5. Commit changes

**Examples:**
```bash
# Generate migration file for latest version
nx migrate latest

# Migrate to specific version
nx migrate 17.0.0

# Migrate to next major version
nx migrate next
```

**Generated migrations.json:**
```json
{
  "migrations": [
    {
      "version": "17.0.0",
      "description": "Update to Angular 17",
      "factory": "./src/migrations/update-17-0-0/update-17-0-0"
    }
  ]
}
```

**Best Practice:** Always review `migrations.json` before running migrations.

---

### `nx migrate --run-migrations`
**Purpose:** Execute pending migrations

**Usage:**
```bash
nx migrate --run-migrations [migrations-file]
```

**When to Use:**
- After generating migrations.json
- Applying workspace updates
- Package upgrades
- Configuration updates
- After reviewing migrations

**Key Options:**
- `--verbose` - Show detailed output
- `--if-exists` - Only run if file exists

**Examples:**
```bash
# Run migrations from default file
nx migrate --run-migrations

# Verbose mode
nx migrate --run-migrations --verbose

# Custom migrations file
nx migrate --run-migrations=custom-migrations.json

# Only if exists
nx migrate --run-migrations --if-exists
```

**Migration Workflow:**
```bash
# Step 1: Generate migrations
nx migrate latest

# Step 2: Review migrations.json
cat migrations.json

# Step 3: Run migrations
nx migrate --run-migrations

# Step 4: Clean up
rm migrations.json

# Step 5: Install dependencies
npm install

# Step 6: Test workspace
nx run-many --target=test --all
```

**Best Practices:**
1. Commit before migrating
2. Review migrations.json carefully
3. Run in clean working tree
4. Test thoroughly after migrations
5. Update one major version at a time
6. Keep backup of workspace

---

## Docker Commands

### `docker-compose build`
**Purpose:** Build Docker images for all services

**Usage:**
```bash
docker-compose build [options]
```

**When to Use:**
- Building container images for deployment
- Creating production artifacts
- Testing containerized applications
- CI/CD pipeline execution

**Key Options:**
- `--no-cache` - Build without cache
- `--pull` - Always pull newer version of base image
- `--parallel` - Build images in parallel
- `--build-arg` - Set build-time variables

**Examples:**
```bash
# Build all images
docker-compose build

# Build without cache
docker-compose build --no-cache

# Build specific service
docker-compose build shell

# Build with build arguments
docker-compose build --build-arg NODE_VERSION=20

# Parallel build
docker-compose build --parallel
```

**Best Practice:** Use `--no-cache` in CI/CD to ensure clean builds.

---

### `docker-compose up`
**Purpose:** Start all Docker containers

**Usage:**
```bash
docker-compose up [options]
```

**When to Use:**
- Starting all micro-frontend applications
- Testing full system integration
- Local containerized development
- Demonstrating the system

**Key Options:**
- `-d` - Detached mode (background)
- `--build` - Build images before starting
- `--force-recreate` - Recreate containers
- `--remove-orphans` - Remove unused containers

**Examples:**
```bash
# Start all services
docker-compose up

# Start in background
docker-compose up -d

# Build and start
docker-compose up --build

# Start specific service
docker-compose up shell

# Force recreate all containers
docker-compose up --force-recreate
```

**Best Practice:** Use `-d` for long-running services, without `-d` for debugging.

---

### `docker-compose down`
**Purpose:** Stop and remove containers

**Usage:**
```bash
docker-compose down [options]
```

**When to Use:**
- Stopping all services
- Cleaning up containers
- Resetting environment
- Before rebuilding

**Key Options:**
- `-v` - Remove volumes
- `--rmi all` - Remove all images
- `--remove-orphans` - Remove unused containers

**Examples:**
```bash
# Stop and remove containers
docker-compose down

# Remove volumes too
docker-compose down -v

# Remove all images
docker-compose down --rmi all

# Complete cleanup
docker-compose down -v --rmi all --remove-orphans
```

---

### `docker-compose logs`
**Purpose:** View container logs

**Usage:**
```bash
docker-compose logs [options] [service]
```

**When to Use:**
- Debugging container issues
- Monitoring application output
- Troubleshooting errors
- Checking startup logs

**Key Options:**
- `-f` - Follow log output (tail)
- `--tail=<number>` - Number of lines to show
- `-t` - Show timestamps

**Examples:**
```bash
# View all logs
docker-compose logs

# Follow logs (live)
docker-compose logs -f

# Logs for specific service
docker-compose logs shell

# Last 100 lines with timestamps
docker-compose logs --tail=100 -t

# Follow logs for specific service
docker-compose logs -f team-a-app
```

**Best Practice:** Use `-f` to monitor application startup and errors.

---

## Optimization Commands

### `nx format:write`
**Purpose:** Format all files in the workspace

**Usage:**
```bash
nx format:write [options]
```

**When to Use:**
- Before committing
- During code cleanup
- Standardizing formatting
- Pre-merge preparation
- Enforcing code style

**Key Options:**
- `--all` - Format all files
- `--uncommitted` - Format uncommitted files only
- `--untracked` - Include untracked files
- `--projects=<projects>` - Format specific projects
- `--libs-and-apps` - Format libs and apps only

**Examples:**
```bash
# Format all files
nx format:write --all

# Format only uncommitted files
nx format:write --uncommitted

# Format specific projects
nx format:write --projects=shell,team-a-app

# Format only libs and apps (skip config files)
nx format:write --libs-and-apps
```

**Best Practice:** Run `--uncommitted` before committing, `--all` during cleanup.

---

### `nx format:check`
**Purpose:** Check if files are formatted correctly

**Usage:**
```bash
nx format:check [options]
```

**When to Use:**
- CI/CD validation
- Pre-commit hooks
- Code review checks
- Quality gates
- Enforcing standards

**Examples:**
```bash
# Check all files
nx format:check --all

# Check uncommitted files
nx format:check --uncommitted

# Check specific projects
nx format:check --projects=shell
```

**Best Practice:** Use in CI/CD pipelines to enforce formatting standards.

---

### `nx workspace-lint`
**Purpose:** Lint workspace structure and configuration

**Usage:**
```bash
nx workspace-lint
```

**When to Use:**
- Validating workspace structure
- Checking configuration correctness
- Enforcing standards
- CI/CD quality checks
- After manual config changes

**What It Checks:**
- Project configuration validity
- Workspace.json correctness
- Circular dependencies
- Invalid imports
- Project structure

**Examples:**
```bash
# Lint workspace
nx workspace-lint
```

**Best Practice:** Run in CI/CD and pre-commit hooks.

---

## Advanced Patterns and Scripts

### Create Custom npm Scripts for Common Workflows

Add to `package.json`:

```json
{
  "scripts": {
    "// === DEVELOPMENT === //": "",
    "start": "nx serve shell",
    "start:all": "nx run-many --target=serve --projects=shell,team-a-app,team-b-app,team-c-app --parallel=4",
    "start:team-a": "nx run-many --target=serve --projects=shell,team-a-app --parallel=2",
    "start:team-b": "nx run-many --target=serve --projects=shell,team-b-app --parallel=2",
    "start:team-c": "nx run-many --target=serve --projects=shell,team-c-app --parallel=2",
    
    "// === BUILD === //": "",
    "build": "nx build shell",
    "build:all": "nx run-many --target=build --all --configuration=production --parallel=4",
    "build:shell": "nx build shell --configuration=production",
    "build:remotes": "nx run-many --target=build --projects=team-a-app,team-b-app,team-c-app --configuration=production",
    "build:affected": "nx affected --target=build --configuration=production --parallel=4",
    
    "// === TEST === //": "",
    "test": "nx test",
    "test:all": "nx run-many --target=test --all --parallel=4",
    "test:affected": "nx affected --target=test --parallel=4",
    "test:coverage": "nx run-many --target=test --all --code-coverage",
    "test:watch": "nx test --watch",
    
    "// === LINT === //": "",
    "lint": "nx workspace-lint && nx run-many --target=lint --all",
    "lint:fix": "nx run-many --target=lint --all --fix",
    "lint:affected": "nx affected --target=lint --fix",
    
    "// === FORMAT === //": "",
    "format": "nx format:write --all",
    "format:check": "nx format:check --all",
    "format:uncommitted": "nx format:write --uncommitted",
    
    "// === DOCKER === //": "",
    "docker:build": "docker-compose build",
    "docker:up": "docker-compose up -d",
    "docker:down": "docker-compose down",
    "docker:logs": "docker-compose logs -f",
    "docker:rebuild": "docker-compose down && docker-compose build && docker-compose up -d",
    "docker:clean": "docker-compose down -v --rmi all --remove-orphans",
    
    "// === UTILITIES === //": "",
    "graph": "nx graph",
    "affected": "nx print-affected",
    "clean": "nx reset && npm install",
    "update": "nx migrate latest",
    "migrate": "nx migrate --run-migrations"
  }
}
```

---

## CI/CD Optimization Strategies

### Strategy 1: Affected-Only Builds
```bash
# Only build/test/lint what changed
nx affected --target=build --base=origin/main --parallel=4
nx affected --target=test --base=origin/main --parallel=4
nx affected --target=lint --base=origin/main --parallel=4
```

### Strategy 2: Parallel Execution
```bash
# Maximize parallelization based on CPU cores
nx run-many --target=build --all --parallel=$(nproc)
```

### Strategy 3: Caching
```bash
# Nx automatically caches, but you can control it
# Set NX_CLOUD_DISTRIBUTED_EXECUTION=true in CI
nx affected --target=build --configuration=production
```

### Strategy 4: Split by Project Type
```bash
# Build apps and libs separately for better control
nx affected --target=build --projects=shell,team-a-app,team-b-app
nx affected --target=build --projects=ui-components,data-access,auth
```

---

## Troubleshooting Common Issues

### Issue: Slow Build Times
**Solution:**
```bash
# Clear cache and rebuild
nx reset
nx run-many --target=build --all --parallel=4
```

### Issue: Module Not Found
**Solution:**
```bash
# Rebuild affected libraries
nx run-many --target=build --projects=ui-components,data-access
nx reset
```

### Issue: Circular Dependencies
**Solution:**
```bash
# Visualize dependencies to find circular refs
nx graph --focus=problematic-lib
```

### Issue: Cache Issues
**Solution:**
```bash
# Clear all caches
nx reset
rm -rf node_modules/.cache
npm install
```

### Issue: Port Already in Use
**Solution:**
```bash
# Use different port
nx serve shell --port=4300

# Or kill process using port
lsof -ti:4200 | xargs kill -9  # macOS/Linux
npx kill-port 4200  # Cross-platform
```

---

## Best Practices Summary

### 1. Use Affected Commands in CI/CD
✅ Faster builds  
✅ Test only what changed  
✅ Save computation resources

### 2. Leverage Parallelization
✅ Use `--parallel` flag  
✅ Set to number of CPU cores  
✅ Maximize throughput

### 3. Maintain Clean Dependency Graph
✅ Regular `nx graph` reviews  
✅ Avoid circular dependencies  
✅ Keep libraries focused

### 4. Cache Effectively
✅ Don't skip cache unnecessarily  
✅ Use Nx Cloud for distributed caching  
✅ Clear cache when needed

### 5. Create Helpful npm Scripts
✅ Common task combinations  
✅ Team-specific workflows  
✅ Documentation in package.json

### 6. Regular Maintenance
✅ Keep Nx updated  
✅ Run migrations promptly  
✅ Monitor performance

### 7. Use Buildable Libraries
✅ Mark libraries as buildable  
✅ Enable incremental builds  
✅ Improve build times

### 8. Docker Best Practices
✅ Use multi-stage builds  
✅ Optimize image sizes  
✅ Use .dockerignore  
✅ Enable health checks

---

## Quick Reference Table

| Command | Purpose | When to Use | Speed |
|---------|---------|-------------|-------|
| `nx build <app>` | Build single project | Development, testing | ⚡ Fast |
| `nx run-many --target=build --all` | Build all projects | Full build needed | 🐢 Slow |
| `nx affected --target=build` | Build only affected | CI/CD, PRs | ⚡⚡ Fastest |
| `nx serve <app>` | Serve application | Development | ⚡ Fast |
| `nx test <app>` | Run unit tests | TDD, validation | ⚡ Fast |
| `nx affected --target=test` | Test affected | CI/CD optimization | ⚡⚡ Fastest |
| `nx graph` | Visualize dependencies | Architecture review | ⚡ Fast |
| `nx lint <app>` | Lint single project | Code quality | ⚡ Fast |
| `nx format:write --all` | Format code | Pre-commit | ⚡ Fast |
| `nx migrate latest` | Update Nx | Version updates | 🐢 Slow |
| `docker-compose up` | Start containers | Testing, Demo | 🐢 Slow |

---

**Last Updated:** January 2026  
**Nx Version:** Latest  
**Angular Version:** 20.x  
**Architecture:** Micro-Frontend with Module Federation

For the latest documentation, visit: https://nx.dev
