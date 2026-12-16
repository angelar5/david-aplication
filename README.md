PrestaAula — Sistema Móvil de Gestión de Préstamos CRA
Colegio Marcela Paz • Asignatura: DSY1105 Desarrollo de Aplicaciones Móviles (Duoc UC)
Examen Transversal (ET) — App Móvil Kotlin/Compose, Microservicios Spring Boot, API EduForal v2, Pruebas con MockWebServer y Cobertura ≥ 80%

1. Nombre del Proyecto
PrestaAula — Sistema Móvil de Gestión de Inventario, Reservas, Préstamos y Devoluciones del Centro de Recursos para el Aprendizaje (CRA) del Colegio Marcela Paz.

2. Integrantes y Repositorio
Integrante(s):
Ángel Pérez
Equipo: Equipo PrestaAula (DSY1105)
Repositorio GitHub: https://github.com/angelar5/david-aplication.git
Planificación Trello: docs/TAREAS.md

3. Funcionalidades Implementadas
Aplicación Móvil Android (Kotlin + Jetpack Compose + Material 3)
Autenticación, Recuperación de Clave y Roles: Inicio de sesión, registro con validación de RUT chileno (algoritmo Módulo 11), correo institucional @marcelapaz.cl, recuperación de contraseña validando correo + RUT registrado, contraseñas hasheadas y sesión persistente con DataStore Preferences para 4 perfiles (DOCENTE, ENCARGADO_CRA, UTP, ADMIN_FINANZAS). Seeding determinístico con Mutex en el primer inicio con datos locales vacíos.
Identidad de Docente Protegida: Cada reserva y préstamo se registra con el userId real de la sesión autenticada (rechazando identidades inválidas <= 0 y sin usar usuario 1 por defecto). Incluye acceso rápido a dos cuentas docentes de prueba (Carlos Gómez y María Rodríguez) para comparar préstamos y reservas de forma independiente.
Gestión de Inventario CRA (CRUD Completo en Tiempo Real): Listado con búsqueda y filtros por tipo y estado, ficha de detalle con último docente responsable e historial completo, creación, edición y eliminación de equipos sincronizada en tiempo real con ms-equipos y Room (upsert idempotente por codigoInterno que no duplica equipos ni borra reservas locales).
Consulta de Disponibilidad y Reservas Protegidas ante Caídas: Reglas de negocio completas (sin doble reserva en el mismo bloque/fecha, límite de 2 reservas activas por docente en el mismo bloque, plazo máximo de 14 días, vencimiento automático de reservas no retiradas). Si el microservicio ms-prestamos está caído, el catálogo sigue visible pero la app no confirma localmente una reserva que el servidor no guardó.
Consumo de APIs Externas vía Retrofit (solo lectura, sin interferir con datos locales ni microservicios):
Catálogo Ampliado EduForal v2 (GET https://eduforal.com/api/practica/v2/equipos): 24 equipos del CRA en 7 categorías con foto (Coil con respaldo visual ante fallo de carga), código, categoría, descripción, ubicación nullable ("Ubicación sin informar"), filtros por categoría, texto q y toggle "Solo disponibles", vista de detalle que conserva filtros/reservas y distinción explícita entre estados Cargando, Con datos, Sin resultados (equipos: []) y Error de conexión con Reintentar (sin perder los filtros).
Nager.Date Public Holidays API (Chile): Muestra próximos feriados oficiales de Chile en DocenteHomeScreen y advierte si la fecha seleccionada en ReservaFormScreen corresponde a un feriado.
Recursos Nativos y Reportes: Escaneo QR en tiempo real con CameraX + ML Kit, generación offline de QR con ZXing, captura fotográfica de evidencia con FileProvider (obligatoria si el equipo vuelve DANADO) y paso automático a EN_MANTENCION, notificaciones locales con WorkManager y gráficos en Compose Canvas para UTP/Finanzas.

4. Endpoints Utilizados
A. Microservicio ms-equipos (http://localhost:8081 / Emulador: http://10.0.2.2:8081)
Método	Endpoint	Descripción
GET	/api/equipos/health	Verifica estado del microservicio y total de equipos en BD H2.
GET	/api/equipos	Lista equipos con filtros opcionales ?query=&tipo=&estado=.
GET	/api/equipos/{id}	Obtiene un equipo por ID.
GET	/api/equipos/codigo/{codigo}	Busca un equipo por código interno (ej. NB-001).

5. Pasos para Ejecutar el Proyecto
Requisitos Previos
JDK 17 o JDK 21 (nota: Gradle 8.7 soporta hasta JDK 21; si Android Studio incluye JBR 25, seleccione JDK 21 en Settings → Build Tools → Gradle → Gradle JDK).
Android Studio con Android SDK Platform 34 y Build-Tools 34.0.0.
Emulador Android (API 26+) o dispositivo físico.
Paso 1: Levantar los Microservicios Spring Boot (backend/)
cd backend
# Windows PowerShell (levanta ambos servicios en ventanas separadas):
.\start-microservices.ps1

# O manualmente en dos terminales:
.\gradlew.bat :ms-equipos:bootRun      # Puerto 8081
.\gradlew.bat :ms-prestamos:bootRun    # Puerto 8082
Para ejecutar las pruebas de integración Spring Boot + H2 de ambos microservicios:

cd backend
.\gradlew.bat test
Paso 2: Ejecutar la App Android en Android Studio
Abrir la carpeta raíz del proyecto en Android Studio.
Verificar en File → Settings → Build, Execution, Deployment → Build Tools → Gradle que Gradle JDK apunte a JDK 17 o JDK 21.
Esperar la sincronización de Gradle y presionar Run 'app' (Shift + F10) en un emulador (conectado automáticamente a 10.0.2.2:8081 y 10.0.2.2:8082).
Paso 3: Usuarios de Prueba para Defensa
Rol	Email Institucional	Contraseña	Nombre Completo	RUT
DOCENTE 1	carlos.gomez@marcelapaz.cl	Docente2026!	Carlos Gómez Silva	14.567.890-2
DOCENTE 2	maria.rodriguez@marcelapaz.cl	Docente2026!	María Rodríguez Pinto	16.234.567-8
ENCARGADO_CRA	marcela.valenzuela@marcelapaz.cl	Cra2026!Paz	Marcela Valenzuela T.	13.987.654-K
UTP	patricia.lagos@marcelapaz.cl	Utp2026!Paz	Patricia Lagos Fuente	11.456.789-5
ADMIN_FINANZAS	roberto.munoz@marcelapaz.cl	Finanzas2026!	Roberto Muñoz Castro	12.345.678-5
Paso 4: Pruebas Unitarias, MockWebServer y Cobertura JaCoCo (≥ 80%)
Las pruebas unitarias están implementadas con JUnit 4 + MockK + OkHttp MockWebServer + kotlinx-coroutines-test:

.\gradlew.bat jacocoTestReport
Pruebas ejecutadas: 71 pruebas unitarias Android (0 fallos) + 5 pruebas de integración Spring Boot (0 fallos).
Reporte HTML generado: app/build/reports/jacoco/jacocoTestReport/html/index.html
Evidencia consolidada: docs/evidencia-pruebas-et.md
Cobertura alcanzada sobre la lógica de negocio: 90,80% en líneas (1816 / 2000) y 84,50% en instrucciones (14135 / 16728), superando el mínimo exigido del 80%.
6. Seguridad y Firma del APK
Las contraseñas de firma y archivos de llaves privadas (keystore/*.jks, keystore/keystore.properties) se mantienen fuera del paquete ZIP de entrega y se leen mediante propiedades locales o variables de entorno (PRESTAAULA_STORE_PASSWORD, PRESTAAULA_KEY_ALIAS, PRESTAAULA_KEY_PASSWORD) en app/build.gradle.kts.
Checklist Examen Transversal (DSY1105)
 Aplicación: Ingreso, registro con RUT Módulo 11, recuperación de clave, perfil, navegación y validaciones en tiempo real.
 Permisos y Recursos Nativos: 4 perfiles diferenciados (DOCENTE, ENCARGADO_CRA, UTP, ADMIN_FINANZAS), CameraX/QR + evidencia fotográfica y notificaciones con WorkManager.
 Datos y API REST: Room + DataStore local, CRUD completo con microservicios propios (ms-equipos y ms-prestamos) y consumo de API externa EduForal v2 + Nager.Date.
 Resiliencia y Pruebas: Pruebas con MockWebServer (ruta, filtros, CRA-008, equipos: [] vs. error de red, caída de ms-prestamos sin confirmar reserva no guardada, sincronización idempotente sin duplicados) y cobertura JaCoCo de 90,80% en líneas.
 Documentación y Entrega: README.md actualizado, evidencia de pruebas en docs/evidencia-pruebas-et.md y ZIP limpio sin credenciales privadas.
POST	/api/equipos	Crea un nuevo equipo validando código único.
PUT	/api/equipos/{id}	Actualiza los datos completos de un equipo.
PATCH	/api/equipos/{id}/estado	Cambia el estado (DISPONIBLE, PRESTADO, EN_MANTENCION, DE_BAJA).
DELETE	/api/equipos/{id}	Elimina un equipo del inventario.
B. Microservicio ms-prestamos (http://localhost:8082 / Emulador: http://10.0.2.2:8082)
Método	Endpoint	Descripción
GET	/api/prestamos/health	Verifica estado del microservicio y conteo de reservas/préstamos.
GET	/api/reservas	Lista reservas (?docenteId=&fecha=).
GET	/api/reservas/{id}	Obtiene detalle de una reserva.
POST	/api/reservas	Crea reserva validando choque de bloque y límite de 2 por docente.
PUT	/api/reservas/{id}	Actualiza una reserva existente.
PATCH	/api/reservas/{id}/cancelar	Cancela una reserva activa.
DELETE	/api/reservas/{id}	Elimina una reserva.
GET	/api/prestamos	Lista préstamos (?activos=true&equipoId=&docenteId=).
POST	/api/prestamos	Registra entrega/préstamo y marca la reserva asociada como RETIRADA.
PUT	/api/prestamos/{id}/devolucion	Registra devolución y valida observación obligatoria ante daños.
DELETE	/api/prestamos/{id}	Elimina un registro de préstamo.
C. APIs Externas Públicas (consumidas vía Retrofit)
Servicio	Método	Endpoint	Uso en la Interfaz
EduForal Catálogo v2	GET	https://eduforal.com/api/practica/v2/equipos?categoria={cat}&disponible={bool}&q={texto}	Explora 24 equipos del CRA en 7 categorías con foto, ubicación y detalle en DisponibilidadScreen (solo lectura).
Nager.Date Public Holidays	GET	https://date.nager.at/api/v3/PublicHolidays/{year}/CL	Muestra próximos feriados oficiales de Chile en DocenteHomeScreen y advierte si una fecha seleccionada en ReservaFormScreen es feriado.

5. Pasos para Ejecutar el Proyecto
Requisitos Previos
JDK 17 o JDK 21 (nota: Gradle 8.7 soporta hasta JDK 21; si Android Studio incluye JBR 25, seleccione JDK 21 en Settings → Build Tools → Gradle → Gradle JDK).
Android Studio con Android SDK Platform 34 y Build-Tools 34.0.0.
Emulador Android (API 26+) o dispositivo físico.
Paso 1: Levantar los Microservicios Spring Boot (backend/)
cd backend
# Windows PowerShell (levanta ambos servicios en ventanas separadas):
.\start-microservices.ps1

# O manualmente en dos terminales:
.\gradlew.bat :ms-equipos:bootRun      # Puerto 8081
.\gradlew.bat :ms-prestamos:bootRun    # Puerto 8082
Para ejecutar las pruebas de integración Spring Boot + H2 de ambos microservicios:

cd backend
.\gradlew.bat test
Paso 2: Ejecutar la App Android en Android Studio
Abrir la carpeta raíz del proyecto en Android Studio.
Verificar en File → Settings → Build, Execution, Deployment → Build Tools → Gradle que Gradle JDK apunte a JDK 17 o JDK 21.
Esperar la sincronización de Gradle y presionar Run 'app' (Shift + F10) en un emulador (conectado automáticamente a 10.0.2.2:8081 y 10.0.2.2:8082).
Paso 3: Usuarios de Prueba para Defensa
Rol	Email Institucional	Contraseña	Nombre Completo	RUT
DOCENTE 1	carlos.gomez@marcelapaz.cl	Docente2026!	Carlos Gómez Silva	14.567.890-2
DOCENTE 2	maria.rodriguez@marcelapaz.cl	Docente2026!	María Rodríguez Pinto	16.234.567-8
ENCARGADO_CRA	marcela.valenzuela@marcelapaz.cl	Cra2026!Paz	Marcela Valenzuela T.	13.987.654-K
UTP	patricia.lagos@marcelapaz.cl	Utp2026!Paz	Patricia Lagos Fuente	11.456.789-5
ADMIN_FINANZAS	roberto.munoz@marcelapaz.cl	Finanzas2026!	Roberto Muñoz Castro	12.345.678-5
Paso 4: Pruebas Unitarias, MockWebServer y Cobertura JaCoCo (≥ 80%)
Las pruebas unitarias están implementadas con JUnit 4 + MockK + OkHttp MockWebServer + kotlinx-coroutines-test:

.\gradlew.bat jacocoTestReport
Pruebas ejecutadas: 71 pruebas unitarias Android (0 fallos) + 5 pruebas de integración Spring Boot (0 fallos).
Reporte HTML generado: app/build/reports/jacoco/jacocoTestReport/html/index.html
Evidencia consolidada: docs/evidencia-pruebas-et.md
Cobertura alcanzada sobre la lógica de negocio: 90,80% en líneas (1816 / 2000) y 84,50% en instrucciones (14135 / 16728), superando el mínimo exigido del 80%.
6. Seguridad y Firma del APK
Las contraseñas de firma y archivos de llaves privadas (keystore/*.jks, keystore/keystore.properties) se mantienen fuera del paquete ZIP de entrega y se leen mediante propiedades locales o variables de entorno (PRESTAAULA_STORE_PASSWORD, PRESTAAULA_KEY_ALIAS, PRESTAAULA_KEY_PASSWORD) en app/build.gradle.kts.
Checklist Examen Transversal (DSY1105)
 Aplicación: Ingreso, registro con RUT Módulo 11, recuperación de clave, perfil, navegación y validaciones en tiempo real.
 Permisos y Recursos Nativos: 4 perfiles diferenciados (DOCENTE, ENCARGADO_CRA, UTP, ADMIN_FINANZAS), CameraX/QR + evidencia fotográfica y notificaciones con WorkManager.
 Datos y API REST: Room + DataStore local, CRUD completo con microservicios propios (ms-equipos y ms-prestamos) y consumo de API externa EduForal v2 + Nager.Date.
 Resiliencia y Pruebas: Pruebas con MockWebServer (ruta, filtros, CRA-008, equipos: [] vs. error de red, caída de ms-prestamos sin confirmar reserva no guardada, sincronización idempotente sin duplicados) y cobertura JaCoCo de 90,80% en líneas.
 Documentación y Entrega: README.md actualizado, evidencia de pruebas en docs/evidencia-pruebas-et.md y ZIP limpio sin credenciales privadas.
