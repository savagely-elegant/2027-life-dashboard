
name: Build and publish dashboard

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v5
        with:
          node-version: 22

      - name: Extract dashboard
        run: |
          mkdir app
          unzip -q 2027-life-dashboard-starter.zip -d app
          APP_DIR=$(dirname "$(find app -name package.json -print -quit)")
          echo "APP_DIR=$APP_DIR" >> $GITHUB_ENV

      - name: Install and build
        run: |
          cd "$APP_DIR"
          npm install
          npm run build -- --base="/${{ github.event.repository.name }}/"

      - name: Prepare website folder
        run: |
          mkdir -p site
          cp -R "$APP_DIR/dist/." site/

      - name: Upload website
        uses: actions/upload-pages-artifact@v3
        with:
          path: site

  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Publish website
        id: deployment
        uses: actions/deploy-pages@v4
