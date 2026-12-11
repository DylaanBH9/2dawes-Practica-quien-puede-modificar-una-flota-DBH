# Práctica: ¿quién puede modificar una flota?

Entrega de la práctica sobre autenticación, autorización, propiedad y reglas de estado en la API **bshipAlong** (DAW2).

- **Informe completo:** [INFORME.md](INFORME.md)
- **Evidencias del recorrido:** [evidencias/](evidencias/)

## Corte analizado

Repositorio base: <https://github.com/IES-Rafael-Alberti/bshipAlong>
Commit comprobado: `cf09a6ff793e7bd305c7beef15ae0656dd22eff1` (`cf09a6f`).

## Contenido de la entrega

| Ruta | Descripción |
|---|---|
| `INFORME.md` | Hash verificado, pasos, tabla de controles, estados HTTP, comparación antes/después, secuencia de turnos, victoria y respuestas al análisis con referencias al código. |
| `evidencias/estados-http.tsv` | Todas las peticiones realizadas y su estado HTTP. |
| `evidencias/barco-*.json` | Lecturas del barco con la cuenta propietaria antes y después de cada cambio (dueño y rival). |
| `evidencias/detalle-final-*.json` | Detalle de la partida al finalizar visto por anónimo, cada jugador y una cuenta ajena. |
| `evidencias/*-403.json` | Cuerpos de los rechazos por propiedad y por rol. |
| `evidencias/pruebas-automatizadas.txt` | Resultado de `ShipUpdateHttpTest`, `GamePrivacyHttpTest` y `MultiplayerClosureHttpTest`. |

## Reproducción

Requisitos: Git, JDK 25 y `openssl`.

```sh
git clone https://github.com/IES-Rafael-Alberti/bshipAlong.git
cd bshipAlong
git checkout cf09a6f
export APP_SECURITY_JWT_SECRET="$(openssl rand -base64 32)"
./mvnw spring-boot:run
```

La API usa H2 en memoria por defecto (los datos se pierden al parar). La práctica se ejecutó en el puerto `8082` porque el `8080` estaba ocupado en el equipo. Los detalles del modelo, las operaciones y las reglas están en el `README.md` y en `docs/guia-tableros-y-privacidad.md` del repositorio original.

## Nota

No se incluyen credenciales, tokens ni la clave JWT. Las cuentas usadas fueron de prueba y propias.
