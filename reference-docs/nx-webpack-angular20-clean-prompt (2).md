# Meta Prompt: Nx + Webpack + Angular 20 Micro-Frontend Architecture

## Document Purpose
This is a comprehensive prompt for AI code editors to create an Nx monorepo workspace with Angular 20 and native Webpack Module Federation for micro-frontend architecture.

**Technology Stack:**
- **Nx Workspace** - Monorepo management and build optimization
- **Webpack 5** - Native Module Federation Plugin
- **Angular 20** - Frontend framework with standalone components

---

## Architecture Overview

```
nx-workspace/
├── apps/
│   ├── shell-apps/
│   │   └── shell/                    # Host application (port 4200)
│   └── micro-apps/
│       ├── team-a-app/               # Remote application (port 4201)
│       ├── team-b-app/               # Remote application (port 4202)
│       └── team-c-app/               # Remote application (port 4203)
├── libs/
│   └── shared/
│       ├── ui-components/            # Shared UI components
│       ├── data-access/              # Shared services
│       ├── models/                   # TypeScript interfaces
│       ├── auth/                     # Authentication
│       └── utils/                    # Utilities
├── tools/                             # Custom generators
└── docker/                            # Docker configurations
    ├── shell/
    └── micro-apps/
```

---

## Step 1: Create Nx Workspace

```bash
npx create-nx-workspace@latest my-workspace \
  --preset=empty \
  --packageManager=npm \
  --nxCloud=false
```

---

## Step 2: Install Dependencies

```bash
cd my-workspace

# Install Nx Angular plugin
npm install -D @nx/angular@latest

# Install Webpack support
npm install -D @nx/webpack@latest

# Install Angular 20
npm install -D @angular-devkit/build-angular@^20.0.0
npm install -D @angular/cli@^20.0.0
```

**Verify Angular 20:**
```bash
npm list @angular/core
```

---

## Step 3: Generate Host Application (Shell)

```bash
nx g @nx/angular:host shell \
  --directory=apps/shell-apps \
  --style=scss \
  --standalone=true \
  --routing=true \
  --port=4200
```

This creates:
- Shell application in `apps/shell-apps/shell`
- Webpack configuration with Module Federation
- Development server on port 4200

---

## Step 4: Generate Remote Applications (Micro-Apps)

```bash
# Team A Application
nx g @nx/angular:remote team-a-app \
  --host=shell \
  --directory=apps/micro-apps \
  --style=scss \
  --standalone=true \
  --port=4201

# Team B Application
nx g @nx/angular:remote team-b-app \
  --host=shell \
  --directory=apps/micro-apps \
  --style=scss \
  --standalone=true \
  --port=4202

# Team C Application
nx g @nx/angular:remote team-c-app \
  --host=shell \
  --directory=apps/micro-apps \
  --style=scss \
  --standalone=true \
  --port=4203
```

---

## Step 5: Generate Shared Libraries

```bash
# UI Components Library
nx g @nx/angular:library ui-components \
  --directory=libs/shared \
  --importPath=@workspace/shared/ui-components \
  --standalone=true \
  --buildable=true \
  --style=scss

# Data Access Library
nx g @nx/angular:library data-access \
  --directory=libs/shared \
  --importPath=@workspace/shared/data-access \
  --standalone=true \
  --buildable=true

# Models Library
nx g @nx/angular:library models \
  --directory=libs/shared \
  --importPath=@workspace/shared/models \
  --buildable=true

# Auth Library
nx g @nx/angular:library auth \
  --directory=libs/shared \
  --importPath=@workspace/shared/auth \
  --standalone=true \
  --buildable=true

# Utils Library
nx g @nx/angular:library utils \
  --directory=libs/shared \
  --importPath=@workspace/shared/utils \
  --buildable=true
```

---

## Webpack Module Federation Configuration

### Shell Application (Host) - `apps/shell-apps/shell/webpack.config.js`

When Nx generates the host application, it creates a webpack config. Update it to include workspace library sharing:

