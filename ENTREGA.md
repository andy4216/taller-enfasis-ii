# Entrega — Taller

**Estudiantes:** Carlos Castro

**Fecha:** 3 de agosto de 2026

**Rama:** taller-castro

\---

## 1\. Tabla comparativa



| 1 | 95,5 MB de dev tools que la API no ejecuta | 26 | eliminada la instruccion | herramientas de desarrollo no van en runtime |

| Métrica | Original | Optimizada | Mejora | Comando usado |

|---|---|---|---|---|

| Tamaño | 481,4 MB | 55,7 MB | -88,4% | `./scripts/medir.sh` |

| Capas | 15 | 9 | -6 | `docker image inspect --format '{{len .RootFS.Layers}}'` |

| Build en frío | 4m33s | 1m15s | -72% | `time docker build --no-cache` |

| Rebuild tras cambio de código | 33,626 s | 0,948 s | 35x mas rapido | `time docker build` |

| Usuario efectivo | root | appuser | corregido | `docker image inspect --format '{{.Config.User}}'` |

| Prueba funcional | PASA | PASA | se mantiene | `./scripts/prueba-funcional.sh` |---

## 2\. Fallas identificadas

cat entrega/rejilla-diagnostico.md*(Agrega las filas que hayas encontrado.)*

\---

## 3\. El secreto

**¿La imagen pesa menos después del `rm`?**

No, pesa mas. Las capas de una imagen son inmutables y aditivas: el `rm` no puede borrar contenido de una capa anterior, solo escribe un marcador whiteout (`app/.wh..dbpass`) que ocupa 8,19 kB. El archivo original de 12,3 kB sigue intacto en el blob de la capa que lo creo.

**¿La contraseña sigue siendo recuperable? Evidencia:**

```
(pega aquí la salida del comando que lo demuestra)
```

**¿Cuál es la forma correcta de manejar ese secreto?**

\---

## 4\. Comparativa de imágenes base

| Base | Tamaño final | Tiempo de build | Observaciones |

|---|---|---|---|

| `python:3.12` | 405,6 MB | 27,97 s | Incluye la cadena buildpack-deps: 1187,6 MB de base con herramientas de compilacion innecesarias en runtime |

| `python:3.12-slim` | 55,7 MB | 21,46 s | Menor tamano y menor tiempo de build. Mantiene glibc, compatible con las ruedas manylinux de PyPI |

| `python:3.12-alpine` | 57,6 MB | 59,55 s | Descartada: mayor tamano, mayor tiempo de build e incompatibilidad de herramientas (adduser en lugar de useradd) |**Cuál elegiríamos para producción y por qué:**

python:3.12-slim. La base completa arrastra 1187,6 MB de buildpack-deps que no se usan en runtime, y alpine no compensa: pesa mas (57,6 MB frente a 55,7 MB), tarda casi el triple (59,55 s frente a 21,46 s) y obliga a cambiar herramientas del sistema (adduser en lugar de useradd).

\---

## 5\. Un cambio que intentamos y no funcionó

**Qué intentamos:**

**Qué pasó:**

**Por qué no funcionó:**

\---

## 6\. Nuestro Dockerfile final

```dockerfile
(FROM python:3.12-slim

RUN useradd --create-home --uid 10001 appuser

WORKDIR /app

COPY app/requirements.txt ./app/requirements.txt

RUN pip install --no-cache-dir -r app/requirements.txt

COPY --chown=appuser:appuser app/ ./app/

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \\

&#x20; CMD \["python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health').status==200 else 1)"]

CMD \["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"])
```

