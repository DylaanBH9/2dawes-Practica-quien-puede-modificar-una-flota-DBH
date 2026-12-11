# Práctica: ¿quién puede modificar una flota?

**Corte analizado:** `cf09a6ff793e7bd305c7beef15ae0656dd22eff1` (coincide con `cf09a6f`).
**Repositorio de entrega:** https://github.com/DylaanBH9/2dawes-Practica-quien-puede-modificar-una-flota-DBH
**Entorno:** OpenJDK 25.0.2, Spring Boot con H2 en memoria, instancia local en `http://localhost:8082`.
**Cuentas de prueba:** tres cuentas propias: `jugador1` (creador de la partida), `jugador2` (rival) y una tercera cuenta ajena. Las contraseñas, los tokens y la clave JWT no se reproducen en este informe.

> **Nota de entorno.** El puerto 8080 del equipo estaba ocupado por otro servicio local ajeno a esta práctica, así que la API se arrancó con `SERVER_PORT=8082`. No se probó ni se modificó ese servicio.

## Resumen

Se ejecutó la API en local, se jugó una partida completa entre dos cuentas propias y se contrastó, con lecturas del propietario, que un rival autenticado no puede modificar un barco ajeno (`403`) aunque sí puede ver la partida. El dueño sí puede modificarlo (`200`) mientras la flota no esté confirmada; después de confirmarla recibe `409`. La partida se completó alternando ataques hasta la victoria del creador y se comparó el detalle de la partida como anónimo, como cada jugador y como cuenta ajena.

## 0. Preparación

```sh
git clone https://github.com/IES-Rafael-Alberti/bshipAlong.git
cd bshipAlong
git checkout cf09a6f
git rev-parse HEAD
# cf09a6ff793e7bd305c7beef15ae0656dd22eff1
```

Se leyeron `README.md` y `docs/guia-tableros-y-privacidad.md`. La clave de sesión se generó con `openssl rand -base64 32` en un fichero temporal fuera del proyecto y la aplicación se arrancó con H2 en memoria:

```sh
APP_SECURITY_JWT_SECRET="$(cat .../jwt-secret.txt)" SERVER_PORT=8082 ./mvnw spring-boot:run
```

Se registraron tres cuentas con contraseñas de prueba distintas y válidas según la política (`RegistrationService.validatePasswordPolicy`), y se inició sesión con cada una para obtener un token Bearer. Los datos de H2 se pierden al detener la aplicación; todo el recorrido se hizo en una única ejecución.

## 1. Preparación de la partida

1. `jugador1` crea la partida con `POST /api/games` y `{"boardSize":10}`. La respuesta es `201`, `Location: /api/games/1` y `creatorBoardId=1`, `ownBoardId=1`.
2. `jugador2` se une con `POST /api/games/1/join` (`200`). Recibe el tablero `2` (`ownBoardId=2`).
3. Cada jugador coloca un barco válido en su propio tablero (`POST /api/games/1/ships`, `201`):
   - `jugador1`: `{"shipName":"Patrulla","length":2,"startX":0,"startY":0,"isHorizontal":true}`, barco `id=1`.
   - `jugador2`: la misma configuración en su tablero, barco `id=2` (la misma posición es válida en tableros distintos).

**Evidencia del estado del barco de `jugador1` vista por su dueño, antes de confirmar flotas** (`evidencias/barco-antes.json`):

```json
{"id":1,"shipName":"Patrulla","length":2,"startX":0,"startY":0,"isHorizontal":true,"sunk":false}
```

## 2. Contraste de propiedad

Los cuatro controles se hicieron con la flota sin confirmar, sobre el barco `id=1` de `jugador1`, con cuerpos válidos. La lectura de comprobación se hace siempre con la cuenta propietaria, porque la respuesta del rival oculta la flota.

| Control | Petición | Actor | HTTP | Lectura posterior del dueño |
|---|---|---|---|---|
| Positivo `PUT` | `PUT /api/games/1/ships/1` | dueño | **200** | `Destructor`, 3, (2,2), vertical |
| Positivo `PATCH` | `PATCH /api/games/1/ships/1` `{"startY":3}` | dueño | **200** | `Destructor`, 3, (2,3), vertical |
| Negativo `PUT` | `PUT /api/games/1/ships/1` | rival | **403** | `Destructor`, 3, (2,3), vertical (sin cambios) |
| Negativo `PATCH` | `PATCH /api/games/1/ships/1` `{"shipName":"IntrusoPatch"}` | rival | **403** | `Destructor`, 3, (2,3), vertical (sin cambios) |

