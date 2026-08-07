# Mi Organizador de Cursos

App web (una sola página, sin dependencias de servidor) para organizar tu vida académica: horario, sílabos, notas, asistencia, tareas y guía de matrícula. Pensada para estudiantes de la UPC, pero sirve para cualquier universidad.

Todo funciona **en el navegador** y los datos se guardan en `localStorage` (no hay backend, no se sube nada a ningún servidor).

## Funciones

- **🏠 Hoy** — clases del día, próxima clase con cuenta regresiva y lo que se viene (tareas, evaluaciones y matrícula).
- **📋 Tabla por día** y **🗓️ Calendario semanal** — tus cursos ordenados por día y hora.
- **📄 E-sílabo (PDF)** — sube el sílabo y autocompleta nombre, profesor, créditos y detecta evaluaciones por semana. Si el PDF no se puede leer, permite pegar el texto.
- **📌 Tareas** — entregas por curso agrupadas por fecha; las evaluaciones del sílabo aparecen automáticamente.
- **📊 Notas** — calculadora con pesos, promedio proyectado (escala 0-20, aprobado 13), nota necesaria para tu meta, promedio ponderado del semestre y control de asistencia.
- **🧩 Armador** — prueba combinaciones de horario (hasta 3 opciones) y detecta cruces antes de matricularte.
- **🎓 Matrícula** — calendario de etapas, requisitos con enlaces, guías paso a paso.
- **📅 Exportar a calendario** — descarga un `.ics` para Google Calendar / Outlook.
- **🌙 Modo oscuro** y animaciones.

## Uso

Abre `index.html` en cualquier navegador moderno. No requiere instalación ni build.

## Estructura

```
organizador_cursos/
└── index.html   ← toda la app (HTML + CSS + JS en un solo archivo)
```

## Privacidad

Los datos (cursos, notas, tareas, faltas, sílabos) se guardan solo en tu navegador mediante `localStorage`. Nada se envía a servidores externos.
