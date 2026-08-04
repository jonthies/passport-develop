# Passport Application - VS Code Debug Configuration

This folder contains VS Code configurations for debugging the Passport Application, which consists of three repositories:

- **atomic** - Go server component
- **atomic-member** - Frontend member application (React/Yarn)
- **atomic-application** - Frontend application (React/Yarn)

## Running Modes

### Option 1: Full Debugging (Recommended for Development)

This mode runs all three processes with the Go server attached to the debugger.

1. Open the **Run and Debug** panel (`Cmd+Shift+D` / `Ctrl+Shift+D`)
2. Select **"Debug: Full Stack (Atomic + Member + Application)"** from the dropdown
3. Press `F5` or click the green play button

This will:
- Start `yarn start` in `atomic-member` (background task)
- Start `yarn start` in `atomic-application` (background task)
- Launch the Go debugger for the atomic server

When you stop debugging, all processes will be terminated.

### Option 2: Running with Docker Containers

For running the backend services in containers:

1. Open the **Command Palette** (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Type "Tasks: Run Task" and select it
3. Choose **"Docker Compose Up (Backend)"**

This runs:
```bash
docker compose -f ./docker-compose.local.yml -f ./wordpress/docker-compose.local.yml up -d
```

To stop the containers, run the **"Docker Compose Down (Backend)"** task.

## Individual Configurations

### Launch Configurations (`launch.json`)

| Name | Description |
|------|-------------|
| Atomic Server (1.1.x RUN) | Debug the Go server with full environment |
| Atomic Server (1.1.x Migrate) | Run database migrations |

### Tasks (`tasks.json`)

| Task | Description |
|------|-------------|
| Start atomic-member | Runs `yarn start` in atomic-member |
| Start atomic-application | Runs `yarn start` in atomic-application |
| Start Frontend Apps | Starts both frontend apps in parallel |
| Docker Compose Up (Backend) | Starts backend containers |
| Docker Compose Down (Backend) | Stops backend containers |

## Running Tasks Manually

To run any task:
1. Open the **Command Palette** (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Type "Tasks: Run Task"
3. Select the desired task

Or use the keyboard shortcut: `Cmd+Shift+B` / `Ctrl+Shift+B` for the default build task.

## Environment Variables

The Go server configuration uses the following key environment variables (defined in `launch.json`):

- `SERVER_ADDR`: `0.0.0.0:9001`
- `DB_SOURCE`: MySQL connection to `localhost:3308`
- `AWS_PROFILE`: `passport`
- `API_HOST_NAME`: `api.jon.modelrocket.io`

See `launch.json` for the complete environment configuration.

## Troubleshooting

### Frontend apps not starting
- Ensure `yarn` is installed and available in PATH
- Run `yarn install` in both `atomic-member` and `atomic-application` directories

### Go debugger not attaching
- Ensure the Go extension is installed in VS Code
- Check that `dlv` (Delve debugger) is installed: `go install github.com/go-delve/delve/cmd/dlv@latest`

### Docker containers not starting
- Ensure Docker Desktop is running
- Verify the docker-compose files exist in `atomic/deployments/backend/`
