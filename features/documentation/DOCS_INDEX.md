# PrintStreamer Documentation Index

Welcome to PrintStreamer - your complete solution for streaming 3D printer webcams to YouTube Live!

## 📚 Documentation Structure


### Getting Started
1. **[QUICKSTART.md](QUICKSTART)** — 5-minute setup, runtime configuration, troubleshooting
2. **[README.md](README)** — High-level guide, navigation, and links to all docs
3. **[DOCKER_RELEASE.md](DOCKER_RELEASE)** — Secure Docker build, secrets, and deployment best practices


### Understanding the System
4. **[ARCHITECTURE.md](ARCHITECTURE)** — Technical deep-dive, data flow, configuration, security
5. **[PROJECT_SUMMARY.md](PROJECT_SUMMARY)** — Features, technologies, workflow, roadmap


### Advanced Topics
7. **[STREAMER_EXAMPLES.md](STREAMER_EXAMPLES)** — Usage patterns, real-world scenarios, code examples
8. **[PLANNED_FEATURES.md](PLANNED_FEATURES)** — Feature roadmap, implementation status, and future enhancements

### Development Resources
9. **[http/filament.http](http/filament.http)** — Moonraker API examples for testing filament metadata endpoints
10. **[LOGGING_REFACTOR_GUIDE.md](LOGGING_REFACTOR_GUIDE)** — Logging best practices and migration guide

### Full Documentation List

- [README.md](README)
- [QUICKSTART.md](QUICKSTART)
- [DOCKER_RELEASE.md](DOCKER_RELEASE)
- [ARCHITECTURE.md](ARCHITECTURE)
- [PROJECT_SUMMARY.md](PROJECT_SUMMARY)
- [STREAMER_EXAMPLES.md](STREAMER_EXAMPLES)
- [PLANNED_FEATURES.md](PLANNED_FEATURES)
- [LOGGING_REFACTOR_GUIDE.md](LOGGING_REFACTOR_GUIDE)
- [http/filament.http](http/filament.http) — API test collection

## 🎯 Quick Navigation

### I Want To...

#### Stream Video
→ Start with [QUICKSTART.md](QUICKSTART)

#### Understand How It Works
→ Read [ARCHITECTURE.md](ARCHITECTURE)

#### See Examples
→ Browse [STREAMER_EXAMPLES.md](STREAMER_EXAMPLES)

