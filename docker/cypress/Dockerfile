FROM cypress/included:16.6.0@sha256:725d0cdb3c5cc8b4ac91ab046a928b387e3d78268002998894c7abf0a3dfbc97

WORKDIR /root

COPY package-lock.json package-lock.json
COPY package.json package.json
RUN npm ci --ignore-scripts


ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://local-proxy/supervision/workflow

COPY cypress.config.js .
COPY cypress cypress
