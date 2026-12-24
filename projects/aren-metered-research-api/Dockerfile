FROM node:22-slim
WORKDIR /src
COPY . /src
RUN npm ci --ignore-scripts 2>/dev/null || npm install --ignore-scripts
RUN npm run build 2>/dev/null || npx tsc 2>/dev/null || true
