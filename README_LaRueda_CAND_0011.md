# 🚀 La Rueda - Examen Candidato CAND_0011

Aplicación Angular desarrollada como parte del examen técnico para **La Rueda**, correspondiente al candidato **CAND_0011**.

El sistema simula un módulo de autenticación y gestión de contactos (listado, creación individual y carga masiva).  
Toda la lógica de conexión con API fue reemplazada por un **servicio simulado**, lo que permite ejecutar la aplicación sin servidor backend.

---

## 🧩 Tecnologías usadas

- Angular 11
- TypeScript
- RxJS
- HTML5 / CSS3

---

## ⚙️ Instalación y ejecución

1. Abrir una terminal dentro del proyecto.
2. Instalar dependencias:

   ```bash
   npm install
   ```

3. Ejecutar el servidor de desarrollo:

   ```bash
   ng serve
   ```

4. Abrir el navegador en:

   👉 [http://localhost:4200](http://localhost:4200)

---

## 🔐 Credenciales de acceso

| Campo       | Valor                    |
|--------------|---------------------------|
| **Email**    | `cand_0011@larueda.com`   |
| **Password** | `Password123`             |

- Si los datos son correctos → ✅ Acceso permitido  
- Si son incorrectos → ❌ Muestra el mensaje *“Credenciales incorrectas”*

---

## 📋 Funcionalidades principales

### 🔹 Login
- Valida usuario y contraseña simulados.
- Muestra mensajes de éxito o error según el caso.
- Redirige al módulo de contactos al iniciar sesión correctamente.

### 🔹 Listado de contactos
- Muestra contactos iniciales de ejemplo.
- Cargados desde el servicio `ApiService`.

### 🔹 Crear contacto
- Permite registrar un contacto nuevo.
- El contacto se agrega inmediatamente a la tabla visible.
- Muestra confirmación de éxito.

### 🔹 Carga masiva (JSON)
- Permite ingresar múltiples contactos desde un JSON.
- Ejemplo de formato:

  ```json
  {
    "rows": [
      { "nombre": "Carlos López", "celular": "3009998877", "placa": "CCC333" },
      { "nombre": "María Gómez", "celular": "3012223344", "placa": "DDD444" }
    ]
  }
  ```

- Al presionar **Cargar**, se agregan los registros a la tabla.

---

## Lógica simulada

Toda la comunicación con el backend fue reemplazada por un servicio local (`api.service.ts`) que devuelve respuestas **simuladas** con `Observables`:

- `login()` → valida credenciales y devuelve un token falso.  
- `getContacts()` → retorna contactos iniciales.  
- `createContact()` → simula creación de un nuevo registro.  
- `bulkContacts()` → simula carga masiva y agrega los datos a la lista.

Esto permite ejecutar la app sin depender de un entorno real de API.

---

## Capturas para entrega

1. Pantalla de login con credenciales incorrectas (mensaje ).  
2. Pantalla de login exitoso (mensaje ).  
3. Listado de contactos.  
4. Creación de contacto exitosa.  
5. Carga masiva completada.

---

##  Autor

**Karen Morales**  
Candidata – La Rueda  
Código: **CAND_0011**
