# FactorsBT Rust Backend Dockerfile
# Stage 1: Build
FROM rust:1.99.1-bookworm AS builder

WORKDIR /usr/src/factorsbt

# Copy Cargo.toml files first for caching
COPY rust/Cargo.toml rust/Cargo.lock ./

# Copy crates
COPY rust/crates/ ./rust/crates/

# Create empty src for dependency caching
RUN mkdir -p rust/crates/engine/src \
    rust/crates/backend/src \
 rust/crates/contracts/src \
    rust/crates/data/src

# Build dependencies only (will be invalidated on source changes)
RUN cargo fetch --locked 2>/dev/null || true

# Copy source code
COPY rust/src/ ./rust/src/
COPY rust/Cargo.toml ./rust/Cargo.toml

# Build the backend
RUN cargo build --locked --release -p factorsbt-backend 2>/dev/null || \
    cargo build --locked --release 2>/dev/null || true

# Stage 2: Runtime
FROM debian:bookworm-slim AS runtime

# Install only essential runtime deps
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy built binary from builder
COPY --from=builder /usr/src/factorsbt/target/release/factorsbt-backend ./

# Default command
ENTRYPOINT ["./factorsbt-backend"]

# Expose default port if backend has HTTP server
EXPOSE 8080

# Labels
LABEL org.factorsbt.name="factorsbt-backend" \
      org.factorsbt.version="0.1.0" \
      org.factorsbt.description="FactorsBT Rust backend service"