# ================================
# 🐋 GymWale Auth Service Dockerfile
# ================================

# 1️⃣ Use a lightweight JDK image
FROM eclipse-temurin:25-jdk-alpine AS builder
WORKDIR /app

# 2️⃣ Copy Gradle build files
COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle

# 3️⃣ Download dependencies (for caching)
RUN ./gradlew dependencies --no-daemon || true

# 4️⃣ Copy source code and build the app
COPY . .
RUN ./gradlew clean bootJar --no-daemon

# 5️⃣ Use a minimal runtime image
FROM eclipse-temurin:25-jre-alpine
WORKDIR /app

# Copy the built jar
COPY --from=builder /app/build/libs/*.jar app.jar

# 6️⃣ Expose port and run
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
