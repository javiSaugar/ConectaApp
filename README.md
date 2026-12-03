# Conecta Jóvenes · App móvil

App móvil multiplataforma (Android, iOS y web) de **Conecta**, pensada para que los jóvenes descubran, creen y compartan eventos y conecten con amigos.

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-54-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

## Funcionalidades

- **Cuenta de usuario:** registro en dos pasos, inicio de sesión, recuperación de contraseña y verificación por email y teléfono.
- **Eventos:** listado, detalle, creación en dos pasos, edición y "mis eventos".
- **Amigos:** listado y perfil de cada amigo.
- **Perfil y configuración:** edición de datos personales y de la cuenta.
- Sesión guardada de forma segura con `expo-secure-store` y peticiones a la API con `axios`.

## Tecnologías

React Native · Expo Router (navegación por archivos) · React Navigation (tabs y drawer) · Axios · Styled Components · Expo Secure Store

## Estructura

```
Conecta-Jovenes-master/
├── app/
│   ├── clases/      pantallas: login, eventos, amigos, perfil, configuración
│   ├── contexts/    authContext (sesión del usuario)
│   ├── services/    auth, eventos, categorías, entidades y token
│   └── css/         estilos de componentes
└── package.json
```

## Ejecutarlo en local

Requisitos: Node.js 18+ y la app **Expo Go** en el móvil (o un emulador).

```bash
cd Conecta-Jovenes-master
npm install
npx expo start
```

Escanea el código QR con Expo Go, o pulsa `a` (Android) / `w` (web).

## Proyectos relacionados

- [ConectaWeb](https://github.com/javiSaugar/ConectaWeb): web de presentación de las apps Conecta.

## Autor

**Javier Saugar** · [LinkedIn](https://www.linkedin.com/in/javiersaugar12/) · [GitHub](https://github.com/javiSaugar)
