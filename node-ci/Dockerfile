FROM node:lts

RUN apt-get update \
    && apt-get install --yes --no-install-recommends jq rsync \
    && rm -rf /var/lib/apt/lists/*
    
RUN corepack enable \
    && npx get-pnpm \
    && npm install --global eas-cli firebase-tools \
    && npm cache clean --force
