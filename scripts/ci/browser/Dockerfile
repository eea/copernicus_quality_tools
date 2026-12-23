# Keep this version aligned with package.json and package-lock.json. The upstream
# image contains browsers and their system dependencies, without runner apt work.
FROM mcr.microsoft.com/playwright:v1.66.1-noble@sha256:6e51ecafc37cbc4a35e851b5610767561f89e7f0de7d2e91032b74a24f854199

WORKDIR /opt/qc-tool-browser
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts --no-audit --no-fund
COPY playwright.config.cjs uploads.spec.cjs ./
CMD ["npm", "test"]
