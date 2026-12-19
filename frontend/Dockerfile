FROM node:22-alpine AS builder
WORKDIR /app
COPY . .
RUN --mount=type=tmpfs,target=/app/node_modules \
    --mount=type=tmpfs,target=/root/.npm \
    --mount=type=secret,id=ca \
    if [ -f /run/secrets/ca ]; then export NODE_EXTRA_CA_CERTS=/run/secrets/ca; fi; \
    npm ci --no-audit --no-fund && \
    CI=true npm test -- --watchAll=false --runInBand && npm run build
FROM busybox:1.37
COPY --from=builder /app/build /app/build
CMD ["cp", "-r", "/app/build/.", "/static/"]
