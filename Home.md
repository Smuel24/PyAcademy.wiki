Welcome to the PyAcademy wiki!

por:
Andrés David Echeverri Barrientos y
Samuel Molina Echeverri

**En qué consiste el proyecto**  
PyAcademy es una plataforma web educativa para enseñar programación en Python, enfocada en vender cursos en línea, mentoring personalizado y certificaciones a estudiantes, profesionales y entusiastas. Usa arquitectura modular con Django en backend e interfaz intuitiva en JavaScript, incluyendo registro de usuarios, catálogo de cursos con previews gratuitos y carrito de compras. Cumple requisitos académicos y busca viabilidad comercial.

**Alcance del proyecto**  
Desarrolla una MVP con funcionalidades clave: registro/autenticación de usuarios, catálogo interactivo de cursos con contenido gratuito limitado, carrito de compras y panel administrativo para instructores (subir materiales, actualizar lecciones, monitorear progreso). Arquitectura en capas para mantenibilidad/escalabilidad; despliegue en entornos de desarrollo/prueba simulando producción.

**Actores involucrados**  
- **Usuarios finales**: Estudiantes/profesionales que exploran, compran y consumen contenido educativo.  
- **Instructores**: Expertos en Python que crean/actualizan cursos y ofrecen mentoring.  
- **Administradores**: Gestionan moderación de contenido y atención al cliente.  
- **Equipo de desarrollo**: Diseña/codifica/prueba aplicando patrones SOLID.  
- **Docente**: Stakeholder principal para evaluación académica.  
Cada uno contribuye: usuarios generan demanda/feedback, instructores aportan conocimiento, equipo asegura calidad, proveedores habilitan operaciones.

**Beneficio de la propuesta**  
Ofrece acceso asequible a educación en Python para mejorar habilidades/empleabilidad; automatiza ventas/gestión para reducir costos y escalar catálogo en la academia. Académicamente, aplica conceptos como diseño modular y testing. Potencial open-source para reutilización comunitaria, cerrando brecha de habilidades tecnológicas con solución accesible.



**Guía de estilo de codificación**

Nombres claros y consistentes Variables y funciones en snake_case: total_sales, calculate_discount. Clases en PascalCase: UserProfile, PaymentService. Constantes en mayúsculas: MAX_RETRIES = 3. Indentación y formato Usar 4 espacios por nivel de indentación. Una línea no debe superar los 100 caracteres. Espacios alrededor de operadores (a + b, no a+b). Funciones y clases Funciones cortas y enfocadas, máximo 30 líneas. Una clase debe tener una única responsabilidad. Comentarios y documentación Documentar cada función con un docstring que explique propósito, parámetros y retorno. Los comentarios deben explicar el por qué, no el qué. Control de errores Manejar excepciones con mensajes claros. Prohibido dejar bloques try/except vacíos. Estructura del proyecto Separar por módulos: models/, views/, services/, tests/. Nombres de archivos en minúsculas y descriptivos

**Configuración del editor:** Activamos el formateo automático Reglas principales de PEP 8: Indentación de 4 espacios. Nombres en snake_case para funciones y variables. Nombres en PascalCase para clases. Líneas con máximo 79 caracteres. Importaciones ordenadas: primero estándar, luego externas, luego internas.


**Reglas para rutas (urls.py):**
Toda ruta debe estar asociada a un View o a una clase de vista.
El nombre de la ruta (name="") debe ser único y descriptivo ("course_detail", "cart_add").
Todas las rutas deben estar organizadas por aplicación, evitando un urls.py demasiado extenso en la raíz.
Se debe usar path() 

**Reglas para vistas (views.py):**
Todas las vistas deben heredar de View, TemplateView u otra clase genérica de Django siempre que sea posible.
Ninguna vista debe contener lógica de negocio compleja. La lógica debe ir en services o en los modelos.
Toda vista que renderice HTML debe pasar un context con información mínima y clara.

**Reglas para autenticación y seguridad:**
Todas las vistas sensibles deben estar protegidas con @login_required.
No se deben deshabilitar los tokens CSRF salvo que sea estrictamente necesario (@csrf_exempt).
Nunca se deben mostrar mensajes de error con información sensible al usuario.
Las vistas deben retornar únicamente HttpResponse, JsonResponse o render.
Toda vista que requiera autenticación debe estar decorada con @login_required o method_decorator.

## Índice
- [Entregable](Entregable)
- [Guía de estilo de programación](Guía-de-estilo-de-programación)
- [Reglas de programación](Reglas-de-programación)  