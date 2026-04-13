==================================================
1. CONTEXTO GENERAL
==================================================

Dentro de AndeSpace, para este archivo nos enfocaremos en dos módulos:

- Authentication:
  - Sign in
  - Login
  - Persistencia de sesión

- Schedule:
  - El usuario puede subir/importar su horario de 3 formas diferentes
  - A partir del horario, la app detecta espacios libres
  - El horario se usa para features inteligentes como filter by schedule y recomendaciones de salones


==================================================
2. DECISIÓN CLAVE PARA SCHEDULE
==================================================

El horario del usuario será tratado como un dato principalmente local, con sincronización posterior cuando sea necesaria.

Eso significa:

- El horario se guarda localmente en el dispositivo.
- La app puede seguir usando ese horario aunque no haya internet.
- Si hay cambios que también deban reflejarse en backend, esos cambios se manejan mediante sincronización posterior.
- Esto permite que schedule siga siendo útil incluso con conectividad eventual o inestable.


==================================================
3. EVENTUAL CONNECTIVITY STRATEGY
==================================================

3.1. Schedule

Estrategia general:
El usuario debe poder seguir consultando y usando su horario incluso cuando no haya internet.

Comportamiento acordado:

- Si el usuario ya tiene un schedule cargado:
  - la app debe permitir ver el horario localmente;
  - la app debe permitir usar los free gaps calculados a partir de ese horario;
  - la app debe seguir habilitando las features que dependan solo del horario local.

- Si el usuario realiza acciones sobre el horario sin conexión, por ejemplo:
  - importar/subir horario,
  - actualizar/reemplazar horario,
  - eliminar horario,
  entonces la acción no se pierde.

- En esos casos:
  - el cambio se guarda localmente;
  - si requiere sincronización con backend, se marca como acción pendiente;
  - cuando vuelva la conexión, la app intentará sincronizar esa acción.

- La app siempre debe informar al usuario lo que está pasando, por ejemplo:
  - “Horario guardado localmente. Se sincronizará cuando haya conexión.”
  - “No hay internet. Estás viendo la versión local del horario.”
  - “No pudimos sincronizar el cambio. Inténtalo de nuevo.”

Punto importante:
No se debe perder ninguna acción importante del usuario por falta de internet.


3.2. Filter by schedule / recomendaciones inteligentes

Estrategia general:
Si no hay internet, la app no puede asegurar una recomendación en tiempo real, pero sí puede seguir siendo útil mostrando el último resultado disponible.

Comportamiento acordado:

- La app guarda en caché el último resultado de:
  - filter by schedule,
  - recomendaciones basadas en horario,
  - resultados inteligentes relacionados con el schedule.

- Si el usuario no tiene conexión:
  - se muestra el último resultado cacheado;
  - la app debe indicar claramente que ese resultado no es en tiempo real;
  - la app debe mostrar el timestamp de la última actualización.

Ejemplo de mensaje:
- “Mostrando la última recomendación disponible.”
- “Última actualización: hace 15 min.”
- “La disponibilidad puede haber cambiado.”

Punto importante:
Nunca presentar el resultado offline como si fuera información actual y verificada en tiempo real.


3.3. Authentication

Estrategia general:
El login inicial requiere conexión, pero una sesión ya validada debe persistir aunque la app se cierre.

Comportamiento acordado:

- Si el usuario ya inició sesión previamente y la sesión sigue siendo válida:
  - la sesión persiste localmente;
  - el usuario puede volver a entrar a la app sin hacer login otra vez;
  - esto debe funcionar incluso si la app se cerró por completo.

- Si el usuario nunca ha iniciado sesión y no tiene internet:
  - no puede autenticarse;
  - la app debe informarle que necesita conexión para iniciar sesión.

- Si la sesión expiró y no hay internet:
  - no se puede renovar la sesión;
  - la app debe informarlo claramente.

Importante:
No presentar autenticación offline si nunca hubo una validación previa contra el servidor.


==================================================
4. LOCAL STORAGE STRATEGY
==================================================

4.1. Schedule

Se guardará localmente información del horario del usuario para soportar uso offline y acelerar la experiencia.

Datos a persistir localmente:

- horario normalizado del usuario;
- metadata mínima del horario;
- free gaps detectados o información suficiente para recalcularlos;
- fecha de última actualización;
- fuente de importación, si aplica.

Objetivo:
Que el horario y sus datos derivados más importantes sigan disponibles incluso sin conexión.


4.2. Authentication

Se guardará localmente la sesión autenticada del usuario para permitir persistencia de sesión.

Datos a persistir localmente:

- información necesaria para restaurar la sesión;
- identificadores o tokens/sesión según la implementación segura definida por el proyecto.

Objetivo:
Que el usuario no tenga que autenticarse otra vez cada vez que abre la app, siempre que su sesión siga siendo válida.


==================================================
5. CACHING STRATEGY
==================================================

La caché se usará principalmente para resultados temporales o derivados, no para confundirla con persistencia principal.

Se guardará en caché:

- último resultado de filter by schedule;
- últimas recomendaciones generadas desde el horario;
- timestamp de última actualización asociado a esos resultados.

Objetivo:
Permitir una experiencia degradada pero útil cuando no haya internet o la conectividad sea débil.

Regla importante:
El cache sirve como fallback, no como garantía de disponibilidad actual.


==================================================
6. PENDING ACTIONS / SINCRONIZACIÓN DIFERIDA
==================================================

Para schedule, cuando una acción ocurra sin internet y deba reflejarse también en backend, se manejará con una cola o registro de acciones pendientes.

Ejemplos de acciones pendientes:

- importar horario;
- actualizar/reemplazar horario;
- eliminar horario.

Comportamiento esperado:

- la acción se registra localmente;
- se marca con estado pendiente;
- cuando vuelva la conexión, la app intenta sincronizarla;
- si la sincronización falla, la app debe reflejar ese estado.

Estados recomendados:

- pending
- synced
- failed

Objetivo:
Evitar pérdida de acciones del usuario y permitir eventual consistency sin bloquear la app.


==================================================
7. MULTI-THREADING / CONCURRENCY STRATEGY
==================================================

La estrategia principal de concurrencia del sprint se implementará en el módulo de schedule.

Decisión:
La importación y procesamiento del horario se hará de forma asíncrona para evitar bloquear la interfaz.

Esto incluye, según el flujo final implementado:

- lectura del input del horario;
- parseo o transformación del archivo/fuente;
- normalización de clases;
- cálculo inicial de free gaps;
- actualización del estado cuando termina el proceso.

Justificación:
Estas operaciones pueden tardar y no deben congelar la UI. La app debe seguir respondiendo mientras el horario se procesa.

Comportamiento esperado:

- el usuario inicia la carga/importación del horario;
- la app muestra retroalimentación visual;
- el trabajo se hace de manera asíncrona;
- cuando termina, se actualiza el estado de la pantalla.

Complemento opcional:
La sincronización de acciones pendientes del horario también puede ejecutarse de forma asíncrona cuando vuelva la conexión, para no bloquear la experiencia del usuario.

Resumen de concurrencia:
La estrategia oficial que vamos a defender es el procesamiento asíncrono del schedule importado.

