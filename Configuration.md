# Configuration

## Authentication

Album Finder supports four types of authentication:
- Basic auth, in single user mode
- OIDC, with multi-user support
- APIKey authentication, which can be configured and used alongside Basicauth and OIDC
- No authentication, not recommended if exposing this instance

### Basic Auth

In work...

### OIDC

OIDC has been tested with [Authentik](https://goauthentik.io/). It is untested with others.

In Authentik, set up OIDC as follows:
1. Login to the admin interface.
2. Select Applications --> Create with Provider.
    - Policy engine mode: Any
    - Provider: OAuth2/OpenID
    - Client type: Confidential
    - Redirect URIs/Origins: https://album-finder.example.com/auth/callback
    - Advanced protocol settings, Scopes: Include email, openid, profile, and offline_access
3. Copy the following fields into your OIDC settings:
<img width="1529" height="584" alt="image" src="https://github.com/user-attachments/assets/feb6ef20-aaea-4b60-997d-fcc278544446" />


### APIKey Auth

APIKey authentication can be used alongside both Basicauth and OIDC. It can be used for stateless authentication and must be passed to every api request in the header `x-api-key`.

| .env Variable | Header | Key |
|---------------|--------|-----| 
| API_KEY | x-api-key | Generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))" |

## Lidarr Webhook

The Lidarr webhook is used to enable the Album Finder app to receive information on which albums have been successfully downloaded in Lidarr. 

> [!NOTE]
> To use Lidarr Webhooks feature, APIKey authentication must be configured if Basicauth or OIDC are enabled. APIKey is not required for this feature if authentication is disabled.

To configure:
1. In Lidarr, go to Settings --> Connect
2. Click +
3. Select Webhook
4. Create the following settings
    - Name: Something memorable
    - Triggers:
        - On Grab
        - On Release Import
        - On Artist Add
    - URL: https://album-finder.example.com/webhook/lidarr
    - Method: POST
    - Headers:

| Key | Value | .env Variable |
|-----|-------|---------------|
| x-webhook-key | Generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))" | LIDARR_WEBHOOK_KEY |
| x-api-key | Value generated above. | API_KEY |

## Scale Up

Scale up horizontally up to three instances.

Usage: 
- Run: `docker compose -f docker-compose.yml -f docker-compose.scale.yml up -d`
- Stop: `docker compose -f docker-compose.yml -f docker-compose.scale.yml down`

Caddy configuration for scaling up:

    album-finder.example.com {
        # Optional: Enable logging
        import logging
    
        # Load balancer configuration
        reverse_proxy {
            # Backend app instances
            to localhost:3001 localhost:3011 localhost:3021
            
            # Load balancing policy (round-robin by default)
            # Options: random, least_conn, round_robin, first, ip_hash, uri_hash, header, cookie
            lb_policy round_robin
            
            # Health checks
            health_uri /healthz
            health_interval 30s
            health_timeout 10s
            health_status 2xx
            
            # Retry failed requests on other backends
            lb_try_duration 5s
            lb_try_interval 250ms
            
            # Preserve original headers
            header_up X-Real-IP {remote_host}
            header_up X-Forwarded-For {remote_host}
            header_up X-Forwarded-Proto {scheme}
            header_up X-Forwarded-Host {host}
            
            # Connection settings
            flush_interval -1
            
            # Optional: Enable if backends support HTTP/2
            # transport http {
            #     versions h2c 1.1
            # }
        }
        
        # Security headers
        header {
            # Enable HSTS
            Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
            
            # Prevent MIME sniffing
            X-Content-Type-Options "nosniff"
            
            # Enable XSS protection
            X-Frame-Options "SAMEORIGIN"
            
            # Remove Server header
            -Server
        }
    }