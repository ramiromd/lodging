---
name: google-maps-hospedajes
description: Busca hospedajes (hoteles, hosterías, hostels, cabañas, etc.) en Google Maps usando el MCP @cablate/mcp-google-map. Úsala siempre que el usuario quiera encontrar alojamientos, buscar hoteles, explorar opciones de hospedaje, o investigar dónde quedarse en una ciudad, zona, o dentro de un radio de distancia. Actívala cuando el usuario mencione: "buscar hotel", "hospedajes en", "dónde quedarme", "alojamiento en", "hoteles cerca de", "en un radio de X km", o cualquier consulta sobre búsqueda de alojamiento por zona, ciudad o proximidad.
---

# Skill: Búsqueda de Hospedajes en Google Maps

API utilizada: [`@cablate/mcp-google-map`](https://maps.googleapis.com/maps/api)
Herramientas principales: `geocoding`

## Descripción general

Esta skill permite buscar y consultar hospedajes usando las APIs de Google Maps. Lee la API Key, nombrada como `GOOGLE_MAPS_KEY`, desde el archivo `.env` del proyecto y la usa para autenticarse las APIs de Google Maps.

## Pre-requisitos

Antes de ejecutar cualquier búsqueda, verificar:

1. Que existe un archivo `.env` en el directorio raíz del proyecto con la variable:
   ```
   GOOGLE_MAPS_API_KEY=tu_api_key_aqui
   ``

Si falta alguno de estos, informar al usuario antes de continuar. 

---

## Flujo principal: Buscar hospedajes por zona o ciudad

## Modo A — Búsqueda por radio (nearby search)

Usar cuando el usuario pide: "hoteles a X km de [lugar]", "hospedajes cerca de [coordenadas o dirección]", "alojamiento en un radio de X km (kilometros)".

### Paso 1 — Obtener coordenadas del punto central

- Realizar una consulta GET a la siguiente API `https://maps.googleapis.com/maps/api/geocode/json`
  - Utilizar como valor del parámetro `key`, la variable de entorno `GOOGLE_MAPS_KEY`.
  - Utilizar como valor del parámetro `address`, el [lugar] indicado por el usuario.
- Una vez geolocalizada la ubicación solicitada, mostrar en pantalla:
  - El valor del campo `formatted_address`, provisto en la respuesta de la consulta GET.
  - El valor del campo `place_id`, provisto en la respuesta de la consulta GET.
  - Los valores de la latitud `geometry.location.lat` y longitud `geometry.location.lng`
- Recordar los valores de latitud `geometry.location.lat` y longitud ``geometry.location.lng` para el siguiente paso.