Comparación campo a campo (`evidencias/barco-*.json`):

| Momento | `shipName` | `length` | `startX` | `startY` | `isHorizontal` |
|---|---|---|---|---|---|
| Antes | Patrulla | 2 | 0 | 0 | true |
| Tras `PUT` del dueño (200) | Destructor | 3 | 2 | 2 | false |
| Tras `PATCH` del dueño (200) | Destructor | 3 | 2 | 3 | false |
| Tras `PUT` del rival (403) | Destructor | 3 | 2 | 3 | false |
| Tras `PATCH` del rival (403) | Destructor | 3 | 2 | 3 | false |

El cuerpo del rechazo del rival (`evidencias/rival-put-403.json` y `rival-patch-403.json`) es:

```json
{"error":"FORBIDDEN","message":"Only the board owner can edit this ship","timestamp":"..."}
```

Controles adicionales que separan autenticación, autorización y estado:

| Petición | Actor | HTTP | Mensaje / observación |
|---|---|---|---|
| `PUT .../ships/1` | sin token | **401** | Cuerpo vacío y cabecera `WWW-Authenticate: Bearer` |
| `PUT .../ships/1` | cuenta ajena autenticada | **403** | `Only the board owner can edit this ship` |
| `DELETE /api/games/1` | sin token | **401** | Ruta protegida |
| `DELETE /api/games/1` | token `PLAYER` | **403** | Regla de rol de la ruta (`ADMIN`) |
| `GET /api/users` | token `PLAYER` | **403** | Regla de rol de la ruta (`ADMIN`) |
| `PUT .../ships/1` tras confirmar flota | dueño | **409** | `Confirmed fleet cannot be changed` |
| `PUT .../ships/1` tras la victoria | dueño | **409** | `Confirmed fleet cannot be changed` |
| `POST /api/games/1/attacks` fuera de turno | rival | **409** | `It is not your turn` |

La tabla completa de peticiones y estados está en `evidencias/estados-http.tsv`.

## 3. Recorrido completo de la partida

Ambos jugadores confirman su flota con `POST /api/games/1/ready`. Basta una flota no vacía de barcos válidos: no hay composición fija.

| Paso | Petición | HTTP | `status` | `turnBoardId` | `winnerBoardId` |
|---|---|---|---|---|---|
| Confirma `jugador1` | `ready` | 200 | PENDING | null | null |
| Confirma `jugador2` | `ready` | 200 | IN_PROGRESS | **1** (= `creatorBoardId`) | null |
| `jugador2` ataca fuera de turno | `attacks (2,3)` | 409 | IN_PROGRESS | 1 | null |
| `jugador1` ataca (0,0) | `attacks` | 201 | IN_PROGRESS | **2** | null |
| `jugador2` ataca (2,3) | `attacks` | 201 | IN_PROGRESS | **1** | null |
| `jugador1` ataca (1,0) | `attacks` | 201 | **WON** | null | **1** |

- El creador empieza: al confirmar el segundo jugador, `turnBoardId` pasa a ser `creatorBoardId` (`GameService.ready`, líneas 121-125).
- Cada ataque válido pasa el turno al rival (`GameService.attack`, líneas 340-347), salvo el que hunde el último barco y termina la partida.
- El ataque `(1,0)` de `jugador1` hunde el único barco de `jugador2` y da la victoria al tablero `1` (`jugador1`). El ataque fuera de turno no se registró: al final hay exactamente tres ataques.

### Qué ve cada uno al finalizar

| Consulta | HTTP | `ships` | `attacks` | `ownBoardId` | Otros ids |
|---|---|---|---|---|---|
| Sin token | 200 | `[]` | `[]` | null | creator 1, turn null, winner 1 |
| `jugador1` | 200 | `[Destructor 3 (2,3) vertical]` | 3 | 1 | creator 1, turn null, winner 1 |
| `jugador2` | 200 | `[Patrulla 2 (0,0) horizontal, hundido]` | 3 | 2 | creator 1, turn null, winner 1 |
| Cuenta ajena autenticada | 200 | `[]` | `[]` | null | creator 1, turn null, winner 1 |

