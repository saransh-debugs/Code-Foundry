# Code-Foundry Tech Stack & Project Documentation

## Project Overview

**Code-Foundry** (branded as "Lepl lit" in the UI) is a cloud-based IDE platform that provides isolated, containerized development environments accessible through a web browser. It enables developers to code, run, and test applications without local setup, similar to platforms like Replit, CodeSandbox, or GitHub Codespaces.

### What It Does

Code-Foundry creates ephemeral, isolated development environments where users can:
- Write and edit code in a browser-based IDE
- Execute code in a real terminal environment
- View application output in an embedded iframe
- Persist code changes to cloud storage
- Work with multiple programming languages (Node.js, Python, etc.)

### Key Features

1. **Browser-Based IDE**
   - Monaco Editor (VS Code editor engine) for code editing
   - File tree navigation with sidebar
   - Syntax highlighting and code editing capabilities
   - Real-time file synchronization

2. **Integrated Terminal**
   - Full terminal emulation using xterm.js
   - PTY (pseudo-terminal) support via node-pty
   - Bash shell access within containerized environments
   - Real-time terminal I/O over WebSocket

3. **File Management**
   - Hierarchical file tree structure
   - Directory browsing and navigation
   - File read/write operations
   - Automatic S3 synchronization on save

4. **Application Preview**
   - Embedded iframe for viewing running applications
   - Separate host routing for application access (`.autogpt-cloud.com`)
   - Live output display

5. **Multi-Language Support**
   - Template-based project initialization
   - Language-specific base templates stored in S3
   - Currently supports: Node.js, Python

6. **Isolated Environments**
   - Per-user Kubernetes pods with resource limits
   - Ephemeral workspace volumes
   - Dynamic ingress routing per replId
   - Complete isolation between user sessions

### User Workflow

1. **Project Creation**
   - User visits landing page
   - Selects programming language (Node.js/Python)
   - Optionally provides custom replId or uses auto-generated slug
   - Clicks "Start Coding" button

2. **Environment Provisioning**
   - Frontend calls Init Service to create S3 project structure
   - Base template copied from `s3://repl/base/{language}/` to `s3://repl/code/{replId}/`
   - Frontend calls Orchestrator Service to create Kubernetes resources
   - Kubernetes pod created with init container that syncs S3 files to workspace volume

3. **Development Session**
   - Frontend establishes WebSocket connection to Runner service
   - File tree loaded and displayed in sidebar
   - User can browse directories, open files, edit code
   - Monaco Editor provides code editing interface
   - Terminal available for running commands

4. **File Operations**
   - File saves trigger WebSocket `updateContent` event
   - Changes written to local filesystem in pod
   - Simultaneously synced to S3 for persistence
   - File tree updates reflect changes

5. **Code Execution**
   - User runs commands in terminal (e.g., `npm start`, `python app.py`)
   - Terminal output streamed back via WebSocket
   - Application accessible via separate ingress route
   - Output panel shows running application in iframe

6. **Session Management**
   - Each replId gets unique Kubernetes resources
   - Resources persist until manually destroyed
   - Code persisted in S3 across sessions

### Architecture

- **Pattern**: Microservices architecture
- **Communication**: HTTP REST APIs + WebSocket (Socket.IO)
- **Storage**: AWS S3 for persistent code storage
- **Orchestration**: Kubernetes for container management
- **Multi-tenancy**: Dynamic per-replId resource provisioning
- **Isolation**: Per-user Kubernetes pods with resource limits

---

## Frontend Components (`frontend/`)

### Application Structure

**Routes**:
- `/` - Landing page (project creation)
- `/coding?replId={id}` - Main coding interface

**Key Components**:

1. **Landing Page** (`Landing.tsx`)
   - Project initialization form
   - Language selection dropdown (Node.js, Python)
   - replId input (auto-generated or custom)
   - Triggers project creation via Init Service

2. **Coding Page** (`CodingPage.tsx`)
   - Main workspace interface
   - Handles Kubernetes pod provisioning
   - Manages WebSocket connection lifecycle
   - Coordinates Editor, Terminal, and Output components
   - Shows "Booting..." state during pod creation

