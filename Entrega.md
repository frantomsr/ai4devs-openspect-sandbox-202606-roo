openspec --version 1.4.1
changes         config.yaml     specs

openspec//changes:
archive

openspec//changes/archive:

openspec//specs:

Pilar 1 Herramienta:
es la que tengo
Pilar 2 Contexto:
Quiero parsear una información que me llega en un texto para generar un json de salida, el lenguaje debe ser python
Pilar 3 Prompt:
1. CONTEXTO/ROLE  
   Quiero parsear una información que me llega en un texto para generar un json de salida, el lenguaje debe ser python

2. OBJETIVO / TAREA  (orientado a outcome, no a steps)
   crea un parser que recibe una cadena de texto con 5 campos separados por "|" y lo devuelve en un formato json en python

3. CRITERIOS DE ÉXITO EXPLÍCITOS  ← lo más alto-leverage según Anthropic
   "Sabes que terminaste cuando:
    - Se han devuelto los textos parseados
    - Los campos clave son: Name, age, city, role; deben devolverse todos
    - todos los campos tienen un valor o es igual a vacio, no valen nulos"

4. RESTRICCIONES / ANTIPATTERNS  (qué NO hacer)
   "No metas lógica de negocio en el archivo de rutas.
    No introduzcas migraciones nuevas — el modelo Item ya existe."

5. RECURSOS / CONTEXTO  (referencias, no copy-paste)
   ""

6. FORMATO DE SALIDA  (cuando aplique)
   Usa como ejemplo \{"name": "Juan", "age": "30", "city": "Madrid", "role": "Engineer"\}

7. CLARIFICACIÓN  (siempre que el espacio de soluciones sea ambiguo)
   "Si tienes dudas pregunta antes de implementar"


3 observaciones de la exploración

- Me suena a muy buenas historias de usuario
- Es claro y facil de recordar
- el gasto de tokens puede ser alto en apps grandes y con muchas specs