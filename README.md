# GeoServer Docker Compose Setup

This Docker Compose setup provides a complete GeoServer environment with PostgreSQL database and pgAdmin for management.

## Quick Start

1. **Start all services:**
   ```bash
   # For better performance on ARM64 (Apple Silicon)
   docker-compose -f docker-compose.arm64.yml up -d
   
   # Or use the standard version
   docker-compose up -d
   ```

2. **Access the services:**
   - **GeoServer:** http://localhost:8080/geoserver/
     - Username: `admin`
     - Password: `geoserver`
 
# Tile Server:
If you want zoom level z = 2, x = 1, y = 1:

http://localhost:8080/geoserver/gwc/service/tms/1.0.0/ne:coastlines@WebMercatorQuad@png/2/1/1.png


If you want zoom level z = 3, x = 4, y = 2:

http://localhost:8080/geoserver/gwc/service/tms/1.0.0/ne:coastlines@WebMercatorQuad@png/3/4/2.png


# CORS
On Docker: `cd /usr/local/tomcat/webapps/geoserver/WEB-INF`


To install vim on Docker, change the /tmp permissions:

```
chmod 1777 /tmp
```