#### Configure Filament Overlay
→ See [PLANNED_FEATURES.md](PLANNED_FEATURES#stream-overlay-enhancements) for implementation details and new overlay tokens

#### Test Moonraker APIs
→ Use [http/filament.http](http/filament.http) to explore filament metadata endpoints

#### Deploy to Production
→ See [DOCKER_RELEASE.md](DOCKER_RELEASE) for secure Docker and deployment

#### Troubleshoot Issues
→ See [QUICKSTART#troubleshooting](QUICKSTART.md#troubleshooting)

## 🗂️ File Reference

### Source Code
| File | Purpose |
|------|---------|
| `Program.cs` | Main entry point, orchestration |
| `YouTubeService.cs` | OAuth2 + YouTube API integration |
| `FfmpegStreamer.cs` | FFmpeg-based streamer |
| `IStreamer.cs` | Common streamer interface |

### Configuration
| File | Purpose |
|------|---------|
| `appsettings.json` | Main configuration file |
| `Dockerfile` | Container build instructions |
| `printstreamer.csproj` | .NET project configuration |

### Scripts
| File | Purpose |
|------|---------|
| `scripts/package.sh` | Build and package the app |
| `scripts/release.sh` | Build and release artifact |

## 📖 Reading Guide by Role

### For End Users
1. [QUICKSTART.md](QUICKSTART) - Setup and run
2. [README.md](README) - Configuration options
3. [STREAMER_EXAMPLES.md](STREAMER_EXAMPLES) - Usage patterns

### For Developers
1. [ARCHITECTURE.md](ARCHITECTURE) - System design
2. [PROJECT_SUMMARY.md](PROJECT_SUMMARY) - Development workflow
3. [DOCKER_RELEASE.md](DOCKER_RELEASE) - Docker and secrets

### For DevOps
1. [DOCKER_RELEASE.md](DOCKER_RELEASE) - Secure Docker deployment
2. [ARCHITECTURE#security](ARCHITECTURE.md#security) - Security setup
3. [PROJECT_SUMMARY#troubleshooting](PROJECT_SUMMARY.md#troubleshooting) - Common issues

## 🔍 By Topic

### Configuration
- Basic: [QUICKSTART#step-2](QUICKSTART.md#step-2-configure-source-1-minute)
- Complete: [README#configuration](README.md#configuration)
- Environment: [PROJECT_SUMMARY#environment-variables](PROJECT_SUMMARY.md#environment-variables)
- Overlay & Filament: [PLANNED_FEATURES#stream-overlay-enhancements](PLANNED_FEATURES.md#stream-overlay-enhancements)

### YouTube Setup
- Quick: [QUICKSTART#step-4](QUICKSTART.md#step-4-setup-youtube-2-minutes)
- Detailed: [README#youtube-api-setup](README.md#youtube-api-setup)
- OAuth Flow: [ARCHITECTURE#authentication-flow](ARCHITECTURE.md#authentication-flow)

### Streaming Options
- Examples: [STREAMER_EXAMPLES.md](STREAMER_EXAMPLES)
- FFmpeg Details: [ARCHITECTURE#ffmpegstreamer](ARCHITECTURE.md#3-ffmpegstreamercs)

### Docker
- Quick Start: [QUICKSTART#use-case-4](QUICKSTART.md#use-case-4-run-in-docker)
- Full Guide: [DOCKER_RELEASE.md](DOCKER_RELEASE)
- Build Process: [ARCHITECTURE#deployment](ARCHITECTURE.md#deployment)

### Troubleshooting
- Common Issues: [QUICKSTART#troubleshooting](QUICKSTART.md#troubleshooting)
- Detailed: [PROJECT_SUMMARY#troubleshooting](PROJECT_SUMMARY.md#troubleshooting)

## 🎓 Learning Path

### Beginner Path
```
QUICKSTART.md
    ↓
README.md (Configuration section)
    ↓
STREAMER_EXAMPLES.md (FFmpeg examples)
    ↓
Try it yourself!
```

### Intermediate Path
```
ARCHITECTURE.md (Overview + Components)
    ↓
STREAMER_EXAMPLES.md (All scenarios)
    ↓
Explore configuration options
```

### Advanced Path
```
ARCHITECTURE.md (Complete)
    ↓
Source code exploration
    ↓
Add custom features
```

## 🔧 Quick Reference

### Common Commands
```bash
# Run proxy server
dotnet run

# Stream to YouTube
dotnet run -- --Stream:Source "http://printer.local/webcam/?action=stream" --YouTube:OAuth:ClientId "YOUR_CLIENT_ID" --YouTube:OAuth:ClientSecret "YOUR_CLIENT_SECRET"

# Build Docker image
docker build -t printstreamer .

# Run in Docker
docker run -p 8080:8080 \
  -e Stream__Source="http://printer/webcam/?action=stream" \
  printstreamer
```

### Configuration Keys
```
Stream:Source              # MJPEG URL
YouTube:Key                # Manual stream key
YouTube:OAuth:ClientId     # OAuth client ID
YouTube:OAuth:ClientSecret # OAuth client secret
Serve:Enabled              # true/false (serve the web UI)
```

### Important URLs
```
http://localhost:8080/        # Test viewer
http://localhost:8080/stream  # MJPEG proxy
https://studio.youtube.com    # YouTube Studio
https://console.cloud.google.com  # Google Cloud Console
```

## 📊 Feature Matrix

| Feature | FFmpeg Streamer | Docs |
|---------|----------------|------|
| Basic Streaming | ✅ | [README.md](README) |
| Low Resource | ✅ | [STREAMER_EXAMPLES.md](STREAMER_EXAMPLES) |
| Hardware Acceleration | ✅ | [ARCHITECTURE.md](ARCHITECTURE) |
| Filament Metadata Overlay | ✅ | [PLANNED_FEATURES.md](PLANNED_FEATURES) |
| YouTube Auto-Description | ✅ | [PLANNED_FEATURES.md](PLANNED_FEATURES) |
| Timelapse w/ Metadata | ✅ | [PLANNED_FEATURES.md](PLANNED_FEATURES) |

Legend: ✅ Supported | ⚠️ With caveats | ❌ Not supported | 🔜 Planned

## 🆘 Getting Help

### Documentation Not Helping?
1. Check [QUICKSTART#troubleshooting](QUICKSTART.md#troubleshooting) first
2. Review [PROJECT_SUMMARY#common-issues](PROJECT_SUMMARY.md#common-issues)
3. Enable verbose logging (add to Program.cs)
4. Check ffmpeg output for encoding errors

### Want to Contribute?
1. Read [PROJECT_SUMMARY#contributing](PROJECT_SUMMARY.md#contributing)
2. Understand [ARCHITECTURE.md](ARCHITECTURE)
3. Follow existing code patterns
4. Add tests and documentation

## 📝 Document Changelog

### Version 1.0 (Current)
- Complete documentation suite
- FFmpeg streamer implementation
- Native .NET streamer implementation
- YouTube OAuth integration
- Docker support
- Comprehensive examples
- **✅ Filament metadata overlay system** (NEW)
- **✅ Moonraker API integration for live/file metadata** (NEW)
- **✅ Timelapse metadata provider** (NEW)

### Planned for 1.1
- Frame overlay examples with ImageSharp
- OctoPrint integration guide
- Advanced configuration patterns
- Performance tuning guide
- Production deployment checklist
- REST endpoint for merged filament data (OBS integration)
- Template selector UI for overlay layouts

---

**Start here**: [QUICKSTART.md](QUICKSTART)

**Questions?** Check the relevant document above or explore the source code!
