# M.A.M.A. – Manejo Activo de Mejoras y Administración

**Gestor de gastos y ahorro personalizado.** Aplicación web que, a partir de un cuestionario corto, clasifica al usuario (joven, estudiante, adulto o adulto mayor) y le propone un presupuesto mensual y una meta de ahorro adaptados a su situación. Después le ayuda a registrar ingresos y gastos, y le da recomendaciones en tiempo real.

> Proyecto final · **Instituto Tecnológico de Ciudad Madero** · Algoritmos y Programación
> **Autor:** Manuel Emiliano Borrego Guzmán · Matrícula 26070741 · Modalidad individual
> **Docente:** Alejandro Estrada Padilla

🔗 **Página publicada:** `https://<tu-usuario>.github.io/<nombre-del-repositorio>/`

![Pantalla de bienvenida con Tim](capturas/01-intro.jpg)

---

## Contenido

- [Problema y a quién ayuda](#problema-y-a-quién-ayuda)
- [Funcionalidades](#funcionalidades)
- [Cómo se calcula el presupuesto](#cómo-se-calcula-el-presupuesto)
- [Cómo usarlo](#cómo-usarlo)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Tecnologías](#tecnologías)
- [Estado del proyecto](#estado-del-proyecto)
- [Privacidad y seguridad](#privacidad-y-seguridad)
- [Uso de inteligencia artificial](#uso-de-inteligencia-artificial)
- [Trabajo futuro](#trabajo-futuro)

## Problema y a quién ayuda

Mucha gente no sabe a dónde se va su dinero: llega a fin de mes sin ahorro y sin haber planeado gastos fijos como renta, luz, agua, internet y despensa. Las apps genéricas asumen que todos los usuarios son iguales y piden configurar todo desde cero, aunque un estudiante, un joven con su primer empleo, un adulto con hijos y un adulto mayor tienen ingresos y prioridades muy distintos.

M.A.M.A. está pensada para personas de la comunidad del autor, en Tamaulipas, y se probó con cinco usuarios reales que cubren los cuatro perfiles: un adulto mayor con ingresos fijos, un adulto con ingresos variables (contratista), un adulto sin ingreso propio, un joven que trabaja y estudia, y una madre soltera.

## Funcionalidades

La aplicación tiene siete pestañas.

| Pestaña | Qué hace |
|---|---|
| **Inicio** | Cuestionario de 10 preguntas: nombre, edad, ocupación, tipo de ingreso, ingreso mensual, ingreso extra, dependientes, vivienda, meta de ahorro y monto de la meta. |
| **Presupuesto** | Monto mensual por categoría (vivienda, servicios, despensa-alimentación, transporte, salud, educación, ocio y ahorro). Todos los montos son editables. |
| **Movimientos** | Registro de ingresos y gastos con categoría, monto y nota. |
| **Resumen del mes** | Presupuesto asignado, ingresos, gastos, saldo y presupuesto restante; avance de la meta de ahorro y barras por categoría con alertas al 80 % y al 100 %. |
| **Ingresos y gastos** | Panel en vivo con el presupuesto total disponible, un plano cuadriculado que se puede mover y acercar, y el asistente M.A.M.A. con recomendaciones. |
| **Banco** | Pestaña protegida con una clave local. Importa el estado de cuenta en CSV y muestra solo entradas y salidas, clasificadas por tipo. |
| **Ingreso extra** | Tips de Tim y diez actividades para generar un ingreso adicional, cada una con enlaces de YouTube. |

Además: botón de **letra grande**, cuatro **temas de color**, una barra de tips de ahorro en movimiento, un fondo de gráficas animadas y **Tim**, la mascota alienígena que da la bienvenida y se asoma detrás de la última «A» del título.

### Capturas

| | |
|---|---|
| ![Cuestionario](capturas/02-cuestionario.jpg) | ![Presupuesto](capturas/03-presupuesto.jpg) |
| *Cuestionario de perfil* | *Presupuesto por perfil* |
| ![Resumen](capturas/04-resumen.jpg) | ![Banco](capturas/06-banco.jpg) |
| *Resumen del mes* | *Movimientos bancarios clasificados* |

![Ingresos y gastos](capturas/05-ingresos-y-gastos.jpg)
*Panel en vivo con plano cuadriculado y asistente.*

![Ingreso extra](capturas/07-ingreso-extra.jpg)
*Ingreso extra: Tim presenta los enlaces de cada actividad.*

> Las capturas usan datos ficticios.

### Asistente en vivo

Es un sistema de **reglas** que corre dentro de la página (no usa IA generativa ni envía datos a ningún servicio). Cada vez que cambian los movimientos revisa:

- cuánto se puede gastar por día durante los días que faltan del mes;
- si una categoría superó el 100 % de lo planeado o ya usó el 80 %;
- si el ritmo de gasto va más rápido que el avance del mes;
- si el ahorro va atrasado o ya se cumplió;
- qué categoría concentra más del 40 % de los gastos;
- cuándo conviene apartar parte del excedente si el ingreso es variable.

### Importar el estado de cuenta (CSV)

En **Banco** puedes subir el CSV que descargas de tu banca en línea. Se reconocen dos formatos:

```csv
Fecha,Concepto,Cargo,Abono
03/12/2026,CFE recibo de luz,380.00,
01/12/2026,Depósito de nómina,,6500.00
```

```csv
2026-12-02;Pago renta departamento;-2400.00
2026-12-01;Depósito de nómina;6500.00
```

En el segundo formato un monto negativo es una salida y uno positivo es una entrada. Cada movimiento se clasifica por palabras clave (renta, CFE, COMAPA, HEB, Pemex, farmacia, colegiatura, etc.). Los que no coinciden quedan en «Otros». Si el banco usa otro formato, puede requerir ajustes. También hay un botón para cargar movimientos de demostración.

## Cómo se calcula el presupuesto

**1. Clasificación del perfil**, en este orden:

1. Pensionado o con 60 años o más: *adulto mayor*.
2. Estudiante: *estudiante*.
3. Estudia y trabaja, o tiene menos de 30 años: *joven*.
4. En cualquier otro caso: *adulto*.

**2. Pesos por perfil.** Los pesos son relativos y se normalizan para repartir el dinero que queda después del ahorro.

| Categoría | Joven | Estudiante | Adulto | Adulto mayor |
|---|:-:|:-:|:-:|:-:|
| Vivienda (solo si paga renta) | 25 | 20 | 25 | 15 |
| Servicios | 8 | 7 | 10 | 12 |
| Despensa-Alimentación | 18 | 20 | 25 | 28 |
| Transporte | 12 | 15 | 10 | 5 |
| Salud | 3 | 3 | 5 | 25 |
| Educación | 6 | 20 | 12 | 0 |
| Ocio | 12 | 10 | 6 | 5 |
| **Ahorro objetivo (% del ingreso)** | **20** | **15** | **15** | **10** |

**3. Ajustes**

- Ingreso variable: el ahorro sube 5 puntos.
- Sin ingreso propio: el monto es el gasto asignado por el hogar y el ahorro baja 10 puntos (mínimo 5 %).
- Si no paga renta, vivienda se asigna en cero.
- Cada dependiente suma 3 puntos de peso a despensa-alimentación.
- El ingreso extra de otras actividades se suma al ingreso mensual.

Los pesos son una primera versión basada en el esquema 50/30/20; los montos finales siempre se pueden editar.

## Cómo usarlo

**Opción 1: en línea.** Abre la página publicada con GitHub Pages (enlace al inicio).

**Opción 2: en tu computadora.** Descarga `index.html` y ábrelo en cualquier navegador. No necesita instalar nada ni conexión, salvo para cargar la tipografía y abrir los enlaces de YouTube.

**Publicarla tú con GitHub Pages**

1. Sube `index.html` a la raíz de tu repositorio, junto con la carpeta `capturas/` y este `README.md`.
2. En el repositorio entra a **Settings → Pages**.
3. En *Source* elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y guarda.
4. En uno o dos minutos la página queda en `https://<tu-usuario>.github.io/<nombre-del-repositorio>/`.

## Estructura del repositorio

```
├── index.html          # Aplicación completa (HTML, CSS y JavaScript)
├── README.md
├── capturas/           # Imágenes que usa este README
└── docs/
    └── ProyectoFinal_BorregoManuel.pdf   # Documento del proyecto
```

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML, CSS y JavaScript | Interfaz, motor de reglas y asistente |
| SVG y Canvas | Plano cuadriculado, mascota Tim y fondo animado |
| localStorage | Guardado local de los datos del usuario |
| Web Crypto (SHA-256) | Cifrado de la clave de la pestaña Banco |
| Git y GitHub Pages | Control de versiones y publicación |

## Estado del proyecto

Es un **prototipo funcional de interfaz**: corre completo en el navegador y guarda los datos en el dispositivo. La propuesta original contemplaba un servidor con Flask y una base de datos SQLite, que quedan como siguiente etapa.

| Nivel | Hecho | Parcial | Pendiente |
|---|---|---|---|
| **Mínimo** | Cuestionario, captura de ingresos y gastos, presupuesto por perfil, meta de ahorro, resumen mensual | Registro e inicio de sesión (solo hay clave local en Banco) | |
| **Esperado** | Alertas al límite, usuarios sin ingreso propio, letra grande | Gráficas por categoría, canasta básica editable, ingresos variables | Varias metas y gastos planeados, separar gastos del negocio, exportar a PDF o CSV |
| **Ideal** | | Consejos personalizados (asistente por reglas) | Recordatorios, simulador «¿qué pasa si…?», PWA, perfil familiar, comparación mes contra mes |

Se agregaron además la importación de CSV bancario con clasificación, el panel en vivo, los temas, la mascota Tim y la pestaña de ingreso extra.

**Validación:** los cinco usuarios de prueba usaron la aplicación durante 5 días. Coincidieron en que les ayudó a administrar mejor sus ingresos y en que fue muy fácil e intuitiva de usar.

## Privacidad y seguridad

- La aplicación **no pide** número de cuenta, NIP ni contraseña del banco. Los datos bancarios entran solo como un archivo CSV que el usuario elige.
- La clave de la pestaña Banco se guarda cifrada (SHA-256) en el navegador y solo protege el acceso a esa pestaña en ese dispositivo; no es autenticación de usuarios.
- Los datos se guardan en el `localStorage` de tu navegador y no salen del dispositivo. El botón **Borrar datos** los elimina.
- Los enlaces de **Ingreso extra** abren búsquedas de YouTube sobre cada actividad.

## Uso de inteligencia artificial

El proyecto se desarrolló con apoyo de **Claude** (Anthropic) para generar y depurar código, proponer las reglas de presupuesto, redactar los textos y la documentación. El autor definió el problema, los usuarios, el alcance y el diseño, y revisó cada resultado. Dentro de la aplicación **no** se usa IA generativa. Más detalle en el [documento del proyecto](docs/ProyectoFinal_BorregoManuel.pdf).

## Trabajo futuro

- Servidor con Flask, base de datos SQLite y registro e inicio de sesión con contraseñas cifradas.
- Gráficas por categoría con Chart.js y reportes exportables a PDF y CSV.
- Varias metas de ahorro, gastos planeados y recordatorios de pago.
- Canasta básica editable con valores de referencia del INEGI, el CONEVAL y la CFE.
- Promedio automático de ingresos variables y separación de gastos personales y del negocio.
- Simulador «¿qué pasa si…?», comparación mes contra mes y perfil familiar compartido.
- Consejos personalizados con IA generativa y captura rápida como aplicación web progresiva (PWA).
- Más pruebas con más usuarios y más tiempo de uso.

## Autor

**Manuel Emiliano Borrego Guzmán** · Matrícula 26070741
Instituto Tecnológico de Ciudad Madero · Algoritmos y Programación · Docente: Alejandro Estrada Padilla

## Licencia

Proyecto académico. Define aquí la licencia que prefieras (por ejemplo, MIT).
