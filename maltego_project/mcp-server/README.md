# Maltego MCP Server

An MCP (Model Context Protocol) server for controlling Maltego via AI-powered text commands.

## Overview

This MCP server enables AI assistants to interact with Maltego's graphical link analysis tool through text-based commands. It bridges the gap between natural language instructions and Maltego's GUI operations, allowing for automated investigations and OSINT workflows.

## Features

- **Entity Management**: Create and manage Maltego entities through natural language
- **Transform Execution**: Run Maltego transforms programmatically
- **Graph Querying**: Query investigation graphs using natural language
- **OSINT Automation**: Streamline person-based investigations and incident reconstruction

## Project Structure

```
mcp-server/
├── src/
│   ├── __init__.py
│   ├── server.py          # Main server implementation
│   ├── tools/            # Tool implementations
│   │   └── __init__.py
│   └── resources/        # Resource implementations
│       └── __init__.py
├── tests/                # Test files
├── requirements.txt      # Python dependencies
├── pyproject.toml       # Project configuration
├── README.md
└── .gitignore
```

## Installation

### Prerequisites

- Python 3.10 or higher
- Maltego installed and configured
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd mcp-server
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

Or install in development mode:
```bash
pip install -e ".[dev]"
```

## Usage

### Running the Server

Start the MCP server:
```bash
python src/server.py
```

Or if installed as a package:
```bash
maltego-mcp-server
```

### Available Tools

#### 1. Create Entity
Create a new entity in the Maltego graph.

**Parameters:**
- `entity_type` (string): Type of entity (Person, Email, Phone, etc.)
- `value` (string): Value of the entity

**Example:**
```json
{
  "entity_type": "Person",
  "value": "John Doe"
}
```

#### 2. Run Transform
Execute a Maltego transform on an entity.

**Parameters:**
- `transform_name` (string): Name of the transform
- `entity_id` (string): ID of the target entity

**Example:**
```json
{
  "transform_name": "EmailToPhoneNumber",
  "entity_id": "entity_123"
}
```

#### 3. Query Graph
Query the investigation graph using natural language.

**Parameters:**
- `query` (string): Natural language query

**Example:**
```json
{
  "query": "Find all email addresses connected to John Doe"
}
```

## Development

### Running Tests

```bash
pytest tests/
```

### Code Formatting

```bash
black src/
```

### Type Checking

```bash
mypy src/
```

## Configuration

Configuration options can be set through environment variables or a `.env` file:

- `MALTEGO_API_KEY`: API key for Maltego integration
- `MALTEGO_HOST`: Maltego server host (default: localhost)
- `MALTEGO_PORT`: Maltego server port (default: 8080)

## Architecture

The server follows the MCP specification and consists of:

1. **Server Core** (`src/server.py`): Main MCP server implementation
2. **Tools** (`src/tools/`): Implementations of Maltego operations
3. **Resources** (`src/resources/`): Data resources accessible to the LLM

## Roadmap

### Phase 1: Core Functionality (Current)
- [x] Basic MCP server setup
- [ ] Entity creation and management
- [ ] Transform execution
- [ ] Graph querying

### Phase 2: Enhanced OSINT Support
- [ ] Person-based investigation templates
- [ ] Incident reconstruction workflows
- [ ] Advanced NLP for investigation queries
- [ ] Multi-source data integration

### Phase 3: AI Integration
- [ ] Smart transform recommendations
- [ ] Pattern recognition
- [ ] Predictive analysis
- [ ] Automated report generation

### Phase 4: Production Ready
- [ ] Performance optimization
- [ ] Security hardening
- [ ] Comprehensive testing
- [ ] Documentation and examples

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:
- Open an issue on GitHub
- Check the documentation
- Contact the development team

## References

- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [Maltego Documentation](https://docs.maltego.com/)
- [OSINT Investigation Guide](../maltego_mcp_server/osint_investigation_analysis_report.md)