3. **Editor Component** (`Editor.tsx`)
   - File tree sidebar navigation
   - Monaco Editor integration
   - File selection and content display
   - File tree building from remote file structure

4. **Terminal Component** (`Terminal.tsx`)
   - xterm.js terminal emulator
   - WebSocket integration for PTY communication
   - Auto-fit addon for responsive sizing
   - Handles terminal input/output streams

5. **Output Component** (`Output.tsx`)
   - Embedded iframe for application preview
   - Routes to `{replId}.autogpt-cloud.com`
   - Toggle visibility via button

6. **File Manager** (`file-manager.tsx`)
   - File tree data structure (Directory/File types)
   - Tree building from flat file list
   - Depth calculation and parent-child relationships
   - File search utilities

### Frontend (`frontend/`)

### Core Framework
- **React**: `^18.2.0` - UI framework
- **TypeScript**: `^5.2.2` - Type safety
- **Vite**: `^5.1.0` - Build tool and dev server

### UI Libraries
- **Emotion**: `^11.11.3` - CSS-in-JS styling
  - `@emotion/react`: `^11.11.3`
  - `@emotion/styled`: `^11.11.0`
- **React Router DOM**: `^6.22.0` - Client-side routing
- **React Icons**: `^5.0.1` - Icon library

### Editor & Terminal
- **Monaco Editor**: `@monaco-editor/react` `^4.6.0` - Code editor (VS Code editor)
- **xterm.js**: `^5.3.0` - Terminal emulator
- **xterm-addon-fit**: `^0.8.0` - Terminal auto-fit addon

### Networking
- **Socket.IO Client**: `^4.7.4` - WebSocket client for real-time communication
- **Axios**: `^1.6.7` - HTTP client

### Development Tools
- **ESLint**: `^8.56.0` - Linting
- **TypeScript ESLint**: `^6.21.0` - TypeScript-specific linting rules
- **Vite React Plugin**: `@vitejs/plugin-react` `^4.2.1`

### Configuration
- **Target**: ES2020
- **Module System**: ESNext
- **JSX**: React JSX transform
- **Strict Mode**: Enabled

---

## Backend Services

### Init Service (`init-service/`)

**Purpose**: Project initialization and S3 resource management

- **Runtime**: Node.js (TypeScript)
- **Framework**: Express `^4.18.2`
- **Cloud**: AWS SDK v2 `^2.1556.0` (S3 operations)
- **Middleware**: CORS `^2.8.5`
- **Environment**: dotenv `^16.4.3`
- **Dev Tools**: 
  - nodemon `^3.0.3` - Hot reload
  - ts-node `^10.9.2` - TypeScript execution
- **Port**: 3001 (default)

**Key Functionality**:
- Creates new project instances via `/project` endpoint
- Accepts `replId` and `language` parameters
- Copies base templates from `s3://repl/base/{language}/` to `s3://repl/code/{replId}/`
- Parallel S3 copy operations for performance
- Validates replId presence before processing

---

### Orchestrator Service (`orchestrator-simple/`)

**Purpose**: Kubernetes resource orchestration and lifecycle management

- **Runtime**: Node.js (TypeScript)
- **Framework**: Express `^4.18.2`
- **Kubernetes**: `@kubernetes/client-node` `^0.20.0`
  - AppsV1Api (Deployments)
  - CoreV1Api (Services)
  - NetworkingV1Api (Ingress)
- **Cloud**: AWS SDK v2 `^2.1556.0`
- **YAML**: `yaml` `^2.3.4` - Manifest parsing
- **Middleware**: CORS `^2.8.5`
- **Port**: 3002 (default)

**Key Functionality**:
- Dynamically creates Kubernetes resources via `/start` endpoint
- Accepts `userId` and `replId` parameters
- Reads Kubernetes manifests from `service.yaml` template
- Performs replId substitution in YAML templates
- Multi-document YAML parsing (supports multiple resources per file)
- Creates Deployments, Services, and Ingress resources
- Handles resource creation errors and rollback scenarios

---

### Runner Service (`runner/`)

**Purpose**: Code execution environment with terminal and file system access

