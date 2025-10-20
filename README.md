<h1 align="center">🦈 Hello Tiburona — Contrato Soroban Profesional</h1>

<p align="center">
  <strong>Proyecto CÓDIGO FUTURA · Clase 4</strong><br>
  <strong>Autora:</strong> Martha Delgado<br>
  <strong>Equipo:</strong> 20 · <strong>Fecha:</strong> 19 de Octubre 2025
</p>

---

## Descripción del Proyecto

Este proyecto implementa un **contrato inteligente profesional** en **Soroban (Rust)** llamado `Hello Tiburona`.  
El objetivo fue evolucionar de un simple “Hello World” hacia un contrato **production-ready**, con:

- Manejo de errores con `#[contracterror]`  
- Estructura de storage optimizada con `DataKey`  
- Validaciones de entrada con `String`  
- Control de acceso por `Address (admin)`  
- Gestión de TTL (Time To Live)  
- Tests unitarios con `soroban-sdk::testutils`

---

## 🧩 Estructura del Proyecto

contracts/
└── hello-world/
├── src/
│ ├── lib.rs
│ └── test.rs
├── Cargo.toml
├── Makefile
└── target/
└── wasm32-unknown-unknown/
├── hello_tiburona.wasm
└── hello_tiburona.optimized.wasm

---

## ⚙️ Funciones Principales

| 🧩 Función | 📝 Descripción | 🗃️ Storage | 🔁 Retorno |
|-------------|----------------|-------------|-------------|
| `initialize(env, admin)` | Inicializa el contrato y define el administrador | Instance | `Result<(), Error>` |
| `hello(env, usuario, nombre)` | Guarda saludo validado por usuario | Persistent + Instance | `Result<Symbol, Error>` |
| `get_contador(env)` | Retorna la cantidad total de saludos | Instance | `u32` |
| `get_ultimo_saludo(env, usuario)` | Retorna el último saludo de un usuario | Persistent | `Option<String>` |
| `reset_contador(env, caller)` | Permite al admin reiniciar el contador | Instance | `Result<(), Error>` |

---

## 💥 Errores Personalizados

| Código | Error | Descripción |
|---------|--------|-------------|
| `1` | `NombreVacio` | El campo nombre está vacío |
| `2` | `NombreMuyLargo` | El nombre excede 32 caracteres |
| `3` | `NoAutorizado` | Llamada no realizada por el admin |
| `4` | `NoInicializado` | Contrato aún no inicializado |

---

## 🧪 Resultados de Tests

```bash
cargo test
Salida esperada:

running 6 tests
test_initialize ... ok
test_no_reinicializar ... ok
test_hello_exitoso ... ok
test_nombre_vacio ... ok
test_reset_solo_admin ... ok
test_reset_no_autorizado ... ok


Todos los tests pasaron exitosamente.

🏗️ Comandos de Build
cargo build --target wasm32-unknown-unknown --release

soroban contract optimize --wasm target/wasm32-unknown-unknown/release/hello_tiburona.wasm

 Reflexión

“Este contrato me ayudó a comprender la lógica completa detrás de Soroban y Rust,
desde la inicialización hasta la persistencia de datos. Una gran experiencia de código real.”
<p align="center">
  <img src="https://img.shields.io/badge/build-passing-brightgreen?style=for-the-badge" alt="Build Passing" />
  <img src="https://img.shields.io/badge/language-Rust-orange?style=for-the-badge" alt="Language Rust" />
  <img src="https://img.shields.io/badge/status-completed-blue?style=for-the-badge" alt="Status Completed" />
</p>
<h3 align="center">✨ Proyecto final — Hello Tiburona 🦈</h3>