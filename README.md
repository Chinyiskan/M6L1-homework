# 🍦 FrostyLab API — Home Challenge

Continuamos donde lo dejamos en clase.
El servidor ya funciona. Tu trabajo es agregar rutas nuevas en `routes/sabores.js`.

**No toques las rutas que ya funcionan — solo agrega las nuevas debajo.**

---

## Paso 1 — Arranca el servidor

Abre la terminal en VS Code y corre:

```
pnpm dev
```

Si ves esto, todo está listo:

```
FrostyLab API corriendo en http://localhost:3000
```

---

## Paso 2 — Tus tickets

Todo lo que tienes que completar está en `routes/sabores.js`.
Agrega cada ruta nueva debajo de las que ya tienes.

| Ticket | Ruta | Qué debe devolver |
|--------|------|-------------------|
| 1 | `GET /sabores/disponibles` | Solo los sabores donde `disponible` es `true` |
| 2 | `GET /sabores/precio-maximo` | El sabor más caro del menú |
| 3 | `GET /sabores/:id` | El sabor con ese id — si no lo terminaste en clase, aquí va |
| 🔥 Bonus | `GET /sabores/buscar?nombre=mango` | El sabor cuyo nombre contenga lo que se busca |

---

## Paso 3 — Prueba cada ticket

Agrega estas líneas al final de tu `test.http` y prueba cada una después de completar el ticket:

```
### TICKET 1 — Solo sabores disponibles
GET http://localhost:3000/sabores/disponibles

### TICKET 2 — Sabor más caro
GET http://localhost:3000/sabores/precio-maximo

### TICKET 3 — Buscar por ID
GET http://localhost:3000/sabores/3

### BONUS — Buscar por nombre
GET http://localhost:3000/sabores/buscar?nombre=mango
```

---

## Pistas por ticket

**Ticket 1** — Ya usaste `.filter()` en Fase 1. Aquí es lo mismo:
filtra el array `sabores` donde `disponible === true` y responde con ese resultado.

**Ticket 2** — Ya usaste `.reduce()` en Fase 1. Úsalo para quedarte
con el objeto que tenga el `precio` más alto y respóndelo con `res.json()`.

**Ticket 3** — El id llega como texto en `req.params.id`.
Conviértelo a número con `parseInt()` antes de buscar con `.find()`.
Si no existe, responde con `res.status(404).json({ error: "No encontrado" })`.

**Bonus** — El texto buscado llega en `req.query.nombre`.
Úsalo con `.find()` para buscar un sabor cuyo nombre lo incluya.
Pista: los strings tienen un método llamado `.includes()` que puede ayudarte.

---

## Estructura del proyecto

```
frostylab-api/
├── server.js          → no tocar
├── routes/
│   └── sabores.js     → aquí van tus tickets nuevos ✏️
├── data/
│   └── menu.js        → no tocar
├── test.http          → agrega las peticiones nuevas al final ✏️
└── package.json
```

> Recuerda: las rutas con nombre fijo como `/disponibles` y `/precio-maximo`
> deben ir **antes** de `/:id` en el archivo — si no, Express las confunde
> con un id y nunca las alcanza.