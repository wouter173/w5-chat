FROM node:26.15.1-slim AS base
RUN apt-get update \
  && apt-get install -y \
  python3 \
  make \
  g++ \
  sqlite3 \
  libsqlite3-dev \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN npm install -g turbo@2 pnpm@12.21.0

FROM base AS builder
COPY . .

RUN turbo prune @w5-chat/server --docker


FROM base AS installer
COPY --from=builder /app/out/json/ .
RUN pnpm install --prod --frozen-lockfile
COPY --from=builder /app/out/full/ .

FROM node:26.15.1-slim AS runner
WORKDIR /app

ENV NODE_ENV=production

COPY --from=installer /app/ .
CMD ["node", "apps/server/src/index.ts"]
