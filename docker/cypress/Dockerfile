FROM cypress/included:16.7.0@sha256:83cbe9429f642537260ecb496867f344103402dc6991fac4bccfe1a3abdf24bf

WORKDIR /root

COPY package-lock.json package-lock.json
COPY package.json package.json
RUN npm ci --ignore-scripts


ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://local-proxy/supervision/workflow

COPY cypress.config.js .
COPY cypress cypress
