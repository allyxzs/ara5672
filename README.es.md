# Cronista de Seguridad Infantil en Casa · ARA 5672

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5672/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5672/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Seguridad Infantil en Casa logo">

**Cronista de seguridad infantil en casa con línea de tiempo, hitos, notas y retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Cronista de seguridad infantil en casa con línea de tiempo, hitos, notas y retrospectiva. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Escribe el diario de seguridad mientras está caliente: simulacros hechos, alarmas probadas, casi-accidentes anotados y el arreglo que agradecerás la próxima temporada.
- La seguridad infantil en casa se ve desde la altura de la rodilla: medicinas y limpiadores bajo llave en alto, cables fuera de alcance y objetos pequeños tratados como el riesgo que son.
- El progreso es información, no presión: una semana de seguridad más lenta es un dato para el plan, y ensayar con calma va antes que la prisa por el plazo. En una emergencia, llama primero al número local de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, rutinas, salud o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:56720> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Eventos de seguridad por registrar (controles de seguridad infantil)** = `32.0`
- **Ya registrados** = `8.0`
- **Registrados por semana** = `3.0`
- **Semanas de la retrospectiva** = `10.0`

Salidas:

- **Falta registrar**: `24.0`
- **Necesario por semana**: `2.4`
- **Proyección de registrados**: `32.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5672 demo
Child Safety at Home Chronicler
{"agent": "ara5672", "name": "Child Safety at Home Chronicler", "inputs": [32.0, 8.0, 3.0, 10.0], "result": [24.0, 2.4, 32.0, 25.0]}
$ ./bin/ara5672 calculate 32.0 8.0 3.0 10.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5672","port":56720}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu casa, rutinas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Enseña solo prevención y preparación y no reemplaza a los servicios de emergencia ni a profesionales calificados. En una emergencia, llama primero al número local de emergencia. La seguridad infantil en casa se ve desde la altura de la rodilla: medicinas y limpiadores bajo llave en alto, cables fuera de alcance y objetos pequeños tratados como el riesgo que son.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (56xx · Seguridad y Primeros Auxilios, educativo).
