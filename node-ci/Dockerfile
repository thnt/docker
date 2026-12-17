FROM node:lts-slim

RUN apt-get update \
    && apt-get update && apt-get install --yes --no-install-recommends git curl ca-certificates jq rsync \
    && rm -rf /var/lib/apt/lists/*
    
RUN npx get-pnpm \
    && npm install --global eas-cli firebase-tools \
    && npm cache clean --force

ENV PATH="/root/.local/share/pnpm/bin:${PATH}"
