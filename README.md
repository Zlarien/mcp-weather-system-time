# MCP Weather & System Time Server

A small Python [MCP](https://modelcontextprotocol.io) server that gives an AI assistant the weather of a city and the time on your computer.

```console
$ python -c "import server; print(server.get_system_time()['iso8601'])"
2026-12-25T19:34:13.661912+01:00
```

[Version française](README.fr.md)

🇫🇷 Un petit serveur MCP en Python qui donne à un assistant IA la météo d'une ville et l'heure de votre ordinateur.

## Try it

Python 3.12 on Windows; on Linux or macOS use `.venv/bin/python`.

```bash
git clone https://github.com/Zlarien/mcp-weather-system-time.git && cd mcp-weather-system-time
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -c "import server; print(server.get_system_time()['iso8601'])"
```

The clock tool needs no key. The two weather tools need a free [OpenWeatherMap key](https://openweathermap.org/api).

## Connect an MCP client

```json
{
  "mcpServers": {
    "weather-time": {
      "command": "C:\\path\\to\\mcp-weather-system-time\\.venv\\Scripts\\python.exe",
      "args": ["C:\\path\\to\\mcp-weather-system-time\\server.py"],
      "env": { "OPENWEATHERMAP_API_KEY": "your_api_key_here" }
    }
  }
}
```

## How it works

One file, [server.py](server.py), over stdio, with three tools:

| Tool | Returns |
|---|---|
| `get_current_weather(city)` | Temperature, wind, humidity, visibility |
| `get_forecast(city, days)` | Up to 5 days in 3-hour slots |
| `get_system_time()` | Local date, time, time zone, plus the system version and the computer's name |

## Tests

No automated tests. An MCP client listed the three tools and got the time back; without a key, the weather tool answers that the key is not set.

## Limits

- The server is written for mcp 1.x: `requirements.txt` stops below 2.
- Weather answers are in French and in metric units, set in the code.
- Real weather calls were not checked for this page.
