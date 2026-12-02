# dockerfile has 2 stages, first to build, the second to run

# Stage 1: build
# Get the image node24 and npm, name the image as build
FROM node:24-alpine AS build

# Work directory
WORKDIR /app

# Copy dependencies files and install the exact versions in the lock file, including development tools needed for the build
COPY package.json package-lock.json ./
RUN npm ci

# Copy the rest of the code execpt what dockerignore file excludes
# Makes sure that public exists, so the later COPY doesn't fail
# Compiles Next.js app into .next/
COPY . .
RUN mkdir -p public
RUN npm run build

# Stage 2: run
# Starts a fresh image. Nothing from stage 1 comes along unless you copy it.
FROM node:24-alpine

# Create the app folder in the new image
WORKDIR /app

# Runs in production mode
# Listens on all network interfaces, so the app is reachable from outside the container.
# Server port
ENV NODE_ENV=production
ENV HOSTNAME=0.0.0.0
ENV PORT=8080

# Copies server.js and only the dependencies it needs
# Copies the browser Javascript and CSS
# Copies public files, such as images
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public

# Creates a non-root user with UID 1000 and switches to that user. This is a security best practice to avoid running the application as the root user.
USER 1000

EXPOSE 8080

# Command to check if the container is healthy. It checks if the health endpoint is reachable, and if not, it exits with a non-zero status code.
HEALTHCHECK CMD wget -q --spider http://127.0.0.1:8080/healthz || exit 1

# Command to run the app. It runs the server.js file using Node.js.
CMD ["node", "server.js"]