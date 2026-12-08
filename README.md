# Chart Spider

A small asynchronous web app that collects the current top rock and metal albums from two sources, Discogs and the UK Official Charts, and shows them on one page.

Built in 2022 as a learning project for async Python.

## How it works

- `aiohttp.ClientSession` fetches both pages asynchronously
- the HTML is parsed into the top 10 albums from each source
- an `aiohttp` web server renders the results with a Jinja2 template (styled with Pico CSS)

## Tech stack

Python · asyncio · aiohttp · Jinja2

## Running

```bash
pipenv install
pipenv run python app.py
```

Then open http://localhost:8080

> The parser relies on the page layout of both sites as it was in 2022. If either site has changed its HTML since then, that source may come back empty.
