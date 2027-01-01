FROM node:26.15.1-trixie-slim AS build

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.30.9-alpine

COPY --from=build /usr/src/app/dist /usr/share/nginx/html
EXPOSE 80
