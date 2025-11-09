# OpenShift S2I Deployment Guide

This project is configured for Source-to-Image (S2I) deployment on OpenShift.

## Prerequisites

- OpenShift CLI (`oc`) installed and configured
- Access to an OpenShift cluster
- A Node.js S2I builder image (e.g., `registry.redhat.io/ubi8/nodejs-18` or `registry.access.redhat.com/ubi8/nodejs-18`)

## Deployment Steps

### Option 1: Using oc new-app (Recommended)

```bash
# Create a new application from source code
oc new-app registry.redhat.io/ubi8/nodejs-18~. \
  --name=placepicker \
  --context-dir=. \
  --source-secret=your-git-secret-name

# Expose the service
oc expose svc/placepicker

# Get the route URL
oc get route placepicker
```

### Option 2: Using oc new-app with Git Repository

```bash
# If your code is in a Git repository
oc new-app registry.redhat.io/ubi8/nodejs-18~https://github.com/your-org/your-repo.git \
  --name=placepicker \
  --context-dir=. \
  --source-secret=your-git-secret-name

# Expose the service
oc expose svc/placepicker
```

### Option 3: Using BuildConfig and DeploymentConfig

```bash
# Create BuildConfig
oc create -f - <<EOF
apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: placepicker
spec:
  source:
    type: Git
    git:
      uri: https://github.com/your-org/your-repo.git
    contextDir: .
  strategy:
    type: Source
    sourceStrategy:
      from:
        kind: ImageStreamTag
        name: nodejs-18:latest
        namespace: openshift
  output:
    to:
      kind: ImageStreamTag
      name: placepicker:latest
EOF

# Start the build
oc start-build placepicker --from-dir=.

# Create DeploymentConfig
oc create -f - <<EOF
apiVersion: apps.openshift.io/v1
kind: DeploymentConfig
metadata:
  name: placepicker
spec:
  replicas: 1
  selector:
    app: placepicker
  template:
    metadata:
      labels:
        app: placepicker
    spec:
      containers:
      - name: placepicker
        image: placepicker:latest
        ports:
        - containerPort: 8080
          protocol: TCP
        env:
        - name: PORT
          value: "8080"
EOF

# Expose the service
oc expose dc/placepicker --port=8080
oc expose svc/placepicker
```

## S2I Scripts

The project includes custom S2I scripts in `.s2i/bin/`:

- **assemble**: Installs dependencies and builds the Vite application
- **run**: Serves the built static files using `serve` on port 8080

## Environment Variables

You can set environment variables using:

```bash
oc set env dc/placepicker PORT=8080
```

## Building Locally with S2I

To test the S2I build locally:

```bash
# Install S2I CLI if not already installed
# macOS: brew install source-to-image

# Build the image
s2i build . registry.redhat.io/ubi8/nodejs-18 placepicker:latest

# Run the container
docker run -p 8080:8080 placepicker:latest
```

## Troubleshooting

### Build Fails

- Check build logs: `oc logs -f bc/placepicker`
- Verify Node.js version compatibility
- Ensure all dependencies are listed in `package.json`

### Application Not Accessible

- Check if the route is created: `oc get routes`
- Verify the service is running: `oc get pods`
- Check pod logs: `oc logs <pod-name>`

### Port Issues

- Ensure the application listens on port 8080 (OpenShift default)
- Check environment variable `PORT` is set correctly

## Notes

- The application serves static files from the `dist/` directory after build
- The default port is 8080, which is OpenShift's standard port
- The build process runs `npm ci` and `npm run build`
- The runtime uses `serve` to serve the static files