- El anónimo y la cuenta ajena reciben la partida (estado, ids, tamaño) pero **ni flotas ni ataques**.
- Cada jugador recibe **solo su propia flota** y **todos los resultados de ataque** (coordenada, impacto y `targetBoardId`), incluso después de `WON`. La flota rival nunca se envía como objeto.
- Los identificadores de tablero creador, turno y ganador son públicos y no contienen posiciones de barcos.

## 4. Análisis

### 4.1 ¿Dónde se determina si una ruta exige autenticación y dónde se exige un rol? ¿Por qué una cuenta autenticada no demuestra ser dueño de un barco?

**Autenticación de ruta:** en `config/ApiSecurityConfiguration.java`, método `apiFilterChain` (79-108), dentro de `authorizeHttpRequests` (91-103). Se permiten sin token `POST /auth/login` y `/auth/register` (92) y los `GET` de `/api/games` y `/api/games/**` (93); todo lo demás cae en `.anyRequest().authenticated()` (103). Es decir, la autenticación es la regla por defecto y lo público es la excepción explícita.

**Rol:** en el mismo bloque, con `.requestMatchers(...).hasRole("ADMIN")` para `GET/POST /api/users`, `DELETE /api/users/{id}` y `DELETE /api/games/{id}` (94-98). Los roles se cargan del catálogo persistido en cada petición en `JwtAuthFilter.doFilterInternal` (54-70) y se convierten en autoridades `ROLE_*` (68-71); el token solo demuestra la identidad.

**Por qué autenticado no es dueño:** el filtro JWT establece *quién* llama, no *qué recurso* puede modificar. La pertenencia del barco se comprueba en `service/GameService.java`, método `ensureShipOwner` (550-557): compara el usuario autenticado (`currentUsername()`, 129-136) con `ship.getBoard().getPlayer().getUsername()`. La guía lo resume igual: el filtro autentica la petición, pero no decide si el barco concreto pertenece al solicitante (`docs/guia-tableros-y-privacidad.md`, 112-115).

**Evidencia:** `DELETE /api/games/1` y `GET /api/users` con token `PLAYER` dan `403` (regla de rol), mientras que `PUT` del barco con token de rival o de cuenta ajena da `403` con el mensaje del servicio (regla de propiedad). Un mismo código HTTP puede venir de dos capas distintas.

### 4.2 Seguir `PUT` y `PATCH` desde el controlador hasta el servicio. ¿Cómo se relacionan barco, tablero y jugador? ¿Qué comprobación impide editar el barco ajeno y qué ocurre si no hay propietario?

**Controlador:** `web/GameController.java`, `replaceShip` (89-94) y `patchShip` (96-101). No hacen comprobaciones de propiedad: delegan en `service.replaceShip(...)` y `service.patchShip(...)`.

**Servicio:** `GameService.replaceShip` (223-240):

1. `findGameForUpdate(gameId)` (515-518) bloquea la fila de la partida (`GameRepository.findForUpdate`, 19-21) para serializar cambios.
2. `ensureSupportedGame(game)` (527-533).
3. `findShip(gameId, shipId)` (541-548): `404` si no existe o si el barco pertenece a otra partida.
4. `ensureShipOwner(ship)` (550-557).
5. `ensureShipEditable(game, ship.getBoard())` (559-568).
6. `validateShipConfiguration(...)` (416-454).
7. Aplica los campos y guarda (233-239), devolviendo `toResponse(game)`.

`GameService.patchShip` (242-299) repite los mismos pasos y limita los campos editables (`shipName`, `length`, `startX`, `startY`, `isHorizontal`, 260-286); un campo desconocido da `400`.

**Relación entre entidades:** `Ship.board` es obligatorio (`domain/Ship.java`, 23-25) y `Ship.game` también (16-18); `Board.game` (17-19) y `Board.player` (21-24; columna `player_id` anulable de la migración V10). Así, `Ship → Board → AppUser`: el dueño del barco es el dueño de su tablero. La restricción de BD `fk_ship_board_game` (V9, 30-32) impide que un barco apunte a un tablero de otra partida.