- **Runtime**: Node.js 20 (Docker containerized)
- **Framework**: Express `^4.18.2`
- **WebSockets**: Socket.IO `^4.7.4` - Real-time bidirectional communication
- **Terminal**: node-pty `^1.0.0` - Pseudo-terminal interface
- **Cloud**: AWS SDK v2 `^2.1559.0` (S3 sync)
- **Middleware**: CORS `^2.8.5`
- **Ports**: 
  - 3001 - WebSocket server
  - 3000 - HTTP server

**Key Functionality**:
- WebSocket-based file system operations (read, write, directory listing)
- Terminal emulation via PTY (pseudo-terminal)
- Real-time code synchronization with S3 on file save
- Per-session terminal management (one PTY per WebSocket connection)
- Host-based replId extraction from WebSocket handshake headers
- Workspace directory operations at `/workspace` path
- Automatic cleanup on client disconnect

**Socket.IO Events**:
- **Server → Client**:
  - `loaded` - Initial workspace load with root directory structure
  - `terminal` - Terminal output data (Buffer format)
- **Client → Server**:
  - `fetchDir` - Request directory listing (callback-based)
  - `fetchContent` - Request file content (callback-based)
  - `updateContent` - Save file changes (triggers S3 sync)
  - `requestTerminal` - Create new terminal session
  - `terminalData` - Send terminal input data

---

## Infrastructure

### Containerization

**Docker**:
- Base Image: `node:20`
- Build Process: TypeScript compilation (`tsc -b`)
- Runtime: `node dist/index.js`
- Port Exposure: 3000, 3001

### Kubernetes

**Resource Types**:
- **Deployments**: Application pods with resource limits
- **Services**: ClusterIP for internal communication
- **Ingress**: NGINX-based routing with host-based rules
- **Init Containers**: AWS CLI for S3 workspace initialization

**Key Features**:
- Dynamic resource creation per replId
- Volume mounts (`emptyDir`) for ephemeral workspace storage
- Resource limits: CPU 1, Memory 1Gi
- Multi-host ingress routing (`.peetcode.com`, `.autogpt-cloud.com`)

**Ingress Controller**:
- **NGINX Ingress**: `v1.9.6` (Helm chart `4.9.1`)
- **Features**: 
  - LoadBalancer service type
  - Validating webhooks
  - RBAC with ClusterRole/ClusterRoleBinding
  - Health checks (liveness/readiness probes)

### Cloud Services

**AWS**:
- **S3**: Persistent code storage
  - Bucket structure: `s3://repl/code/{replId}/`
  - Base templates: `s3://repl/base/{language}/`
- **AWS CLI**: Used in init containers for S3 sync
- **SDK**: AWS SDK v2 for Node.js

---

## Development Workflow

### Build Process

**Frontend**:
```bash
npm run build  # tsc && vite build
npm run dev    # vite dev server
```

**Backend Services**:
```bash
npm run build  # tsc -b
npm run start  # node dist/index.js
npm run dev    # nodemon --watch src src/index.ts
```

### Package Management
- **Frontend**: npm/yarn
- **Backend**: npm

### TypeScript Configuration
- **Target**: ES2020+
- **Module**: ESNext
- **Strict Mode**: Enabled
- **Module Resolution**: Bundler mode (frontend), Node (backend)

---

## Service Communication Flow

1. **Project Creation**: Frontend → Init Service → S3
2. **Environment Provisioning**: Frontend → Orchestrator → Kubernetes API
3. **Code Execution**: Frontend ↔ Runner (WebSocket)
4. **File Persistence**: Runner → S3 (on file save)
5. **Workspace Initialization**: Kubernetes Init Container → S3 → Workspace Volume

---

## Security Considerations

- CORS configured (currently permissive - `origin: "*"`)
- Kubernetes RBAC for API access
- Environment variables for AWS credentials
- Host-based routing for multi-tenancy isolation
- Resource limits on containers

---

## Dependencies Summary

### Frontend
- React ecosystem (React, React DOM, React Router)
- Editor: Monaco Editor
- Terminal: xterm.js
- Real-time: Socket.IO Client
- HTTP: Axios
- Styling: Emotion

### Backend
- Express.js (all services)
- Socket.IO (runner only)
- Kubernetes Client (orchestrator only)
- AWS SDK v2 (init-service, orchestrator, runner)
- node-pty (runner only)

