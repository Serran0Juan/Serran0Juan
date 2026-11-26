# ¡Hola! Soy Juan Serrano 👋

Estudiante avanzado de Ingeniería Industrial en la UTN La Plata. Me interesa planificar y mejorar operaciones con datos: inventarios, abastecimiento, planeamiento y mejora de procesos.

Vivo en Berisso, Buenos Aires. Hoy trabajo en el área de operaciones de un hospital público de La Plata (pasantía), donde armé y sigo desarrollando un sistema de gestión de mantenimiento.

---

## Sistema de gestión de mantenimiento (hospital público)

Lo armé a partir de problemas que vi trabajando en mantenimiento: pedidos que entraban por llamado, inventario repartido entre planillas y papeles, y equipos sin un historial a mano. Son tres módulos, cada uno con su demo y un recorrido guiado para entender el circuito en pocos minutos.

> **Demo con datos simulados.** Materiales, personas, sectores, fechas e indicadores son ficticios y no corresponden a ninguna institución. Lo que se carga en la demo no se guarda ni se envía.

### 1. Órdenes de trabajo

**El problema:** los pedidos de mantenimiento entraban por llamado y administración los anotaba. Había datos incompletos, órdenes que se perdían y demoras.

**Cómo lo resuelve:** cada pedido se carga por QR o desde el sistema y queda con número propio. Pasa por asignación, ejecución y informe del operario. El cierre lo confirma jefatura y el solicitante recibe una encuesta corta. Una orden se puede poner en espera con el motivo anotado, y en cualquier momento se sabe qué pedido está trabado, desde cuándo y quién lo tiene.

En uso desde septiembre de 2026. A fines de octubre: más de 55 usuarios registrados, más de 30 personas capacitadas y más de 300 órdenes registradas.

[▶ Recorrido guiado](https://www.mantenimientoludovica.com.ar/demo/ordenes/solicitante?tour=1) · [Entrar a la demo](https://www.mantenimientoludovica.com.ar/demo/ordenes)

### 2. Almacén e inventario

**El problema:** el inventario se manejaba con planillas sueltas y papeles sin un formato fijo. Los préstamos no siempre se anotaban y costaba saber qué había y dónde estaba cada cosa.

**Cómo lo resuelve:** cada material tiene su ficha con stock, ubicación y estado. Cada retiro se registra por persona, material y destino, y lo que se presta queda a nombre de quien lo retiró hasta que lo devuelve. El stock sube recién cuando el material llegó y se controló, y el sistema avisa qué hay que reponer.

[▶ Recorrido guiado](https://www.mantenimientoludovica.com.ar/demo/almacen?tour=1) · [Entrar a la demo](https://www.mantenimientoludovica.com.ar/demo/almacen)

### 3. Seguimiento de equipos (prototipo)

**El problema:** la historia de cada equipo (fallas, paradas, repuestos usados, decisiones pendientes) no estaba reunida en un solo lugar.

**Cómo lo resuelve:** cada equipo tiene su ficha técnica, con garantía y contrato, y una línea de tiempo con sus órdenes y cambios de estado. Los indicadores aparecen solo cuando hay datos suficientes, y cada equipo y ubicación tiene su QR para reportar fallas. Es un prototipo, todavía en desarrollo.

[▶ Recorrido guiado](https://www.mantenimientoludovica.com.ar/demo/equipamiento?tour=1) · [Entrar a la demo](https://www.mantenimientoludovica.com.ar/demo/equipamiento)

---

## Planificación y datos

### Pronóstico de demanda eléctrica horaria (Argentina)

Proyecto final del curso de Data Science del Programa Energía Digital 2026 (Fundación YPF + Jump Educación), hecho junto a Rodrigo Duarte. Es un modelo que pronostica la demanda eléctrica horaria del país con datos públicos de CAMMESA y temperatura.

Es un proyecto académico: no es una herramienta de CAMMESA ni está en uso.

- Error promedio de 4,1 % (enero 2025 a julio 2026), contra 9,1 % de repetir la demanda de la semana anterior.
- Limitación: en la mayoría de los días el modelo se queda corto en el valor del pico.
- Lo más difícil no fue entrenar, sino medir bien: usar solo la información que existía a la hora de pronosticar.

[Ver proyecto](ENLACE_AL_PROYECTO)

### OptiFlow Industrial (caso industrial simulado)

Plataforma que compara planes de producción de 3 líneas y 18 SKU según nivel de servicio, capacidad y costos. Incluye balanceo de línea (takt time, ley de Little) y una torre de abastecimiento con análisis ABC, stock de seguridad y recomendaciones de reposición que requieren aprobación humana.

Todos los datos son sintéticos: no representa resultados de ninguna empresa real.

[Demo](https://optiflow-industrial.vercel.app) · [Repositorio](https://github.com/Serran0Juan/optiflow-industrial)

### Panel de auditoría de calidad de datos

Audita la completitud y la calidad de carga de planillas operativas (campos sin carga, registros incompletos, calidad por usuario). Funciona completo en el navegador.

---

## Formación y experiencia

- **Pasante de Operaciones e Inventarios (Mejora de Procesos)**, hospital público de La Plata, desde 07/2025. Antes, pasante operativo de mantenimiento (11/2023 a 06/2025).
- **Beca de Investigación en Lean Manufacturing**, UTN La Plata (03/2024 a 11/2024): diseñé y facilité simulaciones de una línea de producción para estudiantes de escuelas técnicas (desperdicios, cuellos de botella, tiempos de ciclo, capacidad y Kaizen).
- **Ingeniería Industrial**, UTN FRLP: más del 80 % aprobado, fin de cursada estimado en 11/2027.
- **Certificaciones y cursos:** Google Project Management (Coursera), Data Analytics y AI Automation Avanzado (Coderhouse), Data Science + IA (Fundación YPF, 160 horas, 08/2026 a 11/2026), SAP S/4HANA (SAP Learning, en curso).

## Herramientas

Excel, Google Sheets, Power BI, Power Query, Power Automate, Tableau, Python, SQL y PostgreSQL, Git/GitHub.

---

## Proyectos para clientes

Código privado. Los hice por fuera de mi trabajo en el hospital.

- **SOLIA LP:** consultora para pequeños negocios que combina análisis de procesos con software.
- **Autos Black:** sitio web para una concesionaria de autos usados, con panel de administración privado.
- **Barbería Solía:** sistema de turnos y gestión para barberías.

---

## Contacto

[LinkedIn](https://www.linkedin.com/in/juan-serrano1)

`React` `TypeScript` `SheetJS`

---

## 🧰 Tecnologías

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

---

📫 ¿Charlamos? Escribime por [LinkedIn](https://www.linkedin.com/in/juan-serrano1/)