**Qué impide editar el barco ajeno:** `ensureShipOwner` (550-557). Lanza `AccessDeniedException` si no hay usuario, si el tablero no tiene dueño o si el nombre no coincide, y `GlobalExceptionHandler.forbidden` (28-32) lo traduce a `403 FORBIDDEN`.

**Si no hay propietario:** `owner == null` también lanza `AccessDeniedException` (`403`). Es el caso de los tableros heredados anteriores a V10, con `player_id` a `NULL`: tampoco admiten ediciones ni nuevos jugadores (el `join` devuelve `409` en `joinGame`, 92-95).

### 4.3 ¿Qué comprobaciones, distintas de la propiedad, impiden editar una flota? ¿Por qué debe hacerse el contraste del apartado 2 antes de confirmarla?

- `ensureSupportedGame` (527-533): una partida con dueño pero sin tablero creador (anterior a V11) no se puede continuar (`409`).
- `ensureShipEditable` (559-568) → `ensureFleetEditable` (535-539): si el tablero está `ready` o la partida no está en `PENDING`, `409 "Confirmed fleet cannot be changed"`; si la partida está `WON` o `CANCELLED`, `409`; si ya existe algún ataque, `409 "Cannot edit ships after the first attack"`.
- `validateShipConfiguration` (416-454): nombre no vacío, longitud positiva, coordenadas dentro del tablero, encaje en el tablero, nombre único por tablero y no solapamiento (`400`, mapeado por `GlobalExceptionHandler.badRequest`, 24-27).
- `findShip` (541-548): barco inexistente o de otra partida (`404`).

**Por qué contrastar la propiedad antes de confirmar:** al confirmar, la flota queda congelada y el dueño también recibe `409`; el estado se superpone y enmascara el resultado de la comprobación de propiedad. Antes de confirmar (y antes del primer ataque), dueño y rival solo se diferencian por el dueño del tablero: el dueño obtiene `200` y el rival `403`. La evidencia lo muestra: `PUT` del dueño antes de confirmar = `200`; el mismo `PUT` después de confirmar = `409`; `PUT` del rival antes de confirmar = `403`.

### 4.4 ¿Cómo se decide qué flota aparece en las lecturas? ¿Es suficiente una respuesta vacía para demostrar que no hubo modificación? Explica la excepción de los tableros heredados sin dueño.

**Decisión en `GameService.toResponse` (460-500):**

1. Identifica al solicitante (`currentUsername()`, 461) y carga los tableros (462).
2. `playerGame` es verdadero si **al menos un** tablero tiene dueño (466).
3. Si el solicitante está autenticado, busca **su** tablero por id de jugador (467-475).
4. Si `playerGame` y no hay tablero propio (anónimo, no participante o cuenta ajena), devuelve la partida con `ships` y `attacks` vacíos (477-482).
5. Si no, filtra los barcos al tablero del solicitante (485-490) y añade todos los ataques (492-495), porque son resultados del juego y no objetos de la flota rival.

**¿Basta una respuesta vacía?** No. `[]` es una proyección según quién pregunta, no una prueba de ausencia. En la evidencia final, la respuesta anónima y la de la cuenta ajena tienen `ships: []` mientras la del dueño muestra que el barco existe con sus campos. La respuesta del rival tampoco incluye la flota del dueño. Para demostrar que no hubo modificación hay que leer como propietario (o consultar la base de datos), que es precisamente lo que se hizo en el apartado 2.

**Excepción heredada:** los tableros creados por V9 no tienen propietario (V9, 11-12) y V10 añadió `player_id` anulable (V10, 1; `Board.java`, 21-24). Si **ningún** tablero tiene dueño, `playerGame` es `false` y se conserva la respuesta anónima completa del modelo anterior (487-488; README 52-56; guía 105-110). No se crean partidas así por HTTP y no se puede entrar en ellas (`joinGame`, 92-95 → `409`). Es distinto de nuestra partida: sus dos tableros tienen dueño, por lo que se aplica la proyección y nunca se devuelve la flota completa a un anónimo.

