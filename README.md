<p align="center"><img src="assets/portada.svg" alt="BIM Navigator Manager V4: Navegador, compuestos y auditoría" width="100%"></p>

# BIM Navigator Manager V4

**Organiza, edita y audita la documentación de tus proyectos Archicad desde una aplicación de escritorio en español.**

![Versión](https://img.shields.io/badge/versión-V4-16877b) ![macOS](https://img.shields.io/badge/macOS-Intel%20%2B%20Apple%20Silicon-334155) ![Archicad](https://img.shields.io/badge/Archicad-30%20objetivo-2563eb) ![TAPIR](https://img.shields.io/badge/TAPIR-2.0%2B-16877b)

[Inicio rápido](#inicio-rápido) · [Navegador](#1-navegador-documental) · [Compuestos](#2-compuestos-y-materiales) · [Auditoría](#3-auditoría-bim) · [Guía técnica](docs/GUIA-TECNICA.md)

> [!IMPORTANT]
> V4 para macOS: pruebas con respuestas simuladas de TAPIR realizadas. Pendiente de validación con Archicad 30 y un proyecto real. El paquete no dispone de firma Developer ID ni notarización de Apple.

## ¿Para qué sirve?

| Área | Qué puedes hacer | Utilidad |
|---|---|---|
| 📂 Navegador | Crear, renombrar y mover vistas, carpetas, planos y subconjuntos según el tipo | Organizar la documentación |
| 🧱 Compuestos | Consultar materiales y editar capas, espesores y funciones | Gestionar atributos constructivos |
| 🔎 Auditoría | Identificar vistas colocadas, sin colocar o por revisar | Controlar la trazabilidad documental |
| 📊 Exportación | Generar informes Excel o CSV | Revisar y compartir resultados |

## Cómo funciona

![Esquema de conexión local](assets/conexion.svg)

La aplicación trabaja con el proyecto abierto. Archicad conserva el control de permisos y reservas en Teamwork.

## Inicio rápido

| Paso | Acción |
|---|---|
| **01** | Instala [TAPIR 2.0.0 para Archicad 30](https://github.com/ENZYME-APD/tapir-archicad-automation/releases/tag/2.0.0). |
| **02** | Abre Archicad y carga un PLN o proyecto Teamwork. |
| **03** | Extrae el ZIP de la aplicación y abre **BIM Navigator Manager.app**. |
| **04** | Pulsa **Conectar con Archicad** y selecciona el proyecto si hay varias instancias. |
| **05** | Pulsa **Actualizar** tras modificar o cambiar de proyecto. |

💡 **¿Quieres probar sin conectar?** Pulsa **Demostración** para explorar Biblioteca Río.

## 1. Navegador documental

![Cadena documental](assets/navegador.svg)

- Crea carpetas y vistas guardadas en el Mapa de vistas.
- Crea subconjuntos y planos utilizando másteres existentes.
- Renombra y mueve los elementos compatibles; renombra los másteres.
- Usa **Colocar en plano** para insertar una vista guardada indicando X e Y en milímetros (esquina inferior izquierda).

La edición requiere Archicad 27 o posterior y TAPIR 2.0 o posterior según la guía original. Comprueba que aparece **Lectura y escritura**; esto no acredita que esta compilación haya sido validada en todas esas versiones.

## 2. Compuestos y materiales

![Ejemplo conceptual de sección proporcional](assets/compuesto.svg)

1. Busca un material por nombre, código o fabricante y consulta sus propiedades disponibles.
2. Pulsa **Nuevo compuesto** y añade o arrastra materiales al editor.
3. Define orden, espesor, función de capa y tipos de elemento compatibles.
4. Pulsa **Guardar en Archicad** para escribir y comprobar el resultado.

La sección representa espesores proporcionales y permite escalas nominales de 1:1 a 1:20, con calibración física de pantalla. Los colores reales dependen de las plumas activas de Archicad.

> [!WARNING]
> Modificar un compuesto existente afecta a los elementos que utilizan ese atributo. Actualiza desde Archicad antes de editar una versión que pueda haber cambiado.

## 3. Auditoría BIM

![Estados de auditoría](assets/auditoria.svg)

**Colocada:** existe al menos un dibujo vinculado por GUID. **Sin colocar:** no existe vínculo detectado y la cobertura es completa dentro del alcance del proyecto abierto. **Por revisar:** la cobertura es parcial y no hay colocación confirmada.

Consulta **Diagnóstico** y **Dibujos y referencias** para resolver casos dudosos. Si es necesario, abre el plano en Archicad y actualiza. Pulsa **Exportar** para obtener el resumen, las vistas y los dibujos en Excel o CSV.

## Guardar cambios y personalizar

- **PLN local:** usa **Guardar PLN**; guarda por primera vez los proyectos nuevos desde Archicad.
- **Teamwork:** reserva los elementos necesarios y envía los cambios a BIMcloud desde Archicad.
- **Espacio de trabajo:** reorganiza paneles y columnas con ⠿, ajusta tamaños con ⤡ y restablece la disposición desde Ajustes.

## Versiones y documentación

Consulta la sección **Releases** del repositorio cuando se publique una versión. En **Ajustes**, configura `organización/repositorio` para comprobar publicaciones públicas compatibles. La descarga e instalación son manuales.

<details>
<summary>Documentación avanzada y desarrollo</summary>

- [Guía técnica completa: instalación, auditoría, edición, calibración, publicación y compilación](docs/GUIA-TECNICA.md)
- [API JSON de Graphisoft](https://archicadapi.graphisoft.com/JSONInterfaceDocumentation/)
- [Comandos TAPIR](https://archicad-api.com/archicad-addon/#GetNavigatorItemTree)

</details>

---

*Los gráficos son esquemas explicativos originales, no capturas de la aplicación. La guía técnica conserva la documentación de origen.*
