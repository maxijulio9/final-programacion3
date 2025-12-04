**Valor: 100 puntos**
**Entrega: proyecto subido al repositorio de cada alumno + capturas de pantalla
funcionando**
Enunciado: “APP de Gestión de Tareas Universitarias” (TodoUni)
Debes crear una aplicación móvil con Ionic/Angular que permita gestionar tareas de la
universidad (exámenes, trabajos prácticos, lecturas, etc.).
### Requisitos funcionales (obligatorios)
1. **Pantallas mínimas** (usa Ionic tabs o menú lateral, tú eliges):
- Home (lista de tareas)
- Nueva tarea (formulario)
- Detalle/Editar tarea
2. **Modelo de tarea** (objeto JSON):
```json
{
&quot;id&quot;: 1,
&quot;titulo&quot;: &quot;Examen de Física II&quot;,
&quot;materia&quot;: &quot;Física II&quot;,
&quot;fechaVencimiento&quot;: &quot;2025-12-15&quot;,
&quot;prioridad&quot;: &quot;alta&quot;, // alta | media | baja
&quot;completada&quot;: false,
&quot;descripcion&quot;: &quot;Repasar capítulos 8 al 12&quot;
}
```
3. **Backend con json-server**
- Crea un archivo `db.json` con al menos 5 tareas de ejemplo.
- Levanta json-server en el puerto 3000:
```bash
npx json-server --watch db.json --port 3000
```
4. **Funcionalidades requeridas**
- [25 pts] Listar todas las tareas en Home con prioridad coloreada:
- alta → rojo
- media → naranja
- baja → verde
- [15 pts] Poder marcar/desmarcar como completada (tachado y checkbox)
- [20 pts] Formulario para crear nueva tarea (validación obligatoria de título, materia y
fecha)
- [15 pts] Ver detalle de tarea y poder editarla (misma pantalla o modal)
- [15 pts] Borrar tarea con confirmación (AlertController)
- [10 pts] Ordenar la lista por fecha de vencimiento (más próxima primero)
### Requisitos técnicos

- Usar **Ionic 7+** con **Angular standalone components** (recomendado) o módulos
tradicionales.
- Consumir la API con **HttpClient** (GET, POST, PUT, DELETE).
- Usar **Reactive Forms** para el formulario.
- Usar **Ionic Storage** o **localStorage** NO está permitido (todo debe venir del json-
server).
- Código limpio, bien comentado y con buenas prácticas.
### Estructura mínima esperada del proyecto
```
src/
├── app/
│ ├── models/task.model.ts
│ ├── services/task.service.ts
│ ├── pages/
│ │ ├── home/
│ │ ├── task-form/
│ │ └── task-detail/
│ └── app.component.html (tabs o sidemenu)
db.json
```
### Entrega (subir a su repo Gitlab/Github/o cualquier otro) y mandar por mail a los
docentes.
1. Todo el proyecto Ionic funcional
2. Archivo `db.json`
3. README.md con:
- Instrucciones para ejecutar json-server
- Instrucciones para correr la app (`ionic serve`)
- Capturas de pantalla de las 3 pantallas funcionando
### Puntos extra (máximo +15 pts)
- [+5] Filtro por materia o por completada/incompleta
- [+5] Notificación toast al crear/borrar tarea
- [+5] Diseño bonito con Ionic colors personalizados y cards
### Ejemplo rápido de db.json
```json
{
&quot;tasks&quot;: [
{
&quot;id&quot;: 1,
&quot;titulo&quot;: &quot;TP Grupal Algoritmos&quot;,
&quot;materia&quot;: &quot;Algoritmos y Estructuras de Datos&quot;,
&quot;fechaVencimiento&quot;: &quot;2025-12-10&quot;,
&quot;prioridad&quot;: &quot;alta&quot;,
&quot;completada&quot;: false,
&quot;descripcion&quot;: &quot;Entrega en GitHub Classroom&quot;
},
{
&quot;id&quot;: 2,

&quot;titulo&quot;: &quot;Leer capítulo 5&quot;,
&quot;materia&quot;: &quot;Bases de Datos&quot;,
&quot;fechaVencimiento&quot;: &quot;2025-12-05&quot;,
&quot;prioridad&quot;: &quot;baja&quot;,
&quot;completada&quot;: true,
&quot;descripcion&quot;: &quot;Modelo relacional&quot;
}
// ... completar hasta 5
]
}
```
