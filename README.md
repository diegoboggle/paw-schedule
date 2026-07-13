# 🐾 PawSchedule

> Aplicación móvil para la gestión de citas veterinarias, desarrollada en **Kotlin** y **Jetpack Compose** para Android.

---

## Índice

- [Descripción general](#descripción-general)
- [Funcionalidades](#funcionalidades)
- [Pila tecnológica](#pila-tecnológica)
- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Puesta en marcha](#puesta-en-marcha)
- [Integración con la API](#integración-con-la-api)
- [Pantallas](#pantallas)
- [Ejecución de pruebas](#ejecución-de-pruebas)
- [Autoría](#autoría)

---

## Descripción general

PawSchedule es una aplicación para Android concebida para ayudar a los propietarios de mascotas a gestionar sus citas veterinarias y mantener un perfil digital de cada animal. Permite registrar una cuenta, iniciar sesión, incorporar mascotas —con fotografía y ubicación domiciliaria mediante GPS—, programar citas y administrar toda esta información desde una interfaz clara e intuitiva.

---

## Funcionalidades

- 🔐 **Autenticación de usuarios**: registro e inicio de sesión seguros mediante un *backend* con API REST.
- 🐶 **Gestión de mascotas**: alta, consulta y eliminación de mascotas, con fotografía, raza (obtenida de API externas) y ubicación domiciliaria por GPS.
- 📅 **Programación de citas**: creación y administración de citas veterinarias, con selector de fecha, selector de hora y validación de los datos ingresados.
- 🗺️ **Geolocalización**: captura y almacenamiento de la ubicación domiciliaria de la mascota mediante el GPS del dispositivo.
- 🖼️ **Selector de fotografías**: incorporación de una imagen para cada mascota desde la galería del dispositivo.
- 📡 **Datos de razas en tiempo real**: obtención de razas caninas y felinas a través de [TheDogAPI](https://thedogapi.com) y [TheCatAPI](https://thecatapi.com).
- ✅ **Validación de formularios**: mensajes de error en línea, con visibilidad animada, en todos los formularios de la aplicación.
- 🎨 **Sistema de diseño propio**: paleta cromática coherente en tonos menta, naranja y lila.
- 🔘 **Animación de rebote en los botones**: retroalimentación visual mediante animación de resorte (*spring*) que mejora la experiencia de uso.

---

## Pila tecnológica

| Capa | Tecnología |
|---|---|
| Lenguaje | Kotlin |
| Interfaz de usuario | Jetpack Compose + Material 3 |
| Navegación | Navigation Compose |
| Gestión de estado | ViewModel + StateFlow |
| Comunicación en red | Retrofit 2 + OkHttp 3 |
| Análisis de JSON | Gson |
| Carga de imágenes | Coil |
| Geolocalización | Google Play Services Location |
| Animaciones | Compose Animation API |
| Pruebas | JUnit 4 |
| Sistema de compilación | Gradle (Kotlin DSL) |
| SDK mínimo | API 26 (Android 8.0) |
| SDK objetivo | API 34 (Android 14) |

---

## Arquitectura

PawSchedule sigue el patrón **MVVM** (*Model-View-ViewModel*), complementado con una **capa de repositorio** que actúa como fuente única de verdad para los datos.

```
Capa de interfaz (pantallas y funciones @Composable)
        ↓ observa StateFlow
Capa de ViewModel (lógica de negocio y validación)
        ↓ invoca
Capa de repositorio (coordinación de datos)
        ↓ invoca
Capa de red (servicios de API mediante Retrofit)
        ↓ HTTP
Backend remoto (API REST)
```

Los datos fluyen de manera **unidireccional**: la interfaz reacciona a los cambios de estado que exponen los ViewModel a través de `StateFlow`. Los repositorios emplean internamente `MutableStateFlow` y exponen `StateFlow` inmutables al resto de la aplicación.

---

## Estructura del proyecto

```
app/src/main/java/martinvergara_diegoboggle/pawschedule/
│
├── data/
│   ├── network/
│   │   ├── RetrofitClient.kt          # Configuración de OkHttp y Retrofit
│   │   ├── PawApiService.kt           # Endpoints de mascotas y citas
│   │   ├── AuthApiService.kt          # Endpoints de registro e inicio de sesión
│   │   ├── AuthModels.kt              # Clases de solicitud/respuesta para la autenticación
│   │   └── BreedApiService.kt         # API externas de razas caninas y felinas
│   └── repository/
│       ├── PetRepository.kt           # Fuente de datos de mascotas (StateFlow y llamadas a la API)
│       ├── AppointmentRepository.kt   # Fuente de datos de citas
│       └── UserRepository.kt          # Estado local del usuario
│
├── model/
│   ├── Pet.kt                         # Clase de datos de la mascota
│   ├── Appointment.kt                 # Clase de datos de la cita
│   ├── AppointmentValidator.kt        # Lógica pura de validación
│   └── User.kt                        # Clase de datos del usuario
│
├── navigation/
│   ├── AppNavigation.kt               # NavHost y definición de rutas
│   └── AppScreens.kt                  # Clase sellada con las rutas de todas las pantallas
│
├── ui/
│   ├── screens/
│   │   ├── auth/
│   │   │   ├── LoginScreen.kt
│   │   │   ├── RegisterScreen.kt
│   │   │   └── AuthViewModel.kt
│   │   ├── home/
│   │   │   ├── HomeScreen.kt
│   │   │   └── HomeViewModel.kt
│   │   ├── add_appointment/
│   │   │   ├── AddAppointmentScreen.kt
│   │   │   └── AddAppointmentViewModel.kt
│   │   ├── add_pet/
│   │   │   ├── AddPetScreen.kt
│   │   │   └── AddPetViewModel.kt
│   │   └── pet_profile/
│   │       ├── PetListScreen.kt
│   │       └── PetViewModel.kt
│   ├── theme/
│   │   ├── Color.kt                   # Paleta de colores personalizada
│   │   ├── Theme.kt                   # Configuración de MaterialTheme
│   │   ├── Type.kt                    # Definiciones tipográficas
│   │   └── Shape.kt                   # Definiciones de formas
│   └── Animations.kt                  # Función @Composable BounceButton
│
└── MainActivity.kt                    # Punto de entrada de la aplicación
```

---

## Puesta en marcha

### Requisitos previos

- Android Studio **Hedgehog** o una versión posterior
- JDK 21
- SDK de Android con la API 34 instalada
- Una instancia en ejecución del *backend* de PawSchedule (o bien, actualizar `BASE_URL` en `RetrofitClient.kt`)

### Instalación

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/su-usuario/PawSchedule.git
   cd PawSchedule
   ```

2. **Configurar la URL del *backend*:**

   Abrir `app/src/main/java/martinvergara_diegoboggle/pawschedule/data/network/RetrofitClient.kt` y actualizar la constante `BASE_URL` para que apunte al servidor correspondiente:
   ```kotlin
   private const val BASE_URL = "https://url-de-su-backend.com/"
   ```

3. **Abrir el proyecto en Android Studio** y esperar la sincronización de Gradle.

4. **Ejecutar la aplicación** en un emulador (API 26 o superior) o en un dispositivo físico.

### Permisos requeridos

Los siguientes permisos están declarados en `AndroidManifest.xml` y pueden solicitarse en tiempo de ejecución:

| Permiso | Finalidad |
|---|---|
| `ACCESS_FINE_LOCATION` | Captura de la ubicación GPS domiciliaria de la mascota |
| `ACCESS_COARSE_LOCATION` | Precisión de respaldo para la ubicación |
| `INTERNET` | Llamadas a la API del *backend* y a las API de razas |
| `ACCESS_NETWORK_STATE` | Verificación de la disponibilidad de red |

---

## Integración con la API

### Backend (API REST de PawSchedule)

La aplicación se comunica con un *backend* propio, desarrollado en Python, a través de los siguientes puntos de acceso:

| Método | *Endpoint* | Descripción |
|---|---|---|
| `POST` | `/register` | Registro de un nuevo usuario |
| `POST` | `/login` | Autenticación de un usuario existente |
| `GET` | `/pets/{owner_id}` | Obtención de todas las mascotas de un usuario |
| `POST` | `/pets` | Creación de una nueva mascota |
| `DELETE` | `/pets/{pet_id}/{owner_id}` | Eliminación de una mascota |
| `GET` | `/appointments/{owner_id}` | Obtención de todas las citas de un usuario |
| `POST` | `/appointments` | Creación de una nueva cita |
| `DELETE` | `/appointments/{app_id}/{owner_id}` | Eliminación de una cita |

### API externas

| API | URL base | Uso |
|---|---|---|
| TheDogAPI | `https://api.thedogapi.com/v1/` | Obtención del listado de razas caninas |
| TheCatAPI | `https://api.thecatapi.com/v1/` | Obtención del listado de razas felinas |

---

## Pantallas

| Pantalla | Descripción |
|---|---|
| **Inicio de sesión** | Autenticación mediante correo electrónico y contraseña, con retroalimentación de errores |
| **Registro** | Creación de una nueva cuenta con confirmación de contraseña |
| **Inicio** | Listado de todas las citas programadas, con opción de eliminación |
| **Agregar cita** | Formulario para programar una nueva cita veterinaria, con selectores de fecha y hora |
| **Listado de mascotas** | Galería de las mascotas registradas, con fotografía circular |
| **Agregar mascota** | Formulario para registrar una nueva mascota, con fotografía, menú desplegable de raza y ubicación por GPS |

---

## Ejecución de pruebas

El proyecto incluye pruebas unitarias para la lógica de validación de citas.

Para ejecutar todas las pruebas unitarias desde la terminal:

```bash
./gradlew test
```

### Cobertura de pruebas

`AppointmentValidatorTest.kt` cubre los siguientes casos para `AppointmentValidator.validateAppointment()`:

| Prueba | Escenario |
|---|---|
| ✅ Devuelve `TRUE` cuando todos los datos son correctos | Todos los campos son válidos y se aceptan los términos |
| ❌ Devuelve `FALSE` cuando el nombre de la mascota está vacío | El nombre de la mascota no fue ingresado |
| ❌ Devuelve `FALSE` cuando los síntomas son demasiado breves | La descripción de los síntomas tiene menos de diez caracteres |
| ❌ Devuelve `FALSE` cuando no se aceptan los términos | La casilla de términos y condiciones no está marcada |

---

## Autoría

- **Martín Vergara** — Desarrollo
- **Diego Boggle** — Desarrollo

---

> PawSchedule — Porque cada mascota merece el mejor de los cuidados.
