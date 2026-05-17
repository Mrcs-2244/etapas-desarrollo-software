#  Etapas desarrollo software


## 1. Análisis de Requisitos
El análisis de requisitos es el punto de partida de cualquier proyecto de software. En esta fase se recopilan, examinan y especifican formalmente las necesidades de las partes interesadas (clientes, usuarios finales y negocio) para entender con total claridad qué debe hacer el sistema.

![Análisis de Requisitos](https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?auto=format&fit=crop&w=800&q=80)

### 1.1 Requisitos Funcionales
Son las declaraciones de los servicios específicos que debe proporcionar el sistema, sus funciones individuales y cómo reaccionará ante entradas específicas. Definen el comportamiento del software.
* **Ejemplo:** El sistema debe permitir a los usuarios registrarse utilizando un correo electrónico válido y una contraseña segura.

### 1.2 Requisitos No Funcionales
Especifican las restricciones del sistema y los criterios de calidad globales (rendimiento, seguridad, mantenibilidad, disponibilidad y usabilidad). Indican *cómo* debe operar y rendir el sistema, no lo que hace directamente.
* **Ejemplo:** El sistema debe cifrar todas las contraseñas de los usuarios mediante el algoritmo SHA-256 y responder a las consultas de búsqueda en menos de 1.5 segundos.

---

## 2. Diseño
En esta fase, los arquitectos de software y diseñadores de sistemas transforman la especificación de requisitos en un plano técnico detallado. Se toman decisiones estructurales sobre la arquitectura global (microservicios, monolito, etc.), diseño de bases de datos, diagramas de clases, flujos de datos y el diseño de la interfaz de usuario (UI/UX).

![Diseño de Software](https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=800&q=80)

---

## 3. Codificación y Compilación
Es la fase de implementación práctica. Los ingenieros de software escriben el código fuente utilizando lenguajes de programación adecuados (Python, Java, TypeScript, etc.) siguiendo patrones de diseño y estándares de codificación establecidos. Posteriormente, el código es compilado o empaquetado para transformarlo en archivos binarios o interpretables ejecutables por el sistema operativo.

![Codificación y Compilación](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

---

## 4. Pruebas (Testing)
El control de calidad (QA) es crítico para garantizar que el software esté libre de errores y cumpla con los requisitos especificados. El software se ejecuta deliberadamente bajo diferentes escenarios para verificar su robustez y estabilidad.

![Pruebas de Software](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

### 4.1 Pruebas Unitarias
Consisten en probar componentes o funciones individuales de código de forma completamente aislada para asegurar que cada fragmento funciona de manera correcta de acuerdo con su lógica interna.

### 4.2 Pruebas de Integración
Verifican que los diferentes módulos o unidades de código interactúen correctamente entre sí cuando se combinan, garantizando que el flujo de datos no se rompa a lo largo del ecosistema de la aplicación.

---

## 5. Explotación (Despliegue)
También conocida como implementación o puesta en producción. Es la fase en la cual el software ya probado es desplegado en servidores en vivo o nubes de infraestructura (AWS, Azure, etc.) y se pone formalmente a disposición de los usuarios finales para su uso operativo diario.

![Explotación y Despliegue](https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=800&q=80)

---

## 6. Mantenimiento
Una vez que el software está en producción, entra en la fase de mantenimiento operativo continuo. Esta etapa abarca la resolución de fallos descubiertos en caliente (mantenimiento correctivo), optimizaciones de rendimiento (mantenimiento perfectivo) y actualizaciones para adaptarlo a nuevas leyes o tecnologías (mantenimiento adaptativo/evolutivo).

![Mantenimiento de Software](https://images.unsplash.com/photo-1581092921461-eab62e97a780?auto=format&fit=crop&w=800&q=80)

---

## 7. Documentación y Tipos de Documentos
La documentación se ejecuta de forma transversal a lo largo de todo el ciclo de vida del software. Su objetivo primordial es que el sistema sea entendible, mantenible y escalable en el tiempo por cualquier equipo técnico o de usuario final.

![Documentación](https://images.unsplash.com/photo-1455390582262-044cdead277a?auto=format&fit=crop&w=800&q=80)

### Tipos de documentos esenciales:
* **Especificación de Requisitos de Software (SRS):** Contrato que detalla con precisión quirúrgica todos los requisitos funcionales y no funcionales pactados.
* **Documento de Arquitectura y Diseño (SAD):** Planos técnicos detallados que incluyen diagramas de componentes, diagramas de base de datos (DER) e interfaces.
* **Documentación Técnica del Código:** Comentarios estructurados embebidos en el código (JSDoc, Docstrings) y guías del desarrollador para configurar el entorno local.
* **Documentación de Casos de Prueba:** Planes e informes de pruebas que documentan los criterios de aceptación y los fallos corregidos.
* **Manuales de Usuario y Guías de Instalación:** Documentación no técnica dirigida al usuario final o administradores del sistema explicando cómo usar y configurar la aplicación.

---

## Video Explicativo: Fases del Desarrollo de Software

Haz clic en la vista previa para reproducir el video.

[![Ver Video Explicativo](https://img.youtube.com/vi/ZQsldlwSDzs/maxresdefault.jpg)](https://www.youtube.com/watch?v=ZQsldlwSDzs)

*Si el video no se desplega se puede acceder atravez de este enlace [Descifrando el Código: Las 7 Fases del Desarrollo de Software](https://www.youtube.com/watch?v=ZQsldlwSDzs).*