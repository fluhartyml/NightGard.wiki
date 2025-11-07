# NightGard System

**A collection of macOS tools for self-hosted web services, inspired by classic BBS software with a 2025 twist**

---

## Overview

NightGard is a comprehensive system for running personal web services and network management tools on your Mac. Drawing inspiration from classic Bulletin Board System (BBS) software from the 1980s and 1990s, NightGard brings that spirit of self-hosting and community building into the modern era with Swift, SwiftUI, and contemporary web technologies.

The NightGard ecosystem consists of multiple integrated modules that work together to provide a complete home server solution. Whether you're hosting a personal website, running a web portal, managing dynamic DNS, or building custom web applications, NightGard provides the tools you need.

## System Components

### Current Modules

**wWw NGPortal** - Un-sandboxed macOS web server application
- Integrated DDNS updater support (DuckDNS + future providers)
- Local web server for personal sites and applications
- Multi-protocol module system (REST API, WebSocket, IPC, Drop folders)
- Full system access for maximum functionality

**WWW Portal** - Sandboxed version for App Store distribution
- Vapor-based web server with full HTTP support
- Split-panel system monitoring interface
- Module management system
- Suitable for App Store compliance

### Shared Infrastructure

**NightGardEditor** - Rich text editor module (Swift Package)
- Apple Notes-style formatting
- Markdown support
- Image embedding
- Shared across note-taking apps

**NightGardFileSystem** - File management module (Swift Package)
- Vault-based file organization
- Markdown file handling
- Image and media management
- Portable file structure

## Project Philosophy

### Classic BBS Revival

NightGard embraces the DIY ethos of classic BBS systems:
- **Self-hosted** - Run on your own hardware
- **User-controlled** - No cloud dependencies
- **Hackable** - Open source, modifiable
- **Community-focused** - Tools for sharing and collaboration
- **Retro-modern** - Classic concepts, modern implementation

### Modern Approach

While inspired by the past, NightGard is built for 2025:
- **Swift 6.0** - Modern, type-safe programming language
- **SwiftUI** - Declarative, native macOS UI
- **Vapor** - Production-ready web framework
- **Security** - Modern encryption and authentication
- **Performance** - Optimized for Apple Silicon

## Key Features

### Web Server Capabilities
- HTTP/HTTPS server with Vapor framework
- WebSocket support for real-time features
- Static file serving
- Dynamic route handling
- Module-based extensibility

### Network Management
- Dynamic DNS (DDNS) integration
- DuckDNS support (more providers planned)
- Automatic IP updates
- Network monitoring
- Port forwarding guidance

### Developer-Friendly
- Drop folder system (BBS door.sys style)
- REST API endpoints
- WebSocket connections
- IPC/XPC for local modules
- User-configurable everything

## Project Status

**Development Status:** Active, production-ready modules available
**Primary Platform:** macOS 11.0+
**Language:** Swift 6.0
**Frameworks:** SwiftUI, Vapor
**License:** GPL v3
**Distribution:** Self-hosted, GitHub releases

## Quick Links

- [Getting Started](Getting-Started.md) - Set up your NightGard system
- [Features](Features.md) - Complete feature documentation
- [User Guide](User-Guide.md) - How to use NightGard modules
- [Development](Development.md) - Contributing and extending
- [Technical Details](Technical-Details.md) - Architecture deep dive
- [Troubleshooting](Troubleshooting.md) - Common issues and solutions

## Future Roadmap

### Planned Modules
- **Authentication System** - User management and SSO
- **Blog Platform** - Self-hosted blogging engine
- **File Sharing** - Personal cloud storage
- **Chat System** - Real-time messaging
- **Forum Software** - Discussion boards
- **Wiki System** - Knowledge base hosting

### Infrastructure Improvements
- Additional DDNS providers
- SSL/TLS certificate automation
- Backup and restore system
- Module marketplace
- Performance profiling tools

## Developer Information

**Developer:** Michael Fluharty
**Contact:** michael@fluharty.com
**Website:** https://www.fluharty.me
**Apple Developer ID:** michael.fluharty@mac.com
**GitHub:** @fluhartyml
**Bundle ID Prefix:** com.inkwell

## NightGard Philosophy

### AI-Driven Development

NightGard embraces a unique development methodology:
- AI assistants (Claude Code CLI) handle 100% of coding
- Human developer focuses on decisions and direction
- Step-by-step screenshot methodology for Xcode tasks
- Persistent memory via developer notes system
- Calm, methodical workflow

### GitHub as Sync-Only

- NO CI/CD, automation, or GitHub Actions
- Repository purely for code backup and sync
- Push from Machine A → Pull on Machine B
- Keep it simple, keep it clean

### Communication Style

- TL;DR concise responses
- Single-action steps with pauses
- No verbosity unless requested
- Focus on bugs/errors only

## Getting Help

- **Documentation:** Start with the [User Guide](User-Guide.md)
- **Issues:** Check [Troubleshooting](Troubleshooting.md)
- **Development:** See [Development](Development.md)
- **Contact:** Email michael@fluharty.com

---

**Self-hosted web services, BBS style, for 2025**
