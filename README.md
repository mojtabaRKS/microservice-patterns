# Microservices Patterns — Persian Translation

This repository contains a Persian translation of *Microservices Patterns* by Chris Richardson. The website is built with [MkDocs](https://www.mkdocs.org/) and the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme.

## Run locally

### Prerequisites

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) or another Docker installation that includes Docker Compose.

### Start the documentation site

From the project root, run:

```bash
docker compose up --build
```

Open <http://localhost:8001> in your browser.

The project directory is mounted into the container, so changes to Markdown files and stylesheets are reflected automatically in the browser.

To run the service in the background, use:

```bash
docker compose up --build --detach
```

To stop and remove the local container, run:

```bash
docker compose down
```

## Build the static site

With the documentation service running, generate the static site with:

```bash
docker compose exec docs mkdocs build
```

The generated files are written to the `site/` directory.

## Project structure

```text
.
├── data/              # Translation pages and site assets
├── compose.yaml       # Local Docker Compose configuration
├── Dockerfile         # MkDocs Material development image
└── mkdocs.yml         # Site navigation and MkDocs configuration
```

## Add or edit content

1. Add or update Markdown files in `data/`.
2. Update the `nav` section in `mkdocs.yml` when adding a new page.
3. Preview the result at <http://localhost:8001>.

## Troubleshooting

- If port `8001` is already in use, change the first port number in `compose.yaml` (for example, `8002:8000`) and open the corresponding URL.
- If dependency or image changes are not picked up, rebuild without the Docker cache:

  ```bash
  docker compose build --no-cache
  docker compose up
  ```

## License and copyright

This repository is an unofficial translation project. Copyright for the original book belongs to its author and publisher. Add a project license before redistributing translation content or accepting contributions under specific terms.
