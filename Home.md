# OpenCode Memory Wiki

Welcome to the OpenCode Memory documentation. This wiki provides comprehensive guides for installation, configuration, and usage of the persistent memory system for AI coding agents.

## What's New in v2.3

**Major Changes**:
- **User-Scoped Memories Removed**: All memories are now project-scoped by default
- **Simplified Configuration**: Consolidated `maxMemories` (removed `maxProjectMemories`)
- **Renamed Settings**: `userMemoryAnalysisInterval` → `userProfileAnalysisInterval`
- **Cleaner API**: Removed `scope` parameter from all memory operations
- **Streamlined UI**: Simplified stats and forms (no more user/project distinction)

**Breaking Changes**: See [Configuration Guide](Configuration-Guide#breaking-changes-v23) for migration instructions.

## What's New in v2.2

**Major Changes**:
- **Structured User Profile System**: Replaced user-scoped memories with comprehensive profile system
- **Profile Components**: Preferences (with confidence), patterns (with frequency), workflows, skill assessment
- **Profile Versioning**: Changelog tracking with snapshot support
- **Confidence Decay**: Automatic preference confidence decay over time
- **Web UI Profile Viewer**: New interface for viewing profile and changelog

## What's New in v2.0

**Major Changes**:
- **Prompt-Based Auto-Capture**: Replaced token-based system with simpler prompt-based approach
- **Unified Timeline**: Browse memories and prompts together with visual linking
- **Prompt-Memory Linking**: Bidirectional links between prompts and generated memories
- **User Learning System**: Analyzes user patterns from conversation history
- **Multi-Provider AI**: Support for OpenAI, Anthropic, and OpenAI-compatible APIs

## Quick Navigation

### Getting Started
- [Installation Guide](Installation-Guide) - Step-by-step installation instructions
- [Quick Start](Quick-Start) - Get up and running in 5 minutes
- [Configuration Guide](Configuration-Guide) - Complete configuration reference

### Core Features
- [User Profile System](User-Profile-System) - Automatic learning system
- [Memory Operations](Memory-Operations) - Using the memory tool
- [Web Interface](Web-Interface) - Managing memories through the UI
- [Auto-Capture System](Auto-Capture-System) - Automatic memory extraction

### Advanced Topics
- [API Reference](API-Reference) - REST API and tool reference
- [Embedding Models](Embedding-Models) - Local and API-based models
- [Performance Tuning](Performance-Tuning) - Optimization strategies

### Maintenance
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## What is OpenCode Memory?

OpenCode Memory is a plugin that provides AI coding agents with persistent memory across sessions. It uses vector embeddings and SQLite to store and retrieve contextual information efficiently.

### Key Capabilities

- **Project Memory System**: Persistent storage for project-specific knowledge
- **Structured User Profile**: Automatic learning of preferences, patterns, workflows, and skills
- **Vector Search**: Fast similarity-based retrieval
- **Unified Timeline**: Browse memories and prompts together
- **Prompt Linking**: Track memory origins with bidirectional links
- **Web Interface**: Full-featured UI for memory management
- **Auto-Capture**: Intelligent prompt-based memory extraction
- **Local-First**: All data stored on your machine
- **Zero Config**: Works out of the box with sensible defaults

## System Requirements

- Bun runtime (recommended) or Node.js 18+
- OpenCode AI platform
- 2GB RAM minimum (4GB recommended)
- 1GB disk space for database

## Quick Links

- [GitHub Repository](https://github.com/tickernelz/opencode-mem)
- [Issue Tracker](https://github.com/tickernelz/opencode-mem/issues)
- [OpenCode Platform](https://opencode.ai)

## Getting Help

If you encounter issues or have questions:

1. Check the [Troubleshooting](Troubleshooting) guide
2. Search existing [GitHub Issues](https://github.com/tickernelz/opencode-mem/issues)
3. Open a new issue with detailed information

## Contributing

Contributions are welcome. Please see the main README for contribution guidelines.
