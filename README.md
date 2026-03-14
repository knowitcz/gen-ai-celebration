# AI Workshop Celebration MCP

This project provides a tiny Python MCP server with exactly one tool:
`celebrate_success`.

## What it does

Celebrates the success.

## Requirements

- Python 3.10+
- [uv](https://docs.astral.sh/uv/) (optional, if not using pip)

## Dependencies

- `fastmcp==3.1.0` - FastMCP framework

## Install

### Using uv (recommended)

From the project root, install dependencies with `uv`:

```bash
uv sync
```

### Using pip (pure Python)

From the project root, create a virtual environment and install dependencies:

* On Windows;

   ```bash
	# Create and activate a virtual environment
	python3 -m venv venv
	venv\Scripts\activate

	# Install the project in editable mode
	pip install -e .
	```

* On Unix-like systems (Linux, macOS):

   ```bash
	# Create and activate a virtual environment
	python3 -m venv venv
	source venv/bin/activate

	# Install the project in editable mode
	pip install -e .
	```

## Run the MCP server

### Using uv

Use the project entrypoint:

```bash
uv run celebrating-mcp
```

### Using pip

If you've installed using pip and activated the virtual environment:

```bash
celebrating-mcp
```

Or run it directly with Python:

```bash
python src/celebrating_mcp/server.py
```

## Notes for workshop use

- The AI client must decide when it has finished successfully and then call
	`celebrate_success`.
- If there is no audio device available, the tool will return a funny failure
	message instead of crashing the server.
- The server expects MP3 files in [effects](effects).
