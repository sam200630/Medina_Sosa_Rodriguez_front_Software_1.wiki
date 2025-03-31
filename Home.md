# Implementación de Seguridad en la Página Web

La seguridad en nuestra aplicación es crucial para garantizar que solo los usuarios autorizados tengan acceso a las diferentes funcionalidades y datos sensibles. A continuación, se describe cómo implementamos la seguridad en la aplicación utilizando conceptos clave como **Autenticación**, **Autorización** y **Protección de Rutas**.

## 1. **Autenticación y Autorización**

La **autenticación** y la **autorización** son los pilares fundamentales para proteger las aplicaciones web. En nuestra plataforma, implementamos un flujo de autenticación utilizando **OAuth2** para garantizar que los usuarios puedan acceder de manera segura a los recursos.

### Flujo de Autenticación:
1. **Inicio de sesión**: El usuario ingresa sus credenciales (usuario y contraseña) en el formulario de inicio de sesión.
2. **Generación de token de acceso**: Al validar las credenciales del usuario, la aplicación obtiene un **token de acceso** (utilizando OAuth2). Este token es utilizado para autenticar al usuario y permitirle el acceso a las funcionalidades protegidas de la aplicación.
3. **Validación del token**: Cada vez que el usuario hace una solicitud a un recurso protegido, la aplicación valida que el token esté presente y sea válido. Si el token no es válido, el usuario no podrá acceder al recurso y será redirigido a la página de error 403 (Acceso no autorizado).

### Diagrama de Autenticación y Autorización en Microservicios
![Flujo de Autenticación y Autorización](https://github.com/user-attachments/assets/86eacf9f-0a04-468f-8a35-16352776421a)

---

## 2. **Implementación de OAuth2 y OpenID Connect (OIDC)**

**OAuth2** es un protocolo estándar de autorización que permite a las aplicaciones acceder a recursos en nombre de un usuario sin exponer sus credenciales. Al utilizar OAuth2, permitimos que los usuarios puedan autorizar a nuestra aplicación para que actúe en su nombre sin tener que compartir su contraseña directamente.

**OpenID Connect (OIDC)** es una capa de identidad construida sobre OAuth2 que proporciona información sobre el usuario autenticado, como su nombre y rol. Esta capa es crucial para obtener los detalles del usuario y determinar si el usuario tiene permisos para acceder a recursos específicos dentro de la aplicación.

### Diagrama de OAuth2, OpenID Connect y TLS
![image](https://github.com/user-attachments/assets/04f75aba-0f14-48a1-b517-5e0a67d1a097)
---

## 3. **Protección de Rutas y Control de Acceso**

Para asegurar que solo los usuarios autorizados puedan acceder a ciertas páginas, implementamos un sistema de protección de rutas.

### Uso de **PrivateRoute**:
**PrivateRoute** es un componente que se encarga de proteger las rutas. Verifica si el usuario está autenticado (si tiene un token de acceso válido). Si el token no es válido o está ausente, el usuario es redirigido automáticamente a la página de error 403, que le informa que no tiene acceso a esa ruta.

- Si el token es válido, el componente permite el acceso a la ruta solicitada.
- Si el token no es válido, el componente redirige al usuario a la página de error **403** (Acceso no autorizado).

### Redirección a Error 403:
Cuando el usuario intenta acceder a una ruta protegida sin el token de acceso válido, nuestra aplicación le muestra una página con el mensaje "¡Acceso No Autorizado!" y le ofrece la opción de regresar al login.

### Página de Error 403 - Acceso No Autorizado
![image](https://github.com/user-attachments/assets/8a64cdf2-09d6-4623-958d-b248d25fdddb)

---

## 4. **Seguridad en la Comunicación: TLS y mTLS**

Para proteger las comunicaciones entre el cliente y el servidor, implementamos **TLS (Transport Layer Security)** y **mTLS (Mutual TLS)**.

### **TLS**:
El **TLS** asegura que los datos transmitidos entre el cliente y el servidor estén cifrados, protegiendo la privacidad e integridad de los datos. Esto previene que los datos sean interceptados o manipulados mientras se encuentran en tránsito.

### **mTLS**:
**mTLS** extiende TLS para proporcionar autenticación bidireccional. Es decir, tanto el cliente como el servidor deben autenticarse mutuamente utilizando certificados digitales. Esto mejora aún más la seguridad y asegura que ambas partes de la comunicación sean legítimas.

---

## Conclusión

La implementación de la **autenticación**, **autorización** y la **protección de rutas** en nuestra aplicación asegura que solo los usuarios válidos tengan acceso a los recursos protegidos. Con OAuth2 y OpenID Connect, proporcionamos una experiencia de inicio de sesión segura y eficiente, mientras que TLS y mTLS garantizan que la comunicación entre el cliente y el servidor sea segura.

A través de esta arquitectura, aseguramos que los usuarios tengan acceso solo a lo que están autorizados a ver, proporcionando un sistema robusto de control de acceso.