```javascript
const { ModuleFederationPlugin } = require('webpack').container;
const path = require('path');

module.exports = (config, context) => {
  return {
    ...config,
    plugins: [
      ...config.plugins,
      new ModuleFederationPlugin({
        name: 'shell',
        
        // Define remote applications
        remotes: {
          teamAApp: 'teamAApp@http://localhost:4201/remoteEntry.js',
          teamBApp: 'teamBApp@http://localhost:4202/remoteEntry.js',
          teamCApp: 'teamCApp@http://localhost:4203/remoteEntry.js'
        },
        
        // Share dependencies
        shared: {
          // Angular packages
          '@angular/core': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/common': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/common/http': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/router': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/platform-browser': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/platform-browser-dynamic': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          
          // RxJS
          'rxjs': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          
          // Workspace Libraries - CRITICAL for sharing custom libraries
          '@workspace/shared/ui-components': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/data-access': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/models': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/auth': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/utils': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          }
        }
      })
    ]
  };
};
```

### Remote Application (Micro-App) - `apps/micro-apps/team-a-app/webpack.config.js`

```javascript
const { ModuleFederationPlugin } = require('webpack').container;
const path = require('path');

module.exports = (config, context) => {
  return {
    ...config,
    plugins: [
      ...config.plugins,
      new ModuleFederationPlugin({
        name: 'teamAApp',
        filename: 'remoteEntry.js',
        
        // Expose routes for the host to consume
        exposes: {
          './Routes': './apps/micro-apps/team-a-app/src/app/app.routes.ts'
        },
        
        // Share the SAME dependencies as host
        shared: {
          // Angular packages
          '@angular/core': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/common': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/common/http': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/router': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/platform-browser': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          '@angular/platform-browser-dynamic': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          
          // RxJS
          'rxjs': { 
            singleton: true, 
            strictVersion: true,
            requiredVersion: 'auto'
          },
          
          // Workspace Libraries - MUST match host configuration
          '@workspace/shared/ui-components': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/data-access': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/models': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/auth': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          },
          '@workspace/shared/utils': {
            singleton: true,
            strictVersion: false,
            requiredVersion: false
          }
        }
      })
    ]
  };
};
```

**Copy this same configuration for team-b-app and team-c-app, only changing the `name` field.**

---

## Angular 20 Component Standards

### Component Structure

**ALWAYS create components with:**
- ✅ Standalone component (`standalone: true`)
- ✅ Separate HTML file (`.component.html`)
- ✅ Separate SCSS file (`.component.scss`)
- ✅ OnPush change detection

**Example:**

```typescript
// button.component.ts
import { Component, Input, Output, EventEmitter, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-button',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ButtonComponent {
  @Input() label: string = '';
  @Input() type: 'primary' | 'secondary' = 'primary';
  @Output() clicked = new EventEmitter<void>();

  handleClick(): void {
    this.clicked.emit();
  }
}
```

```html
<!-- button.component.html -->
<button 
  [class]="'btn btn-' + type"
  (click)="handleClick()">
  {{ label }}
</button>
```

```scss
// button.component.scss
.btn {
  padding: 0.5rem 1rem;
  border-radius: 4px;
  border: none;
  cursor: pointer;

  &-primary {
    background-color: #007bff;
    color: white;
  }

  &-secondary {
    background-color: #6c757d;
    color: white;
  }
}
```

### Generate Components

```bash
# Generate component in shared library
nx g @nx/angular:component button \
  --project=shared-ui-components \
  --standalone \
  --changeDetection=OnPush \
  --style=scss

# Generate component in application
nx g @nx/angular:component features/dashboard \
  --project=team-a-app \
  --standalone \
  --changeDetection=OnPush \
  --style=scss
```

---

## Shell Application Routes Setup

### `apps/shell-apps/shell/src/app/app.routes.ts`

```typescript
import { Route } from '@angular/router';
import { loadRemoteModule } from '@nx/angular/mf';

export const appRoutes: Route[] = [
  {
    path: '',
    redirectTo: 'dashboard',
    pathMatch: 'full'
  },
  {
    path: 'team-a',
    loadChildren: () =>
      loadRemoteModule('teamAApp', './Routes').then((m) => m.appRoutes)
  },
  {
    path: 'team-b',
    loadChildren: () =>
      loadRemoteModule('teamBApp', './Routes').then((m) => m.appRoutes)
  },
  {
    path: 'team-c',
    loadChildren: () =>
      loadRemoteModule('teamCApp', './Routes').then((m) => m.appRoutes)
  }
];
```

### Remote Application Routes

### `apps/micro-apps/team-a-app/src/app/app.routes.ts`

```typescript
import { Route } from '@angular/router';

export const appRoutes: Route[] = [
  {
    path: '',
    loadComponent: () =>
      import('./features/home/home.component').then((m) => m.HomeComponent)
  },
  {
    path: 'dashboard',
    loadComponent: () =>
      import('./features/dashboard/dashboard.component').then(
        (m) => m.DashboardComponent
      )
  }
];
```

