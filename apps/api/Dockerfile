FROM node:24-slim AS base
RUN npm install -g --ignore-scripts pnpm@12.29.0
WORKDIR /app

# манифесты нужны всем стадиям установки, чтобы lock-файл совпал
FROM base AS manifests
COPY pnpm-workspace.yaml pnpm-lock.yaml package.json tsconfig.base.json ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
COPY packages/shared/package.json packages/shared/

FROM manifests AS prod-deps
RUN pnpm install --frozen-lockfile --prod --filter @schedule/api...

FROM manifests AS build
RUN pnpm install --frozen-lockfile --filter @schedule/api...
COPY apps/api apps/api
RUN pnpm --filter @schedule/api build

FROM node:24-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=prod-deps /app/node_modules ./node_modules
COPY --from=prod-deps /app/apps/api/node_modules ./apps/api/node_modules
COPY --from=build /app/apps/api/dist ./apps/api/dist
COPY apps/api/package.json ./apps/api/package.json
USER node
EXPOSE 3000
CMD ["node", "apps/api/dist/index.js"]