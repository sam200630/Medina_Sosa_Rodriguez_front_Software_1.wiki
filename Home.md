# Parte Conceptual: Seguridad y Autenticación en Microservicios

## 1. **Autenticación y Autorización en Microservicios**

En un sistema basado en microservicios, la **autenticación** y la **autorización** son esenciales para proteger los recursos y garantizar que solo los usuarios o servicios autorizados tengan acceso a ciertas funcionalidades.

- **Autenticación**: El proceso mediante el cual se verifica la identidad de un usuario o servicio. En un entorno de microservicios, esto se logra utilizando mecanismos como tokens (por ejemplo, OAuth2).
  
- **Autorización**: Una vez que un usuario o servicio está autenticado, la autorización asegura que tenga acceso a los recursos solicitados. Esto se implementa a través de **roles** y **permisos** que definen las acciones que un usuario puede realizar sobre un recurso.

**Flujo de Autenticación y Autorización con OAuth2:**

1. El **Usuario** se autentica enviando sus credenciales al **Servidor de Autenticación**.
2. El servidor de autenticación valida las credenciales y genera un **Access Token** (token de acceso), que se utiliza para autorizar las solicitudes a los microservicios.
3. El **Microservicio** recibe el token y lo valida para verificar que el usuario tiene acceso a los recursos solicitados. Si el token es válido y el usuario tiene permisos adecuados, el microservicio permite el acceso al recurso.

### Diagrama de Autenticación y Autorización con OAuth2
![Imagen de WhatsApp 2025-03-30 a las 18 13 04_61382a45](https://github.com/user-attachments/assets/0e85c77a-281f-4427-a8af-4cfeb713fa67)

---

## 2. **Implementación de OAuth2 y OpenID Connect**

### **OAuth2**

**OAuth2** es el protocolo de autorización más comúnmente utilizado para permitir que las aplicaciones de terceros accedan a los recursos de un usuario sin que el usuario tenga que compartir sus credenciales (como nombre de usuario y contraseña).

OAuth2 delega la autorización a un **servidor de autorización** que otorga un **token de acceso**. Este token permite a la aplicación de terceros acceder a los recursos en nombre del usuario, sin tener que almacenar o gestionar directamente las credenciales del usuario.

- **Flujos comunes de OAuth2**:
  - **Authorization Code Flow**: Utilizado en aplicaciones web para manejar de forma segura las credenciales de usuario.
  - **Implicit Flow**: Usado principalmente en aplicaciones web del lado del cliente, donde el token de acceso se entrega directamente.
  - **Client Credentials Flow**: Usado para que una aplicación acceda a recursos protegidos sin necesidad de que un usuario final esté involucrado.

### **OpenID Connect (OIDC)**

**OpenID Connect** (OIDC) es una extensión de OAuth2 que proporciona autenticación además de autorización. Permite que una aplicación no solo acceda a los recursos del usuario, sino que también obtenga información sobre la identidad del usuario.

- OIDC utiliza un flujo muy similar a OAuth2, pero agrega el **ID Token**. Este token contiene información de la identidad del usuario (como el nombre, correo electrónico y otros datos de perfil), lo que permite a la aplicación saber quién está autenticado.

---

## 3. **Seguridad en la Comunicación (TLS, mTLS)**

### **TLS (Transport Layer Security)**

**TLS** es un protocolo criptográfico que asegura las comunicaciones en redes de computadoras. Su principal función es proteger los datos en tránsito mediante **encriptación**, **autenticación** e **integridad**. En un entorno de microservicios, TLS asegura que las solicitudes y respuestas entre los servicios no puedan ser interceptadas ni alteradas por actores no autorizados.

- **Funcionamiento de TLS**:
  1. El cliente y el servidor negocian una **conexión segura** mediante un proceso de **certificados**.
  2. Se establecen claves de encriptación y autenticación.
  3. Todos los datos transmitidos entre ellos son **encriptados**, protegiendo así la confidencialidad e integridad de la comunicación.

### **mTLS (Mutual TLS)**

**mTLS** es una extensión de TLS donde tanto el **cliente** como el **servidor** se autentican mutuamente utilizando certificados. Mientras que TLS solo requiere que el servidor tenga un certificado, mTLS requiere que ambos, el cliente y el servidor, validen sus identidades. Esto proporciona un nivel adicional de seguridad al asegurar que solo los servicios autenticados puedan comunicarse entre sí.

- **Funcionamiento de mTLS**:
  1. El cliente presenta su certificado al servidor.
  2. El servidor valida el certificado del cliente.
  3. La comunicación se establece solo si ambos servicios se autentican correctamente.

---

### Diagrama de OAuth2, OpenID Connect y TLS

![OAuth2, OpenID Connect y TLS](https://github.com/user-attachments/assets/b8ee3fd8-f2bf-4507-87e5-d3a3b506c70a)

---

Este código está listo para ser añadido a tu **Wiki de GitHub**. Solo tienes que copiar y pegar el contenido, y las imágenes se cargarán correctamente en la wiki de tu repositorio.

Si necesitas más detalles o cambios adicionales, ¡no dudes en decírmelo!
