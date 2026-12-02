# Keep this version aligned with package.json and package-lock.json. The upstream
# image contains browsers and their system dependencies, without runner apt work.
FROM mcr.microsoft.com/playwright:v1.65.2-noble@sha256:d25b33f3d4d72b7cdc149823ebe8ced8df5d9cd2ceb543cfc92e1bfac071d2e5

WORKDIR /opt/qc-tool-browser
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts --no-audit --no-fund
COPY playwright.config.cjs uploads.spec.cjs ./
CMD ["npm", "test"]
