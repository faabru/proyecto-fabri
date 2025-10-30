# 🌐 GLOSARIO WEB MODERNO

**Trabajo Práctico N°3.5 - Mi Guía Personal de Desarrollo Web**

*Una referencia práctica con ejemplos reales de nuestros trabajos*

---

## 📑 ÍNDICE

1. [Conceptos Fundamentales de API](#1-conceptos-fundamentales-de-api)
2. [Backend y Servidores](#2-backend-y-servidores)
3. [Frontend y Consumo de APIs](#3-frontend-y-consumo-de-apis)
4. [Protocolos, Seguridad y Buenas Prácticas](#4-protocolos-seguridad-y-buenas-prácticas)
5. [Bibliografía y Fuentes](#bibliografía-y-fuentes)

---

# 1. CONCEPTOS FUNDAMENTALES DE API

## 1.1 API (Application Programming Interface)

**¿Qué es?**
Imaginate una API como el menú de un restaurante. Vos (el cliente) no necesitás saber cómo se cocina cada plato, simplemente elegís del menú y el restaurante te lo trae preparado. Una API funciona igual: te permite pedir cosas a un sistema sin necesitar saber cómo funciona por dentro.

Técnicamente, es un conjunto de reglas y definiciones que permite que dos aplicaciones se comuniquen entre sí.

**Ejemplo de la vida real (nuestro TP4):**
Cuando creamos la API de proyectos y tareas, expusimos endpoints como `/proyectos` y `/tareas`. Una app web puede pedirle a nuestra API "dame todos los proyectos" sin tener que tocar directamente la base de datos SQLite.

```
Tu navegador → "Dame los proyectos" → API (FastAPI) → Base de datos
Tu navegador ← [lista de proyectos] ← API responde    ← Consulta datos
```

**Diagrama simple:**
```
┌─────────────┐      "Dame datos"     ┌──────────┐
│   Cliente   │ ───────────────────────>│   API    │
│  (Browser)  │                         │ (Server) │
│             │<─────────────────────── │          │
└─────────────┘   "Acá están (JSON)"   └──────────┘
```

---

## 1.2 REST y RESTful

**¿Qué es?**
REST es como un "código de buenas maneras" para diseñar APIs. Si tu API sigue estas reglas, se dice que es "RESTful".

Pensalo así: así como hay reglas para escribir una carta formal (fecha arriba, saludo, despedida), REST tiene reglas para diseñar URLs y usar métodos HTTP.

**Las reglas principales:**
1. **URLs claras:** `/proyectos`, `/usuarios` (sustantivos, no verbos)
2. **Usar los métodos HTTP correctos:** GET para leer, POST para crear, etc.
3. **Sin estado:** Cada petición es independiente (no guarda info de peticiones anteriores)
4. **Respuestas en JSON:** El formato estándar hoy en día

**Ejemplo de nuestro TP4 (súper RESTful):**
```
GET    /proyectos          → "Dame todos los proyectos"
POST   /proyectos          → "Creá un proyecto nuevo"
GET    /proyectos/1        → "Dame el proyecto número 1"
PUT    /proyectos/1        → "Actualizá el proyecto 1"
DELETE /proyectos/1        → "Borrá el proyecto 1"
```

Fijate que:
- Las URLs son limpias y predecibles
- Usamos sustantivos (`proyectos`), no verbos
- Los métodos HTTP indican la acción

**¿Por qué es importante?**
Porque si tu API es RESTful, cualquier desarrollador del mundo la puede entender sin que se la expliques. Es como hablar el mismo idioma.

---

## 1.3 Endpoints

**¿Qué es?**
Un endpoint es básicamente una dirección web específica donde tu API escucha peticiones. Es como la dirección de una casa: sabés exactamente dónde ir para pedir algo.

**Anatomía de un endpoint:**
```
https://api.ejemplo.com/v1/usuarios/123/pedidos
│      │               │  │         │   │
│      │               │  │         │   └─ Sub-recurso
│      │               │  │         └───── ID específico
│      │               │  └─────────────── Recurso
│      │               └────────────────── Versión de la API
│      └────────────────────────────────── Dominio
└───────────────────────────────────────── Protocolo
```

**Ejemplos concretos del TP4:**
```python
@app.get("/proyectos")                    # Lista todos los proyectos
@app.post("/proyectos/{id}/tareas")       # Crea una tarea en un proyecto
@app.get("/proyectos/{id}/resumen")       # Te da las estadísticas
```

Cada una de esas rutas es un endpoint diferente que hace algo específico.

---

## 1.4 Métodos HTTP

**¿Qué son?**
Son como los verbos de internet. Le dicen al servidor qué querés hacer con un recurso.

Imaginate que tenés un libro:
- **GET** = "Dejame leer el libro"
- **POST** = "Agregá un libro nuevo a la biblioteca"
- **PUT** = "Reemplazá todo el contenido del libro"
- **DELETE** = "Tirá el libro a la basura"
- **PATCH** = "Corregí solo esta página del libro"

### Los métodos que más usamos:

| Método   | ¿Para qué sirve?        | ¿Cambia cosas? | Ejemplo del TP4                          |
|----------|-------------------------|----------------|------------------------------------------|
| **GET**  | Ver/Consultar datos     | No 👀          | `GET /proyectos` - Ver proyectos         |
| **POST** | Crear algo nuevo        | Sí ✏️          | `POST /proyectos` - Crear proyecto       |
| **PUT**  | Actualizar todo         | Sí 🔄          | `PUT /proyectos/1` - Actualizar todo     |
| **DELETE**| Borrar                 | Sí 🗑️          | `DELETE /tareas/5` - Borrar tarea        |
| **PATCH**| Actualizar solo una parte| Sí ✂️         | `PATCH /proyectos/1` - Cambiar el nombre |

**Ejemplos prácticos con cURL:**
```bash
# GET - Solo mirás (lectura)
curl http://localhost:8000/proyectos

# POST - Creás algo nuevo
curl -X POST http://localhost:8000/proyectos \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Mi Proyecto Nuevo"}'

# PUT - Actualizás todo el proyecto
curl -X PUT http://localhost:8000/proyectos/1 \
  -d '{"nombre": "Nombre Nuevo", "descripcion": "Desc Nueva"}'

# DELETE - Lo borrás
curl -X DELETE http://localhost:8000/proyectos/1
```

**Tip:** GET es como mirar un escaparate, POST es como comprar algo nuevo, PUT es cambiar todo el producto, y DELETE es devolverlo.

---

## 1.5 Códigos de Estado HTTP

**¿Qué son?**
Son como los emoticones del servidor. Te dicen rápidamente si todo salió bien, si la cagaste, o si el servidor tuvo un problema.

Son números de 3 dígitos que empiezan con:
- **2xx** = "Todo joya" 😊
- **3xx** = "Andá para otro lado" 🔄
- **4xx** = "Vos la cagaste" 😅
- **5xx** = "Yo (servidor) la cagué" 💥

### Los más importantes:

**🎉 2xx - Todo bien:**
- **200 OK:** "Acá está lo que pediste"
- **201 Created:** "Lo creé! Acá está"
- **204 No Content:** "Lo hice pero no tengo nada que devolverte"

**🔄 3xx - Redirección:**
- **301 Moved Permanently:** "Esto se mudó para siempre"
- **304 Not Modified:** "No cambió nada, usá tu caché"

**😅 4xx - Error tuyo:**
- **400 Bad Request:** "Mandaste cualquiera en los datos"
- **401 Unauthorized:** "¿Quién sos? Logueate primero"
- **403 Forbidden:** "Sé quién sos pero no tenés permiso"
- **404 Not Found:** "Eso no existe acá"
- **409 Conflict:** "Ya existe algo con ese nombre"
- **422 Unprocessable Entity:** "Los datos están mal formateados"

**💥 5xx - Error del servidor:**
- **500 Internal Server Error:** "Me rompí, no sé qué pasó"
- **502 Bad Gateway:** "El servidor intermedio falló"
- **503 Service Unavailable:** "Estoy caído temporalmente"

**Ejemplo del TP4:**
```python
@app.post("/proyectos", status_code=201)  # Devuelve 201 cuando crea
async def crear_proyecto(data: ProyectoCreate):
    if nombre_proyecto_existe(data.nombre):
        raise HTTPException(
            status_code=409,  # Conflicto: ya existe
            detail="Ya hay un proyecto con ese nombre"
        )
    # ... crear proyecto
    return proyecto  # Devuelve 201 Created

@app.get("/proyectos/{id}")
async def obtener_proyecto(id: int):
    proyecto = obtener_proyecto_por_id(id)
    if not proyecto:
        raise HTTPException(
            status_code=404,  # No encontrado
            detail="Ese proyecto no existe"
        )
    return proyecto  # Devuelve 200 OK
```

**Tip para recordar:** Cuando algo no funciona, el código te dice quién tiene la culpa (vos con 4xx o el servidor con 5xx).

---

## 1.6 Request y Response

**¿Qué son?**
Es como una conversación entre vos y el servidor:
- **Request (Petición):** Lo que VOS le preguntás al servidor
- **Response (Respuesta):** Lo que el SERVIDOR te contesta

**La petición (Request):**
```http
POST /proyectos HTTP/1.1                    ← Método + URL + Versión
Host: localhost:8000                        ← A dónde va
Content-Type: application/json              ← Qué tipo de datos enviás
Authorization: Bearer token123              ← Tu credencial (si hace falta)

{                                           ← Los datos que mandás (body)
  "nombre": "Proyecto Nuevo",
  "descripcion": "Mi proyecto genial"
}
```

Tiene 3 partes:
1. **Primera línea:** Qué querés hacer y dónde
2. **Headers (cabeceras):** Info extra sobre la petición
3. **Body (cuerpo):** Los datos que mandás (si aplica)

**La respuesta (Response):**
```http
HTTP/1.1 201 Created                        ← Protocolo + Código + Mensaje
Content-Type: application/json              ← Qué tipo de datos devuelve
Date: Wed, 29 Oct 2025 10:30:00 GMT        ← Cuándo respondió

{                                           ← Los datos que te devuelve
  "id": 1,
  "nombre": "Proyecto Nuevo",
  "descripcion": "Mi proyecto genial",
  "fecha_creacion": "2025-10-29T10:30:00"
}
```

**Cómo funciona (paso a paso):**
```
TU NAVEGADOR                              EL SERVIDOR
     │                                         │
     │  1. "Che, creame un proyecto"          │
     │     POST /proyectos                    │
     │     {nombre: "Proyecto X"}             │
     │ ─────────────────────────────────────> │
     │                                         │
     │                            2. "Ok, lo proceso"
     │                            3. Lo guardo en la BD
     │                                         │
     │  4. "Listo, acá está"                  │
     │     201 Created                         │
     │     {id: 1, nombre: "Proyecto X"}      │
     │ <───────────────────────────────────── │
     │                                         │
```

Es como WhatsApp: vos mandás un mensaje (request) y esperás la respuesta (response).

---

## 1.7 JSON y XML - Formatos de intercambio

**¿Qué son?**
Son formas de organizar datos para mandarlos por internet. Es como elegir si escribís una lista en un cuaderno o en una planilla de Excel: los mismos datos, diferente formato.

### JSON (JavaScript Object Notation)

**La estrella actual.** Es el formato que todos usan hoy en día.

**¿Por qué todos lo aman?**
- 📖 Super fácil de leer (parece un diccionario de Python)
- 🪶 Liviano (menos texto = más rápido)
- ⚡ Rápido de procesar
- 🌍 Lo entienden todos los lenguajes

**Ejemplo de nuestro TP4:**
```json
{
  "id": 1,
  "nombre": "Proyecto Web",
  "descripcion": "E-commerce piola",
  "fecha_creacion": "2025-10-29T10:30:00",
  "tareas": [
    {
      "id": 1,
      "descripcion": "Diseñar el home",
      "estado": "pendiente",
      "prioridad": "alta"
    },
    {
      "id": 2,
      "descripcion": "Armar la BD",
      "estado": "completada",
      "prioridad": "alta"
    }
  ]
}
```

Fijate que es súper legible: llaves `{}` para objetos, corchetes `[]` para listas.

### XML (eXtensible Markup Language)

**El veterano.** Lo usaban antes, ahora está en sistemas viejos.

**Mismo ejemplo en XML:**
```xml
<proyecto>
  <id>1</id>
  <nombre>Proyecto Web</nombre>
  <descripcion>E-commerce piola</descripcion>
  <fecha_creacion>2025-10-29T10:30:00</fecha_creacion>
  <tareas>
    <tarea>
      <id>1</id>
      <descripcion>Diseñar el home</descripcion>
      <estado>pendiente</estado>
      <prioridad>alta</prioridad>
    </tarea>
    <tarea>
      <id>2</id>
      <descripcion>Armar la BD</descripcion>
      <estado>completada</estado>
      <prioridad>alta</prioridad>
    </tarea>
  </tareas>
</proyecto>
```

**Comparación honesta:**

| Aspecto        | JSON                    | XML                      |
|----------------|-------------------------|--------------------------|
| Legibilidad    | ✅ Clarísimo            | 😐 Muchas etiquetas      |
| Tamaño         | ✅ Chiquito             | 😒 Pesado                |
| Velocidad      | ✅ Rápido               | 😐 Más lento             |
| Uso hoy        | ✅ Casi siempre         | 🦕 Solo sistemas viejos  |

**Conclusión:** Usá JSON. XML es como mandar un fax cuando podés mandar WhatsApp.

---

## 1.8 Serialización / Deserialización

**¿Qué es?**
Son palabras fancy para decir "convertir datos de un formato a otro".

- **Serialización:** Convertir tus objetos de Python en texto (JSON) para mandar por internet
- **Deserialización:** Convertir el texto (JSON) que recibís en objetos de Python

Pensalo así: es como empacar y desempacar una valija.

**Ejemplo visual:**
```python
# SERIALIZACIÓN: Objeto Python → JSON (string)
proyecto_python = {
    "id": 1,
    "nombre": "Mi Proyecto",
    "fecha": datetime.now()
}

# Lo convertís a JSON para mandarlo
import json
proyecto_json = json.dumps(proyecto_python, default=str)
# Resultado: '{"id": 1, "nombre": "Mi Proyecto", "fecha": "2025-10-29..."}'
# ↑ Esto es solo texto, se puede mandar por HTTP


# DESERIALIZACIÓN: JSON (string) → Objeto Python
data_recibida = '{"nombre": "Nuevo Proyecto", "descripcion": "Test"}'

# Lo convertís de vuelta a Python
proyecto_dict = json.loads(data_recibida)
# Resultado: {"nombre": "Nuevo Proyecto", "descripcion": "Test"}
# ↑ Esto ya es un dict de Python, podés usarlo normalmente
```

**En FastAPI (lo hace automático):**
```python
@app.post("/proyectos")
async def crear(proyecto: ProyectoCreate):  
    # ← FastAPI deserializa el JSON automáticamente
    # proyecto ya es un objeto Python validado
    
    print(proyecto.nombre)  # Podés usarlo directo
    
    return proyecto  
    # ← FastAPI serializa automáticamente a JSON
```

**Diagrama:**
```
Cliente manda                Servidor recibe
    JSON          →          Python Object
'{"nombre":"X"}'   Deserializa   {"nombre": "X"}

Servidor responde            Cliente recibe
  Python Object    →             JSON
{"id": 1, ...}    Serializa   '{"id": 1, ...}'
```

**¿Por qué es necesario?**
Porque Python no puede mandar objetos directamente por internet, solo texto. Entonces los convertís a JSON (texto), los mandás, y del otro lado los vuelven a convertir en objetos.

---

## 1.9 Cliente vs. Servidor

**¿Qué son?**
Es la relación más importante de internet. Uno pide (cliente), el otro da (servidor).

### Cliente
**¿Quién es?:** Vos, tu navegador, tu app del celular, Postman

**¿Qué hace?:**
- Pide cosas (requests)
- Muestra los resultados
- Interactúa con el usuario

**Ejemplos:**
- Tu navegador Chrome
- La app de Instagram en tu celu
- Postman cuando probás APIs
- El comando `curl` en la terminal

### Servidor
**¿Quién es?:** La computadora que tiene los datos y la lógica

**¿Qué hace?:**
- Recibe peticiones
- Procesa la lógica del negocio
- Consulta la base de datos
- Devuelve respuestas

**Ejemplos:**
- Nuestro FastAPI del TP4
- Los servidores de Google
- El backend de Netflix

**Diagrama del TP4:**
```
┌──────────────────┐                   ┌──────────────────┐
│     CLIENTE      │                   │     SERVIDOR     │
│                  │                   │                  │
│  🌐 Chrome       │                   │  🐍 FastAPI      │
│  📮 Postman      │   HTTP Requests   │  ⚡ Uvicorn      │
│  📱 App Mobile   │ ─────────────────>│  🧠 Python       │
│  💻 cURL         │                   │                  │
│                  │   HTTP Responses  │  Accede a:       │
│                  │<───────────────── │  💾 SQLite       │
│                  │      (JSON)       │  📊 Lógica       │
└──────────────────┘                   └──────────────────┘
```

**Ejemplo de conversación real:**
```
1. VOS (Cliente): "Che servidor, pasame todos los proyectos"
   → GET /proyectos

2. SERVIDOR: *Va a la BD* "Acá te van: proyecto1, proyecto2..."
   → 200 OK + [{...}, {...}]

3. VOS: "Ahora creame uno nuevo"
   → POST /proyectos + {nombre: "Proyecto X"}

4. SERVIDOR: *Valida* *Guarda en BD* "Listo, te lo creé"
   → 201 Created + {id: 5, nombre: "Proyecto X"}
```

**En resumen:** El cliente es el que PIDE, el servidor es el que DA. Como en un bar: vos pedís la cerveza (cliente) y el barman te la sirve (servidor).

---

# 2. BACKEND Y SERVIDORES

## 2.1 Backend / Frontend - La diferencia

**En criollo:** Backend es lo que NO se ve, Frontend es lo que SÍ se ve.

### Backend (El Detrás de Escena)
**¿Qué es?:** Todo lo que pasa en el servidor, lo que el usuario no ve.

**¿De qué se encarga?:**
- 🧠 La lógica del negocio ("¿este usuario puede hacer esto?")
- 💾 Guardar y traer datos de la base de datos
- 🔐 Seguridad y autenticación
- ⚙️ Procesar información
- 📡 Las APIs

**Tecnologías:**
- Python (FastAPI, Django, Flask)
- Node.js (Express)
- Java (Spring)
- Bases de datos (PostgreSQL, MongoDB, SQLite)

**Ejemplo del TP4 (backend):**
```python
@app.post("/proyectos")
async def crear_proyecto(data: ProyectoCreate):
    # Esto pasa en el servidor, el usuario no lo ve:
    if nombre_existe(data.nombre):  # Validación
        raise HTTPException(409)
    
    proyecto_id = guardar_en_bd(data)  # Guarda en BD
    enviar_email_notificacion()         # Manda email
    
    return {"id": proyecto_id}
```

### Frontend (La Cara Visible)
**¿Qué es?:** Todo lo que el usuario VE e INTERACTÚA en su navegador.

**¿De qué se encarga?:**
- 🎨 Diseño visual (colores, botones, layout)
- 🖱️ Interactividad (clicks, formularios)
- 📱 Experiencia de usuario
- 🔄 Mostrar los datos de forma linda
- 📡 Consumir las APIs del backend

**Tecnologías:**
- HTML (estructura)
- CSS (estilos)
- JavaScript (interactividad)
- React, Vue, Angular (frameworks)

**Ejemplo frontend (hipotético para nuestro TP4):**
```javascript
// Esto corre en el navegador del usuario
function ProyectosList() {
  const [proyectos, setProyectos] = useState([]);
  
  // Pide datos al backend
  useEffect(() => {
    fetch('http://localhost:8000/proyectos')
      .then(res => res.json())
      .then(data => setProyectos(data));
  }, []);
  
  // Muestra los datos al usuario
  return (
    <div>
      <h1>Mis Proyectos</h1>
      {proyectos.map(p => (
        <div key={p.id}>
          <h3>{p.nombre}</h3>
          <p>{p.descripcion}</p>
        </div>
      ))}
    </div>
  );
}
```

**La arquitectura completa:**
```
┌─────────────────────────────────────────────────────┐
│                    FRONTEND                         │
│              (Lo que el usuario VE)                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │   HTML   │  │   CSS    │  │    JS    │         │
│  │ Estructura│  │ Estilos  │  │  (React) │         │
│  └──────────┘  └──────────┘  └──────────┘         │
│                        │                            │
│              "Dame datos" (HTTP)                    │
└────────────────────────┼──────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│                    BACKEND                          │
│            (Lo que el usuario NO ve)                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │ FastAPI  │  │  Python  │  │  SQLite  │         │
│  │  (API)   │──│  (Logic) │──│   (BD)   │         │
│  └──────────┘  └──────────┘  └──────────┘         │
└─────────────────────────────────────────────────────┘
```

**Analogía:** 
- **Frontend** = El mozo del restaurante (te muestra el menú, toma tu pedido, te sirve)
- **Backend** = La cocina (prepara la comida, guarda ingredientes, tiene las recetas)

---

## 2.2 Frameworks

**¿Qué son?**
Un framework es como comprar una casa ya hecha en vez de construirla ladrillo por ladrillo. Te da la estructura base y vos solo agregás tus cosas.

**¿Por qué usarlos?**
Porque no tiene sentido reinventar la rueda. Ya hay gente que resolvió los problemas comunes (ruteo, seguridad, conexión a BD), vos solo usás sus soluciones.

**Ventajas:**
- ⏱️ Ahorrás BANDA de tiempo
- 🛡️ Seguridad ya implementada
- 📚 Documentación y comunidad
- 🏗️ Buenas prácticas incluidas
- 🐛 Menos bugs

**Frameworks populares de Backend:**

| Framework  | Lenguaje   | Onda                                 |
|------------|------------|--------------------------------------|
| **FastAPI**| Python     | Moderno, rápido, fácil (el nuestro)|
| **Django** | Python     | Completo, viene con TODO             |
| **Flask**  | Python     | Minimalista, vos elegís qué agregar  |
| **Express**| Node.js    | El más usado en JavaScript           |
| **Spring** | Java       | Para empresas grandes                |

**Comparación real:**

**Sin framework (Python puro):**
```python
import socket
import json

# Configurar socket TCP
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.bind(('0.0.0.0', 8000))
sock.listen(5)

while True:
    conn, addr = sock.accept()
    # Parsear HTTP manualmente
    # Rutear URLs manualmente
    # Serializar JSON manualmente
    # ... 200 líneas más de código aburrido
```

**Con FastAPI:**
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"mensaje": "Hola!"}

# Listo, ya tenés:
# - Servidor corriendo
# - Ruteo automático
# - Serialización JSON
# - Validación
# - Documentación interactiva
# Todo en 6 líneas
```

**En resumen:** Los frameworks son como usar un microondas en vez de prender fuego con palitos.

---

## 2.3 FastAPI - Nuestro framework

**¿Qué es?**
Es el framework que usamos en los TPs. Es moderno, rápido y fácil de aprender. Fue creado en 2018 por un desarrollador colombiano y ya es súper popular.

**¿Por qué es tan copado?**
1. **Rápido de usar:** Menos código para hacer más cosas
2. **Rápido de ejecutar:** Tan veloz como Node.js o Go
3. **Documentación gratis:** Te genera Swagger automáticamente
4. **Validación automática:** Si mandás datos mal, te lo dice solo
5. **Async:** Puede manejar muchas peticiones a la vez
6. **Type hints:** Usa las anotaciones de Python para validar

**Estructura básica (como en el TP4):**
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

# 1. Crear la app
app = FastAPI(title="Mi API Piola")

# 2. Definir modelos (qué datos espero)
class Proyecto(BaseModel):
    nombre: str
    descripcion: str

# 3. Definir endpoints
@app.get("/proyectos")
async def listar_proyectos():
    return [{"id": 1, "nombre": "Proyecto 1"}]

@app.post("/proyectos", status_code=201)
async def crear_proyecto(proyecto: Proyecto):
    # FastAPI valida automáticamente que tenga nombre y descripcion
    return {"id": 1, **proyecto.dict()}
```

**Los decoradores mágicos:**
```python
@app.get("/ruta")      # Para leer datos
@app.post("/ruta")     # Para crear algo
@app.put("/ruta")      # Para actualizar
@app.delete("/ruta")   # Para borrar
@app.on_event("startup") # Cuando arranca el server
```

**Lo mejor:** Cuando corrés el server, entrás a `/docs` y tenés una interfaz para probar todo sin escribir código.

---

## 2.4 Uvicorn - El servidor

**¿Qué es?**
Es el programa que ejecuta tu aplicación FastAPI. Sin Uvicorn, FastAPI es solo código que no hace nada.

**Analogía:** FastAPI es el auto, Uvicorn es el motor que lo hace andar.

**¿Qué hace?**
- Levanta el servidor web
- Escucha peticiones HTTP
- Se las pasa a FastAPI
- Devuelve las respuestas
- Maneja miles de conexiones simultáneas

**La relación:**
```
Uvicorn (Motor)  →  Ejecuta  →  FastAPI (App)
```

**Cómo lo usamos:**
```bash
# Comando básico
uvicorn main:app --reload

# Desglose:
# main      → archivo main.py
# app       → variable "app = FastAPI()"
# --reload  → recarga cuando guardás cambios
```

**Opciones útiles:**
```bash
# Cambiar el puerto (por defecto es 8000)
uvicorn main:app --port 3000

# Que se pueda acceder desde otras computadoras
uvicorn main:app --host 0.0.0.0

# Para producción (sin --reload)
uvicorn main:app

# Con múltiples workers (para más tráfico)
uvicorn main:app --workers 4
```

**En el TP4:**
```python
# Al final de main.py
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

**Diagrama:**
```
Terminal: uvicorn main:app --reload
     │
     ▼
┌────────────────┐
│    Uvicorn     │ ← El motor (servidor ASGI)
│  Escucha en    │
│  Port 8000     │
└────────┬───────┘
         │ Ejecuta
         ▼
┌────────────────┐
│    FastAPI     │ ← Tu aplicación
│   (main.py)    │
│  /proyectos    │
│  /tareas       │
└────────────────┘
```

---

## 2.5 Base de datos y ORM

### Base de Datos

**¿Qué es?**
Imaginate un Excel gigante ultra organizado donde guardás todos tus datos de forma permanente. Eso es una base de datos.

**¿Por qué no usar archivos .txt?**
Porque las bases de datos te dan:
- 🔍 Búsquedas súper rápidas
- 🔒 Seguridad (permisos, encriptación)
- 🔗 Relaciones entre datos (proyectos → tareas)
- 💪 Manejo de muchos usuarios a la vez
- 🛡️ Protección contra pérdida de datos

**Tipos principales:**

**1. Relacionales (SQL)** - Como planillas conectadas
- PostgreSQL (la más usada profesionalmente)
- MySQL (para sitios web)
- SQLite (la que usamos nosotros, súper simple)

**2. No relacionales (NoSQL)** - Más flexibles
- MongoDB (documentos JSON)
- Redis (clave-valor, súper rápido)
- Cassandra (para datos masivos)

**En nuestro TP4 (SQLite):**
```sql
-- Tabla de proyectos
CREATE TABLE proyectos (
    id INTEGER PRIMARY KEY,
    nombre TEXT NOT NULL UNIQUE,
    descripcion TEXT,
    fecha_creacion TEXT NOT NULL
);

-- Tabla de tareas (relacionada con proyectos)
CREATE TABLE tareas (
    id INTEGER PRIMARY KEY,
    descripcion TEXT NOT NULL,
    proyecto_id INTEGER NOT NULL,
    estado TEXT NOT NULL,
    prioridad TEXT NOT NULL,
    FOREIGN KEY (proyecto_id) REFERENCES proyectos(id)
    -- ↑ Esto conecta tareas con proyectos
);
```

### ORM (Object-Relational Mapping)

**¿Qué es?**
Es una herramienta que te deja trabajar con la base de datos usando objetos de Python en vez de escribir SQL a mano.

**¿Por qué es copado?**
- 🐍 Escribís Python, no SQL
- 🛡️ Previene ataques SQL injection
- 🔄 Podés cambiar de BD fácilmente
- 📖 Código más legible

**Comparación:**

**Sin ORM (SQL crudo):**
```python
cursor.execute("""
    INSERT INTO proyectos (nombre, descripcion, fecha_creacion)
    VALUES (?, ?, ?)
""", (nombre, descripcion, fecha))

# Es feo, propenso a errores, y mezcla SQL con Python
```

**Con ORM (ejemplo SQLAlchemy):**
```python
proyecto = Proyecto(
    nombre="Mi Proyecto",
    descripcion="Descripción",
    fecha_creacion=datetime.now()
)
db.add(proyecto)
db.commit()

# Todo Python, súper limpio
```

**ORMs populares en Python:**
- **SQLAlchemy:** El más completo y poderoso
- **Django ORM:** Viene integrado con Django
- **Tortoise ORM:** Para código asíncrono
- **Peewee:** Ligero y simple

**Nota:** En el TP4 no usamos ORM, escribimos SQL directo para entender cómo funciona por dentro. En proyectos reales se usa ORM casi siempre.

---

## 2.6 Rutas, Modelos y Controladores

**¿Qué son?**
Son las tres partes principales de cómo organizamos el código en una API. Es como separar tu placard en camisas, pantalones y zapatillas.

### 1. Rutas (Routes)
**¿Qué son?:** Las URLs de tu API, los "caminos" que se pueden acceder.

```python
# Ejemplos del TP4
@app.get("/proyectos")           # Ruta para listar
@app.post("/proyectos")          # Ruta para crear
@app.get("/proyectos/{id}")      # Ruta con parámetro
@app.delete("/tareas/{id}")      # Otra ruta
```

### 2. Modelos (Models)
**¿Qué son?:** Definen la estructura de tus datos y las reglas de validación.

```python
# Modelo del TP4
class ProyectoCreate(BaseModel):
    nombre: str = Field(..., min_length=1)
    descripcion: Optional[str] = None
    
    @validator('nombre')
    def nombre_no_vacio(cls, v):
        if not v.strip():
            raise ValueError('El nombre no puede estar vacío')
        return v.strip()

# Este modelo dice:
# - nombre es obligatorio y mínimo 1 caracter
# - descripcion es opcional
# - nombre no puede ser solo espacios
```

### 3. Controladores (Controllers)
**¿Qué son?:** La lógica, lo que realmente HACE cada ruta.

```python
# Controlador
@app.post("/proyectos", response_model=Proyecto)
async def crear_proyecto(data: ProyectoCreate):
    # Lógica de negocio
    if nombre_proyecto_existe(data.nombre):
        raise HTTPException(409, "Ya existe ese nombre")
    
    # Guardar en BD
    proyecto_id = crear_proyecto_db(data)
    
    # Devolver resultado
    return obtener_proyecto(proyecto_id)
```

**Cómo fluye todo:**
```
1. Request llega → /proyectos (RUTA)
           │
           ▼
2. FastAPI valida con → ProyectoCreate (MODELO)
           │
           ▼
3. Ejecuta la función → crear_proyecto() (CONTROLADOR)
           │
           ▼
4. Guarda en BD
           │
           ▼
5. Devuelve respuesta
```

**Arquitectura visual:**
```
Petición HTTP
   │
   ▼
┌──────────┐
│  RUTA    │ ← @app.post("/proyectos")
└────┬─────┘
     │
     ▼
┌──────────────┐
│ CONTROLADOR  │ ← async def crear_proyecto()
│  (Lógica)    │    - Valida
└────┬─────────┘    - Procesa
     │              - Guarda
     ▼
┌──────────────┐
│   MODELO     │ ← class ProyectoCreate(BaseModel)
│ (Validación) │    - Verifica tipos
└────┬─────────┘    - Aplica reglas
     │
     ▼
┌──────────────┐
│   DATABASE   │ ← SQLite
└──────────────┘
```

---

## 2.7 Variables de entorno (.env)

**¿Qué son?**
Un archivo secreto donde guardás configuraciones importantes (contraseñas, claves, URLs) que NO querés subir a GitHub.

**¿Por qué son importantes?**
Imaginate que subís tu código a GitHub con tu contraseña de la base de datos adentro. Cualquiera podría verla y hackear tu BD. Con `.env` eso no pasa.

**Ejemplo de archivo .env:**
```bash
# .env (este archivo NO se sube a Git)
DATABASE_URL=postgresql://usuario:password123@localhost/mibd
API_KEY=abc123xyz789supersecreta
SECRET_KEY=mi-clave-para-tokens-jwt
DEBUG=True
PORT=8000
ENVIRONMENT=development
```

**Cómo usarlo en Python:**
```bash
# 1. Instalar la librería
pip install python-dotenv
```

```python
# 2. En tu main.py
from dotenv import load_dotenv
import os

# Cargar las variables del archivo .env
load_dotenv()

# Ahora podés accederlas
DATABASE_URL = os.getenv("DATABASE_URL")
API_KEY = os.getenv("API_KEY")
SECRET_KEY = os.getenv("SECRET_KEY", "default-si-no-existe")

print(f"Conectando a: {DATABASE_URL}")
```

**MUY IMPORTANTE - En .gitignore:**
```bash
# .gitignore
.env
*.env
.env.local
.env.production

# Esto hace que Git ignore estos archivos
# y NO se suban a GitHub
```

**Para el TP4 (ejemplo):**
```bash
# .env
DATABASE_NAME=tareas.db
ENVIRONMENT=development
LOG_LEVEL=DEBUG
```

```python
# main.py
import os
from dotenv import load_dotenv

load_dotenv()

DB_NAME = os.getenv("DATABASE_NAME", "tareas.db")
ENV = os.getenv("ENVIRONMENT", "development")

if ENV == "development":
    print("🔧 Modo desarrollo activado")
```

**Regla de oro:** Passwords, claves API, tokens = SIEMPRE en .env, NUNCA en el código.

---

## 2.8 CORS - El guardián del navegador

**¿Qué es CORS?**
CORS (Cross-Origin Resource Sharing) es como un guardia de seguridad que vive en tu navegador y decide qué sitios web pueden hablar con tu API.

**El problema que resuelve:**
Por seguridad, tu navegador NO permite que `www.sitio-malo.com` haga peticiones a `www.tu-banco.com` sin permiso. Si no existiera esto, cualquier página podría robarte datos.

**¿Cuándo te aparece?**
Cuando tu frontend (ej: React en `localhost:3000`) intenta hablar con tu backend (FastAPI en `localhost:8000`):

```
❌ ERROR en la consola del navegador:
"Access to fetch at 'http://localhost:8000/proyectos' from origin 
'http://localhost:3000' has been blocked by CORS policy"
```

**¿Por qué pasa?**
Porque `localhost:3000` (frontend) y `localhost:8000` (backend) son **orígenes diferentes** (diferente puerto = diferente origen).

**La solución en FastAPI:**
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# Configurar CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",  # Tu frontend React
        "http://localhost:5173",  # Vite
        "https://mi-app.com"      # Producción
    ],
    allow_credentials=True,
    allow_methods=["*"],  # Todos los métodos (GET, POST, etc)
    allow_headers=["*"],  # Todos los headers
)

# Ahora tu frontend puede hacer peticiones sin drama
```

**Para desarrollo (permitir todo):**
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # ⚠️ SOLO EN DESARROLLO
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Diagrama del problema:**
```
Frontend                        Backend
localhost:3000                  localhost:8000
     │                               │
     │  "Dame los proyectos"         │
     │ ────────────────────────────> │
     │                               │
     │   ❌ "No tenés permiso"       │
     │   (Bloqueado por CORS)        │
     │ <──────────────────────────── │
```

**Con CORS configurado:**
```
Frontend                        Backend
localhost:3000                  localhost:8000
     │                               │
     │  "Dame los proyectos"         │
     │ ────────────────────────────> │
     │                               │
     │  ✅ [lista de proyectos]      │
     │ <──────────────────────────── │
```

**En resumen:** CORS es el guardia que pregunta "¿Este sitio tiene permiso para hablar conmigo?". Si no configurás CORS, tu frontend no puede usar tu API.

---

## 2.9 Arquitectura Cliente-Servidor

**¿Qué es?**
Es el modelo más común en internet: una computadora (cliente) pide cosas a otra computadora (servidor).

**Los roles:**

**Cliente:**
- 📱 Pide servicios/datos
- 👁️ Muestra info al usuario
- 🖱️ Captura interacciones
- Ejemplos: navegador, app móvil, Postman

**Servidor:**
- 🧠 Procesa peticiones
- 💾 Gestiona datos
- 🔐 Aplica seguridad
- 📡 Responde con resultados

**Características:**
- **Muchos clientes → Un servidor:** Miles de usuarios usando la misma API
- **Separación clara:** Frontend y backend independientes
- **Escalabilidad:** Podés agregar más servidores si crece el tráfico

**Diagrama completo:**
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Cliente 1  │     │  Cliente 2  │     │  Cliente 3  │
│  (Chrome)   │     │  (Firefox)  │     │  (App iOS)  │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       │        Peticiones HTTP (JSON)         │
       └───────────────────┼───────────────────┘
                           │
                           ▼
                  ┌────────────────┐
                  │   SERVIDOR     │
                  │   (FastAPI)    │
                  │                │
                  │  - Procesa     │
                  │  - Valida      │
                  │  - Responde    │
                  └────────┬───────┘
                           │
                           ▼
                  ┌────────────────┐
                  │  Base de Datos │
                  │    (SQLite)    │
                  └────────────────┘
```

**Ventajas:**
- ✅ Cada parte hace lo suyo (especialización)
- ✅ Múltiples clientes usan el mismo backend
- ✅ Fácil de mantener y actualizar
- ✅ Escalable

---

## 2.10 JSON Schema

**¿Qué es?**
Es como un contrato que describe la estructura de un JSON. Define qué campos debe tener, qué tipo de datos, cuáles son obligatorios, etc.

**¿Para qué sirve?**
- ✅ Documentar APIs (otros saben qué mandar)
- ✅ Validar datos automáticamente
- ✅ Generar código automáticamente
- ✅ Crear formularios dinámicos

**Ejemplo:**

**JSON normal:**
```json
{
  "nombre": "Proyecto Web",
  "descripcion": "E-commerce",
  "prioridad": "alta"
}
```

**JSON Schema que lo describe:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "nombre": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200,
      "description": "Nombre del proyecto"
    },
    "descripcion": {
      "type": "string",
      "description": "Descripción opcional"
    },
    "prioridad": {
      "type": "string",
      "enum": ["baja", "media", "alta"],
      "description": "Nivel de prioridad"
    }
  },
  "required": ["nombre", "prioridad"]
}
```

**En FastAPI:**
FastAPI genera JSON Schema automáticamente desde tus modelos Pydantic:

```python
class Proyecto(BaseModel):
    nombre: str = Field(..., min_length=1, max_length=200)
    descripcion: Optional[str] = None
    prioridad: Literal["baja", "media", "alta"]

# FastAPI convierte esto automáticamente a JSON Schema
# y lo muestra en /docs
```

**¿Dónde lo ves?**
Cuando vas a `http://localhost:8000/docs` en FastAPI, toda esa documentación interactiva se genera desde JSON Schema.

---

# 3. FRONTEND Y CONSUMO DE APIS

## 3.1 Frontend

**¿Qué es?**
Es la parte "de adelante" de una aplicación, todo lo que el usuario VE y con lo que INTERACTÚA. Es la cara visible de tu app.

**¿De qué se encarga?**
- 🎨 Diseño visual (colores, fuentes, layout)
- 🖱️ Interactividad (botones, formularios, animaciones)
- 📱 Responsividad (que se vea bien en celular, tablet, PC)
- 🔄 Mostrar datos del backend
- ✨ Experiencia de usuario (UX)

**Las tres tecnologías base:**

**1. HTML** - La estructura
```html
<!-- Define QUÉ hay en la página -->
<div>
  <h1>Mis Proyectos</h1>
  <ul>
    <li>Proyecto 1</li>
    <li>Proyecto 2</li>
  </ul>
  <button>Crear Nuevo</button>
</div>
```

**2. CSS** - Los estilos
```css
/* Define CÓMO se ve */
h1 {
  color: blue;
  font-size: 24px;
}

button {
  background-color: green;
  padding: 10px 20px;
  border-radius: 5px;
}
```

**3. JavaScript** - La lógica
```javascript
// Define QUÉ HACE cuando interactuás
button.addEventListener('click', () => {
  alert('¡Creando proyecto!');
  fetch('http://localhost:8000/proyectos', {
    method: 'POST',
    body: JSON.stringify({nombre: 'Nuevo'})
  });
});
```

**Analogía:**
- HTML = Los huesos de una casa (paredes, puertas, ventanas)
- CSS = La pintura y decoración
- JavaScript = La electricidad y plomería (lo que hace que funcione)

**Frameworks modernos:**
En vez de escribir HTML/CSS/JS puro, hoy se usan frameworks como:
- **React** (el más popular, de Facebook)
- **Vue** (fácil de aprender)
- **Angular** (completo, de Google)
- **Svelte** (nuevo y rápido)

---

## 3.2 React - El framework más usado

**¿Qué es?**
React es una librería de JavaScript para construir interfaces de usuario. La creó Facebook y hoy la usan Netflix, Instagram, WhatsApp Web, y miles más.

**Conceptos principales:**

### 1. Componentes
Son como bloques de LEGO reutilizables. En vez de un HTML gigante, hacés pedacitos que podés usar en varios lados.

```javascript
// Componente de un proyecto
function ProyectoCard({ nombre, descripcion }) {
  return (
    <div className="proyecto-card">
      <h3>{nombre}</h3>
      <p>{descripcion}</p>
      <button>Ver tareas</button>
    </div>
  );
}

// Lo usás así (podés usarlo 100 veces)
<ProyectoCard nombre="Proyecto Web" descripcion="E-commerce" />
<ProyectoCard nombre="App Mobile" descripcion="Fitness" />
```

### 2. Props
Son como los parámetros que le pasás a una función. Le mandás datos a un componente.

```javascript
function Saludo(props) {
  return <h1>Hola, {props.nombre}!</h1>;
}

// Uso
<Saludo nombre="Juan" />  // Muestra: "Hola, Juan!"
<Saludo nombre="María" /> // Muestra: "Hola, María!"
```

### 3. Estado (State)
Son variables que cuando cambian, React actualiza automáticamente lo que se muestra.

```javascript
import { useState } from 'react';

function Contador() {
  const [numero, setNumero] = useState(0);  // Estado
  
  return (
    <div>
      <p>Contador: {numero}</p>
      <button onClick={() => setNumero(numero + 1)}>
        Sumar
      </button>
    </div>
  );
}

// Cada vez que clickeás, el número se actualiza automágicamente
```

### 4. Hooks
Son funciones especiales de React que te dan superpoderes.

**Los más usados:**

```javascript
import { useState, useEffect } from 'react';

function ListaProyectos() {
  // useState: para manejar datos que cambian
  const [proyectos, setProyectos] = useState([]);
  const [cargando, setCargando] = useState(true);
  
  // useEffect: para hacer algo cuando el componente aparece
  useEffect(() => {
    // Pedir datos al backend cuando el componente carga
    fetch('http://localhost:8000/proyectos')
      .then(res => res.json())
      .then(data => {
        setProyectos(data);
        setCargando(false);
      });
  }, []); // [] = solo se ejecuta una vez
  
  if (cargando) {
    return <p>Cargando...</p>;
  }
  
  return (
    <ul>
      {proyectos.map(p => (
        <li key={p.id}>{p.nombre}</li>
      ))}
    </ul>
  );
}
```

**Ejemplo completo para nuestro TP4:**
```javascript
import { useState, useEffect } from 'react';

function AppProyectos() {
  const [proyectos, setProyectos] = useState([]);
  const [nuevoNombre, setNuevoNombre] = useState('');
  
  // Cargar proyectos al inicio
  useEffect(() => {
    cargarProyectos();
  }, []);
  
  const cargarProyectos = async () => {
    const res = await fetch('http://localhost:8000/proyectos');
    const data = await res.json();
    setProyectos(data);
  };
  
  const crearProyecto = async () => {
    await fetch('http://localhost:8000/proyectos', {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({nombre: nuevoNombre})
    });
    cargarProyectos(); // Recargar lista
    setNuevoNombre(''); // Limpiar input
  };
  
  return (
    <div>
      <h1>Mis Proyectos</h1>
      
      {/* Formulario para crear */}
      <input 
        value={nuevoNombre}
        onChange={(e) => setNuevoNombre(e.target.value)}
        placeholder="Nombre del proyecto"
      />
      <button onClick={crearProyecto}>Crear</button>
      
      {/* Lista de proyectos */}
      <ul>
        {proyectos.map(p => (
          <li key={p.id}>
            {p.nombre} - {p.descripcion}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 3.3 Fetch API / Axios

**¿Qué son?**
Son las herramientas para que tu frontend hable con el backend. Son como el cartero que lleva mensajes de un lado a otro.

### Fetch API (viene incluida en los navegadores)

**Características:**
- ✅ Nativa (no necesitás instalar nada)
- ✅ Basada en Promises
- ⚠️ Un poco verbosa
- ⚠️ No convierte errores HTTP a excepciones automáticamente

**Ejemplo GET:**
```javascript
// Obtener proyectos
fetch('http://localhost:8000/proyectos')
  .then(response => response.json())  // Convertir a JSON
  .then(data => {
    console.log(data);  // Hacer algo con los datos
  })
  .catch(error => {
    console.error('Error:', error);
  });

// Con async/await (más limpio)
async function obtenerProyectos() {
  try {
    const response = await fetch('http://localhost:8000/proyectos');
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error('Error:', error);
  }
}
```

**Ejemplo POST:**
```javascript
async function crearProyecto(nombre, descripcion) {
  try {
    const response = await fetch('http://localhost:8000/proyectos', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        nombre: nombre,
        descripcion: descripcion
      })
    });
    
    if (!response.ok) {
      throw new Error('Error al crear proyecto');
    }
    
    const nuevoProyecto = await response.json();
    console.log('Proyecto creado:', nuevoProyecto);
  } catch (error) {
    console.error('Error:', error);
  }
}
```

### Axios (librería externa)

**Características:**
- ✅ Más fácil de usar
- ✅ Convierte JSON automáticamente
- ✅ Maneja errores mejor
- ⚠️ Necesitás instalarlo (`npm install axios`)

**Mismo ejemplo con Axios:**
```javascript
import axios from 'axios';

// GET
async function obtenerProyectos() {
  try {
    const response = await axios.get('http://localhost:8000/proyectos');
    console.log(response.data);  // Ya es JSON!
  } catch (error) {
    console.error('Error:', error.message);
  }
}

// POST
async function crearProyecto(nombre, descripcion) {
  try {
    const response = await axios.post('http://localhost:8000/proyectos', {
      nombre: nombre,
      descripcion: descripcion
    });
    console.log('Creado:', response.data);
  } catch (error) {
    if (error.response) {
      // El servidor respondió con un código de error
      console.error('Error del servidor:', error.response.data);
    }
  }
}

// DELETE
async function eliminarProyecto(id) {
  await axios.delete(`http://localhost:8000/proyectos/${id}`);
}

// PUT
async function actualizarProyecto(id, datos) {
  await axios.put(`http://localhost:8000/proyectos/${id}`, datos);
}
```

**Comparación:**

| Aspecto      | Fetch                          | Axios                     |
|--------------|--------------------------------|---------------------------|
| Instalación  | ✅ Ya incluido                 | npm install axios         |
| Sintaxis     | Más verbosa                    | ✅ Más simple             |
| JSON auto    | ❌ Hay que llamar `.json()`    | ✅ Automático             |
| Errores      | No lanza error en 404, 500     | ✅ Lanza error automático |
| Timeouts     | ❌ No tiene                    | ✅ Configurable           |

**Recomendación:** Para proyectos grandes usá Axios, para cosas simples Fetch está bien.

---

## 3.4 Estado de carga y error

**¿Qué es?**
Cuando pedís datos a una API, pasan tres cosas posibles:
1. ⏳ **Cargando** (loading): Esperando respuesta
2. ✅ **Éxito** (success): Todo salió bien
3. ❌ **Error** (error): Algo falló

Tenés que manejar los 3 casos para dar buena experiencia al usuario.

**Ejemplo completo con React:**
```javascript
import { useState, useEffect } from 'react';

function ListaProyectos() {
  // Estados
  const [proyectos, setProyectos] = useState([]);
  const [cargando, setCargando] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    cargarProyectos();
  }, []);
  
  const cargarProyectos = async () => {
    try {
      // 1. Empezar a cargar
      setCargando(true);
      setError(null);
      
      // 2. Hacer la petición
      const response = await fetch('http://localhost:8000/proyectos');
      
      if (!response.ok) {
        throw new Error(`Error: ${response.status}`);
      }
      
      const data = await response.json();
      
      // 3. Éxito!
      setProyectos(data);
      
    } catch (err) {
      // 4. Hubo un error
      setError(err.message);
    } finally {
      // 5. Terminar de cargar (pase lo que pase)
      setCargando(false);
    }
  };
  
  // Mostrar lo apropiado según el estado
  if (cargando) {
    return <div>⏳ Cargando proyectos...</div>;
  }
  
  if (error) {
    return (
      <div>
        ❌ Error: {error}
        <button onClick={cargarProyectos}>Reintentar</button>
      </div>
    );
  }