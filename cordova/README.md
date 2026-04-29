# Cordova Build Environment

Docker image for building Cordova 12 apps with Android SDK.

## Included

- Node.js 20
- Java 17 (OpenJDK)
- Gradle
- Android SDK Build Tools: 33.0.0, 33.0.1, 33.0.2, 34.0.0
- Android platforms: 33, 34

## Usage

**Build the image:**
```bash
docker build -t <docker-hub-id>/<docker-image>:latest .
```

**Pull pre-built image:**
```bash
docker pull zeroamps/cordova
```

**Push to Docker Hub:**
```bash
docker push <docker-hub-id>/<docker-image>:latest
```
