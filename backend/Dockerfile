# ==============================================================================
# Stage 1: Build Spring Boot Executable JAR
# ==============================================================================
FROM maven:3.9.9-eclipse-temurin-17-alpine AS build

WORKDIR /build

# Copy pom.xml first to leverage Docker layer caching for Maven dependencies
COPY pom.xml .
RUN mvn -B -ntp dependency:go-offline

# Copy application source and build the executable fat JAR
# Tests are skipped during container image build because the repository currently
# has no test suite and tests should execute in CI before packaging.
COPY src ./src
RUN mvn -B -ntp clean package -DskipTests \
    && test -f /build/target/food-api-1.0.0.jar

# ==============================================================================
# Stage 2: Minimal Non-Root Java 17 Runtime
# ==============================================================================
FROM eclipse-temurin:17-jre-alpine AS runtime

WORKDIR /app

# Create a dedicated non-root user and group with explicit numeric IDs for Kubernetes runAsNonRoot
RUN addgroup -g 10001 -S appgroup \
    && adduser -u 10001 -S -G appgroup -H -D appuser

# Copy only the executable Spring Boot JAR from the build stage
COPY --from=build --chown=10001:10001 /build/target/food-api-1.0.0.jar /app/app.jar

# Container-friendly JVM memory and entropy settings
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=50.0 -Djava.security.egd=file:/dev/./urandom"

USER 10001:10001

EXPOSE 8080

# BusyBox wget is included in alpine; Kubernetes probes remain authoritative
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:8080/health || exit 1

# Use exec so the JVM runs as PID 1 and receives SIGTERM for graceful shutdown
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
