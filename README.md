# Expense Tracker MCP Server
A lightweight, local Model Context Protocol (MCP) server built with FastMCP and SQLite. It enables Claude Desktop to track, query, and summarize your personal expenses directly through natural conversation while keeping all your financial data locally stored on your machine.

## Features
Local Storage: Stores all transactions safely in a local SQLite database (`expenses.db`).

## MCP Tools:

`add_expense`: Log new expenses with date, amount, category, subcategory, and notes.

`list_expenses`: Fetch detailed expense records within an inclusive date range.

`summrize`: Calculate category-wise spending totals for any date range (with optional category filtering).

## MCP Resources:

`expenses://categories`: Dynamic access to your `categories.json` file so Claude can reference your custom budget categories without restarting the server.

## Prerequisites
Python 3.10+ or 3.12

Claude Desktop installed

uv

## Project Structure 
expense-tracker-mcp/
├── main.py             # Server script containing FastMCP tools and DB logic
├── categories.json     # Custom category definitions (exposed as MCP resource)
├── expenses.db         # Auto-generated local SQLite database
└── README.md

## Claude Desktop Configuration
To connect this server to Claude Desktop, open or edit your %APPDATA%\Claude\claude_desktop_config.json file:

{
  "mcpServers": {
    "expense-tracker": {
      "command": "C:/Users/<YOUR_USERNAME>/.local/bin/uv.exe",
      "args": [
        "--directory",
        "D:/expense-tracker-mcp",
        "run",
        "main.py"
      ],
      "cwd": "D:/expense-tracker-mcp"
    }
  }
}