### Infrastructure
- Docker
- Kubernetes
- NGINX Ingress Controller
- AWS S3

---

## Port Allocation

| Service | Port | Protocol |
|---------|------|----------|
| Frontend (dev) | 5173 | HTTP |
| Init Service | 3001 | HTTP |
| Orchestrator | 3002 | HTTP |
| Runner (HTTP) | 3000 | HTTP |
| Runner (WS) | 3001 | WebSocket |
| NGINX Ingress | 80, 443 | HTTP/HTTPS |

---

## Data Flow & State Management

### Project Creation Flow
```
User Input → Landing Page → Init Service → S3 Copy
                                    ↓
                          Orchestrator Service → Kubernetes API
                                    ↓
                          Pod Creation → Init Container → S3 Sync → Workspace Ready
```

### Development Session Flow
```
Frontend → WebSocket Connection → Runner Service
    ↓                                    ↓
File Tree Load ←─────────────────── Directory Listing
    ↓                                    ↓
File Selection → File Content Request → File Read
    ↓                                    ↓
Code Edit → Save Event → File Write + S3 Sync
    ↓                                    ↓
Terminal Input → PTY Write → Shell Execution → Output Stream
```

### Storage Architecture
- **S3 Structure**:
  ```
  s3://repl/
    ├── base/
    │   ├── node-js/          # Node.js template files
    │   └── python/            # Python template files
    └── code/
        └── {replId}/          # User project files
            ├── package.json
            ├── index.js
            └── ...
  ```

- **Workspace Volume**: Ephemeral `emptyDir` mounted at `/workspace` in pod
- **Persistence**: Files synced to S3 on every save operation

### Networking & Routing

**Ingress Routing**:
- **WebSocket/API**: `{replId}.peetcode.com` → Runner Service (port 3001)
- **Application**: `{replId}.autogpt-cloud.com` → Runner Service (port 3000)

**Host Extraction**:
- Runner service extracts replId from WebSocket handshake `Host` header
- Format: `{replId}.peetcode.com` → replId extracted from first subdomain

## Implementation Details

### Terminal Management
- Each WebSocket connection gets one PTY instance
- PTY sessions stored in memory with socket ID as key
- Terminal cleanup on disconnect
- Bash shell spawned in `/workspace` directory

### File Synchronization
- **Local First**: Files written to pod filesystem immediately
- **Async Sync**: S3 upload happens asynchronously after local write
- **No Conflict Resolution**: Last write wins (no versioning)
- **Full File Sync**: Entire file content sent on each save (not diff-based)

### Resource Lifecycle
- **Creation**: On-demand via Orchestrator API
- **Initialization**: Init container syncs S3 → workspace volume
- **Runtime**: Runner service handles file/terminal operations
- **Persistence**: Files saved to S3, pod can be destroyed/recreated
- **Cleanup**: Manual deletion required (no auto-cleanup implemented)

### Error Handling
- WebSocket disconnection: Terminal cleanup, session termination
- File operations: Error callbacks to frontend
- Kubernetes errors: HTTP 500 responses with error messages
- S3 operations: Error logging, no retry mechanism

## Limitations & Known Issues

1. **Security**:
   - CORS allows all origins (`origin: "*"`)
   - No authentication/authorization implemented
   - AWS credentials in environment variables (not secrets)

2. **Scalability**:
   - No auto-scaling configured
   - No resource cleanup automation
   - Single replica deployments

3. **Data Management**:
   - Full file sync on every save (inefficient for large files)
   - No file versioning or history
   - No conflict resolution for concurrent edits

4. **Features**:
   - No file creation/deletion UI
   - No directory creation UI
   - No application logs viewing
   - Limited language support (Node.js, Python only)

5. **Infrastructure**:
   - Hardcoded ingress hostnames
   - No SSL/TLS termination configured
   - Resource limits not optimized

## Notes

- All backend services use TypeScript with strict type checking
- Frontend uses Vite for fast HMR during development
- Terminal sessions are managed per WebSocket connection
- File operations are synchronized to S3 for persistence
- Kubernetes resources are dynamically created/destroyed per user session
- Project templates stored in S3 base directory
- Each replId gets unique Kubernetes namespace resources
- Workspace files persist in S3, pod filesystem is ephemeral
