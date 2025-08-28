# MCPProxyV1

Este repositorio contiene un proxy basado en FastMCP que permite conectarse simultáneamente a dos servidores MCP remotos: **geo** y **weather**. El proxy expone un único endpoint HTTP, facilitando el acceso centralizado a las herramientas de ambos servidores.

## Descripción

El proxy actúa como intermediario entre el cliente MCP y los servidores remotos, permitiendo consultar información geográfica y meteorológica de cualquier localización a través de un solo punto de acceso. Esta arquitectura simplifica la integración y gestión de agentes MCP distribuidos.

## Tools disponibles

- **get_coordinates** (servidor geo):
	- Argumento: `location: str`
	- Retorna: Un JSON con las coordenadas geográficas `{ "latitude": float, "longitude": float }`

- **get_current_weather** (servidor weather):
	- Argumentos: `latitude: float, longitude: float`
	- Retorna: Un JSON con la información meteorológica actual (temperatura, humedad, etc.)

## Requisitos previos

- Python (compatible con FastMCP)
- FastMCP >= 2.11.3
	- Ya incluido en los archivos `pyproject.toml` de los servidores remotos

## Despliegue

1. Clona este repositorio y accede a la carpeta correspondiente.
2. Inicia los servidores remotos:
	 - Geo:
		 ```powershell
		 cd mcp-geo-http
		 python main.py
		 ```
	 - Weather:
		 ```powershell
		 cd mcp-weather-http
		 python main.py
		 ```
3. Inicia el proxy:
	 ```powershell
	 cd MCPProxyV1/mcp-proxy
	 python main.py
	 ```
4. El proxy estará disponible en:
	 - `http://localhost:8002/mcp`

Puedes conectarte a este endpoint usando cualquier cliente compatible con MCP HTTP.

## Autor

Pablo Maldonado

## Hashtags

#FastMCP #MCP #Proxy #Agents