---

## TypeScript Configuration

### Root `tsconfig.base.json` - Path Mappings

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@workspace/shared/ui-components": [
        "libs/shared/ui-components/src/index.ts"
      ],
      "@workspace/shared/data-access": [
        "libs/shared/data-access/src/index.ts"
      ],
      "@workspace/shared/models": [
        "libs/shared/models/src/index.ts"
      ],
      "@workspace/shared/auth": [
        "libs/shared/auth/src/index.ts"
      ],
      "@workspace/shared/utils": [
        "libs/shared/utils/src/index.ts"
      ]
    }
  }
}
```

---

## Docker Containerization

### Directory Structure
```
docker/
├── shell/
│   ├── Dockerfile
│   └── nginx.conf
└── micro-apps/
    ├── team-a-app/
    │   ├── Dockerfile
    │   └── nginx.conf
    ├── team-b-app/
    │   ├── Dockerfile
    │   └── nginx.conf
    └── team-c-app/
        ├── Dockerfile
        └── nginx.conf
```

### Dockerfile for Shell Application

**`docker/shell/Dockerfile`**

```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --legacy-peer-deps

# Copy workspace files
COPY . .

# Build shell application
RUN npx nx build shell --configuration=production

# Production stage
FROM nginx:alpine

# Copy built application
COPY --from=builder /app/dist/apps/shell-apps/shell /usr/share/nginx/html

# Copy nginx configuration
COPY docker/shell/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Nginx Configuration for Shell

**`docker/shell/nginx.conf`**

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

### Dockerfile for Remote Applications

**`docker/micro-apps/team-a-app/Dockerfile`**

```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --legacy-peer-deps

# Copy workspace files
COPY . .

# Build remote application
RUN npx nx build team-a-app --configuration=production

# Production stage
FROM nginx:alpine

# Copy built application
COPY --from=builder /app/dist/apps/micro-apps/team-a-app /usr/share/nginx/html

# Copy nginx configuration
COPY docker/micro-apps/team-a-app/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Nginx Configuration for Remote Applications

**`docker/micro-apps/team-a-app/nginx.conf`**

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # CRITICAL: Enable CORS for module federation
    add_header Access-Control-Allow-Origin * always;
    add_header Access-Control-Allow-Methods 'GET, POST, OPTIONS' always;
    add_header Access-Control-Allow-Headers 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range' always;

    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # CRITICAL: Module federation entry point
    location ~ ^/(remoteEntry\.js|main\.js|polyfills\.js|runtime\.js)$ {
        add_header Access-Control-Allow-Origin * always;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header Access-Control-Allow-Origin * always;
    }

    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

### Docker Compose Configuration

**`docker-compose.yml`**

```yaml
version: '3.8'

services:
  shell:
    build:
      context: .
      dockerfile: docker/shell/Dockerfile
    ports:
      - "4200:80"
    environment:
      - NODE_ENV=production
    networks:
      - microfrontend-network

  team-a-app:
    build:
      context: .
      dockerfile: docker/micro-apps/team-a-app/Dockerfile
    ports:
      - "4201:80"
    environment:
      - NODE_ENV=production
    networks:
      - microfrontend-network

  team-b-app:
    build:
      context: .
      dockerfile: docker/micro-apps/team-b-app/Dockerfile
    ports:
      - "4202:80"
    environment:
      - NODE_ENV=production
    networks:
      - microfrontend-network

  team-c-app:
    build:
      context: .
      dockerfile: docker/micro-apps/team-c-app/Dockerfile
    ports:
      - "4203:80"
    environment:
      - NODE_ENV=production
    networks:
      - microfrontend-network

networks:
  microfrontend-network:
    driver: bridge
