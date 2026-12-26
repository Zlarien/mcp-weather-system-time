# Serveur MCP météo et heure

Un petit serveur [MCP](https://modelcontextprotocol.io) en Python : il donne à un assistant IA la météo d'une ville et l'heure de votre ordinateur.

[English version](README.md)

## Essayer

Python 3.12 sous Windows ; sous Linux ou macOS, remplacez par `.venv/bin/python`.

```bash
git clone https://github.com/Zlarien/mcp-weather-system-time.git && cd mcp-weather-system-time
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -c "import server; print(server.get_system_time()['iso8601'])"
```

L'heure ne demande aucune clé. Les deux outils météo demandent une [clé OpenWeatherMap](https://openweathermap.org/api) gratuite. La configuration à coller dans un client MCP est dans la [page anglaise](README.md#connect-an-mcp-client).

## Les trois outils

| Outil | Ce qu'il renvoie |
|---|---|
| `get_current_weather(city)` | température, vent, humidité, visibilité |
| `get_forecast(city, days)` | jusqu'à 5 jours, par tranches de 3 heures |
| `get_system_time()` | date, heure, fuseau, version du système et nom de l'ordinateur |

## Limites

- Aucun test automatique. Un client MCP a listé les trois outils et reçu l'heure ; les vrais appels météo n'ont pas été vérifiés pour cette page.
- Les réponses météo sont en français et en unités métriques, c'est fixé dans le code.
- Le serveur est écrit pour mcp 1.x : `requirements.txt` s'arrête avant la version 2.
