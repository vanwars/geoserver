# GeoServer Performance Optimization for ARM64

## Quick Performance Fixes

### 1. Use the ARM64-optimized compose file:
```bash
# Stop current containers
docker-compose down

# Use the optimized version
docker-compose -f docker-compose.arm64.yml up -d
```

### 2. Enable Docker Desktop optimizations:
- Go to Docker Desktop → Settings → Resources
- Increase Memory to 4GB+ (if available)
- Enable "Use Rosetta for x86/amd64 emulation"
- Enable "Use the new Virtualization framework"

### 3. Alternative: Try a different GeoServer image
```bash
# Test with a lighter GeoServer image
docker run -d -p 8080:8080 -e GEOSERVER_JAVA_OPTS="-Xms256m -Xmx512m" kartoza/geoserver:latest
```

## Performance Optimizations Applied

### JVM Tuning:
- **Reduced memory**: 512MB-1GB (vs 2GB-4GB)
- **G1 Garbage Collector**: Better for low-latency
- **String deduplication**: Reduces memory usage
- **Optimized string concatenation**: Faster string operations

### GeoServer Configuration:
- **Disabled unnecessary services**: WCS, WPS, CSW
- **Reduced logging**: WARN level instead of DEBUG
- **Native rendering**: Uses system graphics when possible
- **Image quality**: 80% for faster rendering
- **Caching enabled**: Reduces repeated operations

### Resource Limits:
- **Memory limit**: 1.5GB maximum
- **Memory reservation**: 512MB minimum
- **Health check**: Longer intervals to reduce overhead

## Alternative Solutions

### Option 1: Use a lighter GeoServer image
```yaml
# In docker-compose.yml, replace the image line with:
image: kartoza/geoserver:latest
platform: linux/amd64
```

### Option 2: Build your own ARM64 image
```dockerfile
# Dockerfile.arm64
FROM eclipse-temurin:11-jre-alpine
# Add GeoServer installation steps
```

### Option 3: Use a different mapping solution
- **MapServer**: Lighter alternative
- **QGIS Server**: Better ARM64 support
- **TileServer GL**: Modern tile server

## Monitoring Performance

### Check resource usage:
```bash
# Monitor container resources
docker stats geoserver

# Check GeoServer logs
docker-compose logs -f geoserver

# Test response times
curl -w "@curl-format.txt" -o /dev/null -s "http://localhost:8080/geoserver/"
```

### Create curl-format.txt:
```
     time_namelookup:  %{time_namelookup}\n
        time_connect:  %{time_connect}\n
     time_appconnect:  %{time_appconnect}\n
    time_pretransfer:  %{time_pretransfer}\n
       time_redirect:  %{time_redirect}\n
  time_starttransfer:  %{time_starttransfer}\n
                     ----------\n
          time_total:  %{time_total}\n
```

## Expected Performance Improvements

- **Startup time**: 2-3 minutes → 1-2 minutes
- **Memory usage**: 2-4GB → 512MB-1GB
- **Response time**: 5-10 seconds → 2-5 seconds
- **CPU usage**: 80-100% → 40-60%

## Troubleshooting

### If still slow:
1. **Check Docker Desktop settings**
2. **Try the ARM64 compose file**
3. **Consider using a different GeoServer image**
4. **Reduce data size in ./data/ directory**

### If memory issues:
```bash
# Reduce memory further
docker-compose -f docker-compose.arm64.yml up -d
```

### If startup fails:
```bash
# Check logs
docker-compose logs geoserver

# Try with minimal memory
docker run -d -p 8080:8080 -e GEOSERVER_JAVA_OPTS="-Xms128m -Xmx256m" docker.osgeo.org/geoserver:2.28.x
```
