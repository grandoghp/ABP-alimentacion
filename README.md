# BodyRun

Aplicación web académica para explorar cálculos de IMC y estimaciones calóricas, con un perfil e historial guardados en el navegador.

**HTML · CSS · JavaScript · Bootstrap · jQuery · IndexedDB**

## Qué incluye

- Calculadora de índice de masa corporal.
- Calculadoras de déficit, superávit y mantenimiento calórico.
- Registro e inicio de sesión de demostración.
- Perfil e historial persistidos de forma local.
- Interfaz adaptable y documentación para usuarios y desarrolladores.

## Probar el proyecto

```sh
git clone https://github.com/grandoghp/ABP-alimentacion.git
cd ABP-alimentacion
python -m http.server 8000
```

Abre `http://localhost:8000`. Necesitas un navegador con JavaScript e IndexedDB. No hay instalación de paquetes ni compilación.

1. Explora las calculadoras de la página principal.
2. Crea una cuenta de prueba con datos ficticios en `login.html`.
3. Guarda un cálculo y consulta el perfil en `perfil.html`.
4. Recarga la página para comprobar la persistencia local.

## Cómo está construido

| Parte | Ubicación | Responsabilidad |
| --- | --- | --- |
| Páginas | `index.html`, `login.html`, `perfil.html` | Navegación y formularios |
| Persistencia | `js/database.js` | Usuarios y registros en IndexedDB |
| Sesión de demostración | `js/auth.js` | Formularios y estado local de sesión |
| Calculadoras | `js/calculadoras.js`, `js/main.js` | Cálculos e integración con el historial |
| Presentación | `css/`, `img/`, `font/` | Estilos y recursos visuales |

IndexedDB y localStorage funcionan en el navegador; el proyecto no tiene un servidor de autenticación ni una base de datos compartida.

## Documentación

- [Manual de usuario](docs/manual_usuario.md)
- [Manual técnico](docs/manual_tecnico.md)

## Alcance y próximos pasos

Es un prototipo educativo. Los cálculos son estimaciones y no sustituyen una valoración profesional. El registro guarda contraseñas sin cifrar en IndexedDB: usa datos ficticios y no reutilices contraseñas personales. Una versión con usuarios reales requiere autenticación y almacenamiento en un servidor.

Las imágenes de `img/` son recursos del sitio; no se presentan como capturas de una aplicación desplegada. El repositorio no incluye actualmente un archivo de licencia.
