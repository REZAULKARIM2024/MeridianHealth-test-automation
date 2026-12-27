FROM node:26-alpine
# The base image can lag behind Alpine's security fixes, so install them here.
RUN apk upgrade --no-cache
WORKDIR /app
COPY package.json package-lock.json ./
# npm is only needed to install packages. The running app uses node alone, so
# npm is removed afterwards, along with the vulnerable packages inside it.
RUN npm ci --omit=dev \
  && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /root/.npm
COPY src ./src
ENV NODE_ENV=production PORT=4000
EXPOSE 4000
# Drop root: the node image ships an unprivileged "node" user.
USER node
# Schema + seed are idempotent (CREATE IF NOT EXISTS / migrations), so run them on every start.
CMD ["sh", "-c", "node src/initDb.js && node src/index.js"]
