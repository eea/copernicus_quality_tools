# Keep this version aligned with package.json and package-lock.json. The upstream
# image contains browsers and their system dependencies, without runner apt work.
FROM mcr.microsoft.com/playwright:v1.66.0-noble@sha256:34fd38488e4367bb217f88795119f8f07eb2822ee8684d7f24d3430945319bbe

WORKDIR /opt/qc-tool-browser
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts --no-audit --no-fund
COPY playwright.config.cjs uploads.spec.cjs ./
CMD ["npm", "test"]