```

---

## NPM Scripts

Add to `package.json`:

```json
{
  "scripts": {
    "// Development": "",
    "start": "nx serve shell",
    "start:all": "nx run-many --target=serve --projects=shell,team-a-app,team-b-app,team-c-app --parallel=4",
    "start:team-a": "nx run-many --target=serve --projects=shell,team-a-app --parallel=2",
    
    "// Build": "",
    "build": "nx build shell",
    "build:all": "nx run-many --target=build --all --configuration=production --parallel=4",
    "build:affected": "nx affected --target=build --configuration=production",
    
    "// Test": "",
    "test": "nx test",
    "test:all": "nx run-many --target=test --all --parallel=4",
    "test:affected": "nx affected --target=test",
    
    "// Lint": "",
    "lint": "nx workspace-lint && nx run-many --target=lint --all",
    "lint:fix": "nx run-many --target=lint --all --fix",
    
    "// Docker": "",
    "docker:build": "docker-compose build",
    "docker:up": "docker-compose up -d",
    "docker:down": "docker-compose down",
    "docker:logs": "docker-compose logs -f",
    
    "// Utilities": "",
    "graph": "nx graph",
    "format": "nx format:write --all"
  }
}
```

---

## Development Workflow

### Start All Applications
```bash
npm run start:all
```

### Start Shell + One Remote
```bash
npm run start:team-a
```

### Build All for Production
```bash
npm run build:all
```

### Build with Docker
```bash
npm run docker:build
npm run docker:up
```

### View Dependency Graph
```bash
npm run graph
```

---

## Project Configuration Files

### Shell Application `project.json`

The `apps/shell-apps/shell/project.json` should include:

```json
{
  "name": "shell",
  "targets": {
    "build": {
      "executor": "@nx/webpack:webpack",
      "options": {
        "webpackConfig": "apps/shell-apps/shell/webpack.config.js"
      }
    },
    "serve": {
      "executor": "@nx/webpack:dev-server",
      "options": {
        "port": 4200
      }
    }
  }
}
```

### Remote Application `project.json`

The `apps/micro-apps/team-a-app/project.json` should include:

```json
{
  "name": "team-a-app",
  "targets": {
    "build": {
      "executor": "@nx/webpack:webpack",
      "options": {
        "webpackConfig": "apps/micro-apps/team-a-app/webpack.config.js"
      }
    },
    "serve": {
      "executor": "@nx/webpack:dev-server",
      "options": {
        "port": 4201
      }
    }
  }
}
```

---

## Critical Rules

### 1. Webpack Configuration
- ✅ Use native Webpack 5 `ModuleFederationPlugin`
- ✅ Import from `webpack.container`
- ✅ Configure in `webpack.config.js` for each application

### 2. Shared Libraries Configuration
- ✅ List ALL workspace libraries in `shared` object
- ✅ Use `@workspace/` import paths
- ✅ Set `singleton: true` for workspace libraries
- ✅ Same configuration in host and all remotes

### 3. Angular 20 Components
- ✅ Always use `standalone: true`
- ✅ Separate HTML file
- ✅ Separate SCSS file
- ✅ Use `OnPush` change detection

### 4. Docker
- ✅ Multi-stage builds
- ✅ CORS enabled for remotes
- ✅ Proper nginx configuration
- ✅ Cache control headers

---

## Verification Checklist

After setup, verify:

- [ ] All applications start without errors
- [ ] Shell loads remote applications successfully
- [ ] Shared libraries work across applications
- [ ] Module federation loads at runtime
- [ ] Docker containers build successfully
- [ ] Nx graph shows correct dependencies
- [ ] Tests pass for all projects
- [ ] Lint passes for all projects

---

## Key Commands Reference

```bash
# Create workspace
npx create-nx-workspace@latest my-workspace --preset=empty

# Install dependencies
npm install -D @nx/angular @nx/webpack

# Generate host
nx g @nx/angular:host shell --directory=apps/shell-apps

# Generate remote
nx g @nx/angular:remote team-a-app --host=shell --directory=apps/micro-apps

# Generate library
nx g @nx/angular:library ui-components --directory=libs/shared --buildable

# Generate component
nx g @nx/angular:component button --project=shared-ui-components --standalone

# Start development
nx run-many --target=serve --projects=shell,team-a-app --parallel=2

# Build for production
nx run-many --target=build --all --configuration=production

# Docker
docker-compose build
docker-compose up -d
```

---

## Success Criteria

✅ **Nx** manages the monorepo structure  
✅ **Webpack 5** handles module federation  
✅ **Angular 20** with standalone components  
✅ **No Angular Architects library** - pure Nx + Webpack  
✅ **Shared libraries** work across all applications  
✅ **Docker containers** for independent deployment  
✅ **Clean separation** between host and remotes  

---

**Technology Stack:**
- Nx: Latest
- Webpack: 5.x
- Angular: 20.x
- Node: 20 LTS
- Package Manager: npm

**Architecture Pattern:** Micro-Frontend with Webpack Module Federation  
**Last Updated:** January 2026
