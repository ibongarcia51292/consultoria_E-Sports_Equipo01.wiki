# Especificación de Requisitos de Software (ERS)

## 1. Introducción y Alcance del Sistema
El presente documento define la especificación funcional y no funcional para la plataforma de gestión deportiva y predicción analítica. El sistema permite la administración integral de torneos, etapas y resultados, así como la consulta de métricas e informes y la generación de predicciones mediante Inteligencia Artificial.

---

## 2. Definición de Actores

### Administrador
Perfil con privilegios elevados encargado de la gestión operativa del sistema. Sus responsabilidades incluyen:
* Mantenimiento de bases de datos (**CRUD de las tablas**).
* Gestión del ciclo de vida de la competición (**Cerrar etapas**).
* Planificación de partidos (**Generar calendarios**).
* Registro de marcadores (**Introducir resultados**).
* Control e inspección global (**Ver todos los informes**).

### Usuario
Perfil estándar autenticado. Sus responsabilidades incluyen:
* Consulta de resultados de partidos (**Consultar resultados**).
* Generación de predicciones analíticas (**consultar IA, equipo ganador**).
* Visualización de reportes de desempeño (**Visualizar informe resultados última jornada** y **Visualizar informe relacion equipos**).

---

## 3. Especificación de Casos de Uso

### CU-01: Iniciar sesión / Verificar usuario
* **Actor Principal:** Usuario / Administrador
* **Precondición:** El usuario debe disponer de credenciales válidas en la plataforma.
* **Flujo Principal:**
  1. El actor ingresa sus credenciales (usuario y contraseña).
  2. El sistema valida la información mediante el subproceso `Verificar usuario` (`<<Include>>`).
  3. El sistema concede el acceso según el rol correspondiente.
* **Postcondición:** El actor queda autenticado en el sistema.

### CU-02: Consultar IA, equipo ganador
* **Actor Principal:** Usuario
* **Precondición:** El usuario debe haber iniciado sesión (`<<Include>> Iniciar sesión`) y existir datos cargados.
* **Flujo Principal:**
  1. El usuario accede a la sección de análisis e IA.
  2. Selecciona los equipos o el partido a analizar.
  3. El sistema procesa los datos históricos y ejecuta el modelo predictivo.
  4. El sistema presenta el equipo estimado ganador y sus probabilidades.
* **Postcondición:** Se muestra la predicción del partido al usuario.

### CU-03: Generar calendarios
* **Actor Principal:** Administrador
* **Precondición:** El Administrador debe estar autenticado (`<<Include>> Iniciar sesión`) y existir datos de equipos configurados (`CRUD de las tablas`).
* **Flujo Principal:**
  1. El Administrador accede a la herramienta de gestión de calendarios.
  2. Define la etapa y ejecuta la generación automática de encuentros.
  3. El sistema distribuye fechas y cruces entre equipos.
  4. El Administrador confirma y guarda la programación.
* **Postcondición:** El calendario queda disponible para la competición.

### CU-04: Visualizar informe resultados última jornada
* **Actor Principal:** Usuario
* **Precondición:** El usuario está autenticado (`<<Include>> Iniciar sesión`) y los resultados han sido registrados por el Administrador.
* **Flujo Principal:**
  1. El usuario navega al menú de informes.
  2. Selecciona "Visualizar informe resultados última jornada".
  3. El sistema recopila los marcadores más recientes y presenta el reporte visual.
* **Postcondición:** El usuario visualiza la información consolidada de la última jornada.

---

## 4. Requisitos Funcionales (RF)

| ID | Nombre del Requisito | Descripción | Caso de Uso Asociado |

| **RF-01** | Autenticación | Permitir a usuarios y administradores acceder al sistema mediante credenciales. | Iniciar sesión |

| **RF-02** | Verificación de credenciales | Validar la identidad antes de permitir la navegación y uso de funciones. | Verificar usuario |

| **RF-03** | Mantenimiento de tablas | Permitir al Administrador realizar operaciones CRUD sobre entidades base. | CRUD de las tablas |

| **RF-04** | Cierre de etapas | Habilitar al Administrador para dar por finalizadas las distintas etapas del torneo. | Cerrar etapas |

| **RF-05** | Generación de calendarios | Permitir la creación y distribución automática del calendario de enfrentamientos. | Generar calendarios |

| **RF-06** | Registro de resultados | Permitir la carga e introducción de marcadores por parte del Administrador. | Introducir resultados |

| **RF-07** | Consulta de resultados | Permitir a los usuarios visualizar los marcadores finales de las partidas. | Consultar resultados |

| **RF-08** | Predicción por IA | Analizar datos históricos y predecir el equipo ganador mediante IA. | consultar IA, equipo ganador |

| **RF-09** | Informe última jornada | Generar y presentar el reporte detallado con los resultados de la jornada reciente. | Visualizar informe resultados última jornada |

| **RF-10** | Informe relación equipos | Mostrar análisis comparativos e historial de enfrentamientos entre equipos. | Visualizar informe relación equipos |

| **RF-11** | Visión general de informes | Permitir al Administrador el acceso total a todos los reportes del sistema. | Ver todos los informes |

---

## 5. Requisitos No Funcionales (RNF)

* **RNF-01 (Seguridad):** Las contraseñas deben estar cifradas y el token de sesión verificado en cada petición.
* **RNF-02 (Rendimiento):** El módulo de predicción por IA debe emitir respuestas en menos de 3 segundos.
* **RNF-03 (Integridad):** No se podrá cerrar una etapa si existen encuentros sin resultados cargados.
* **RNF-04 (Disponibilidad):** La plataforma mantendrá una disponibilidad del 99.5% durante los periodos de competición.