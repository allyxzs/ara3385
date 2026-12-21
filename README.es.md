# Patrones en la naturaleza · Explorador · ARA 3385

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Explora patrones naturales término a término: término n, suma acumulada, promedio y el siguiente.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Explora patrones naturales término a término: término n, suma acumulada, promedio y el siguiente. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Escribe los tres primeros términos a mano antes de confiar en la fórmula.
- El promedio de una sucesión aritmética es el término del medio: verifícalo.
- Un paso negativo convierte el crecimiento en cuenta atrás; pruébalo.
- Escalar cada término escala la suma por el mismo factor.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33850> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Primer término** = `8.0`
- **Paso entre términos** = `1.618`
- **Cuántos términos** = `10.0`
- **Factor de escala** = `1.0`

Salidas:

- **Último término**: `22.56`
- **Suma de términos**: `152.81`
- **Término promedio**: `15.28`
- **Siguiente término**: `24.18`

```console
$ ./bin/ara3385 demo
Patterns in Nature Explorer
{"agent": "ara3385", "name": "Patterns in Nature Explorer", "inputs": [8.0, 1.618, 10.0, 1.0], "result": [22.56, 152.81, 15.28, 24.18]}
$ ./bin/ara3385 calculate 8.0 1.618 10.0 1.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3385","port":33850}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