### 4.5 Distinguir un rechazo por falta de autenticación, por autorización y por una regla de estado

| Causa | Código | Dónde nace | Evidencia |
|---|---|---|---|
| Sin autenticación | **401** | `ApiSecurityConfiguration` (ruta protegida + `BearerTokenAuthenticationEntryPoint`, 82, 104-105); token inválido en `JwtAuthFilter` (44-53) | `PUT` sin token: 401, cuerpo vacío, `WWW-Authenticate: Bearer` |
| Sin rol | **403** | Regla `hasRole("ADMIN")` de la ruta (`ApiSecurityConfiguration`, 94-98) | `DELETE /api/games/1` y `GET /api/users` con `PLAYER`: 403 |
| Autenticado pero no dueño | **403** | `GameService.ensureShipOwner` (550-557) → `AccessDeniedException` → `GlobalExceptionHandler` (28-32) | `PUT/PATCH` del rival o de la cuenta ajena: 403 `FORBIDDEN` |
| Estado de la partida o de la flota | **409** | `IllegalStateException` → `GlobalExceptionHandler` (33-36) | Flota confirmada, ataque ya existente, fuera de turno |

No hay que deducir la causa solo del número: un `403` puede venir del rol de la ruta o de la propiedad del recurso, y un `409` puede ser flota confirmada, partida terminada, turno incorrecto o partida llena. El mensaje y la capa que lo genera (filtro de seguridad frente a servicio) permiten atribuirlo. El `400` queda para validación y el `404` para partida o barco inexistente.

## 5. Pruebas automatizadas

Se ejecutaron las pruebas citadas por la guía:

```sh
./mvnw -Dtest=ShipUpdateHttpTest,GamePrivacyHttpTest,MultiplayerClosureHttpTest test
```

Resultado (`evidencias/pruebas-automatizadas.txt`): **10 pruebas, 0 fallos, 0 errores, `BUILD SUCCESS`**.

- `ShipUpdateHttpTest` (5): incluye `putAndPatchThroughHttp`, `nonOwnersCannotUpdateShip` (rival y cuenta ajena reciben 403 y el barco persistido no cambia), `legacyBoardRejectsUpdatesAndJoining` y `editAfterAttackReturns409ThroughHttp`.
- `GamePrivacyHttpTest` (4): anónimo, listado, no participante y participante.
- `MultiplayerClosureHttpTest` (1): partida completa con confirmación, turnos, victoria y privacidad de flotas durante todo el recorrido.

## 6. Limitaciones y observaciones

- La API se ejecutó en el puerto 8082 porque el 8080 estaba ocupado; no afecta al comportamiento observado.
- La excepción de los tableros heredados sin dueño **no se reprodujo por HTTP**: no se pueden crear por la API y requieren datos anteriores a V10. Se apoya en el código, las migraciones y la prueba automatizada `legacyBoardRejectsUpdatesAndJoining`.
- El comportamiento con rol `ADMIN` se verificó a nivel de ruta (`403` con `PLAYER`, `401` sin token), pero no se ejecutó la operación `204` con una cuenta administradora, porque requiere el perfil `dev` y credenciales de administrador configurables.
- H2 en memoria: los datos se pierden al detener la aplicación; todas las evidencias se capturaron durante la misma ejecución.

## Anexo: evidencias incluidas

- `evidencias/estados-http.tsv` — todas las peticiones del recorrido con su estado HTTP.
- `evidencias/barco-antes.json`, `barco-tras-put-dueno.json`, `barco-tras-patch-dueno.json`, `barco-tras-put-rival.json`, `barco-tras-patch-rival.json` — lecturas del dueño antes y después de cada cambio.
- `evidencias/rival-put-403.json`, `rival-patch-403.json`, `player-borrar-partida-403.json`, `player-listar-usuarios-403.json` — cuerpos de los rechazos.
- `evidencias/detalle-final-anonimo.json`, `detalle-final-jugador1.json`, `detalle-final-jugador2.json`, `detalle-final-cuenta-ajena.json`, `detalle-final-jugador2-tras-won.json` — comparación de privacidad al finalizar.
- `evidencias/pruebas-automatizadas.txt` — resultado de la suite citada.
