# Guía de estilo de programación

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