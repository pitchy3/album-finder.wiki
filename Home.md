# Album Finder is a self-hosted, vibe-coded frontend for adding music to Lidarr.

[![Test Suite](https://github.com/pitchy3/album-finder/actions/workflows/test.yml/badge.svg)](https://github.com/pitchy3/album-finder/actions/workflows/test.yml) [![Build and Publish Docker Image](https://github.com/pitchy3/album-finder/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/pitchy3/album-finder/actions/workflows/docker-publish.yml)

## Key Features
### 🎵 Music Discovery
- **Dual Search Modes**
  - **Browse Artist**: Explore complete artist discographies with streaming results
  - **Find by Song**: Search albums by track name and artist
- **MusicBrainz Integration**: Comprehensive music metadata from MusicBrainz database
- **Cover Art**: Automatic cover art retrieval from Cover Art Archive and Lidarr
- **Smart Filtering**: Filter releases by type (Albums, EPs, Singles, Other)
- **Release Status**: Real-time Lidarr library status with download progress tracking
- **Streaming Search**: Progressive loading with visual feedback for large result sets

### 🎨 Modern User Interface
- **Dark/Light Mode**: Automatic theme detection with manual toggle
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Progressive Loading**: Streaming search results with batch updates
- **User Preferences**: Persistent settings for search behavior and UI preferences
- **Activity Dashboard**: Comprehensive view of search history and additions

### 🔐 Security
- **Flexible Authentication**
  - **OpenID Connect (OIDC)**: Enterprise SSO with providers like Authentik, Keycloak, Auth0
  - **Basic Authentication**: Simple username/password for self-hosted environments
  - **Optional Authentication**: Run without authentication for trusted networks
- **Advanced Security Features**
  - CSRF protection with double-submit cookies and origin validation
  - Secure session management with Redis backend
  - Token encryption for OIDC credentials (AES-256-GCM)
  - Rate limiting with progressive lockout for failed authentication attempts
  - Automatic token refresh for OIDC sessions
  - Secure password requirements (16+ chars, uppercase, number)
  - Input validation and sanitization
  - Security headers (CSP, HSTS, X-Frame-Options)
- **Session Management**: Redis-backed sessions with automatic cleanup
- **Activity Logging**: Comprehensive audit trail of user actions and authentication events

### 📊 Advanced Features
- **Multi-Layer Caching**: Redis and in-memory stores for optimal performance
- **Request Queue**: Fair scheduling system for concurrent users
- **Rate Limiting**: MusicBrainz API compliance with configurable delays
- **Webhook Support**: Real-time status updates from Lidarr for download completion
- **Activity Dashboard**: View search history, album/artist additions, and authentication logs
- **Download Retry**: Manual retry for failed downloads directly from logs page
- **Timezone Support**: Configurable timezone for accurate logging and display

### 🚀 Production Features
- **Horizontal Scaling**: Load balancer support for multiple instances
- **Docker Support**: Multi-stage builds with security best practices
- **Health Checks**: Built-in monitoring endpoints
- **Database Encryption**: Sensitive configuration data encrypted at rest
- **Graceful Shutdown**: Proper cleanup of resources and connections
- **Comprehensive Logging**: Structured logging with request tracking