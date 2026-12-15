# NEXO — Protocolo de Fabricación Local y Sincronizada

**Estándar abierto de fabricación bajo demanda, sin stock y sin desperdicio, por familias de materia.**

**Autoría y diseño del protocolo:** Snezhana Petrova Gigova
**Versión actual:** 1.1 (14 de diciembre de 2026)
**Licencia:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)
**Registro oficial / DOI:** https://zenodo.org/records/25200812

---

## ¿Qué es NEXO?

**NEXO** no es una empresa ni un producto cerrado: es un **protocolo operativo y abierto** para transformar la producción local desde un modelo rígido basado en stock hacia una red de **fabricación bajo demanda, sin stock y sin desperdicio,** a escala de ciudad o territorio.

* **El conocimiento es libre.**
* **El trabajo de fabricar se paga.**
* **La autoría queda siempre reconocida.**

---

## El problema en cifras

* **Logística costosa:** mover y almacenar representa de media el **6,5 %** del volumen de negocio de las empresas en España (y hasta el **20 %** en cadenas poco optimizadas).
* **Capacidad ociosa:** la industria manufacturera española declara utilizar el **79,8 %** de su capacidad instalada; cerca de una quinta parte queda sin usar.
* **Tejido de pymes:** el **99,8 %** de las empresas son pymes. Ninguna por separado puede cubrir todo bajo demanda; una red sincronizada, sí.
* **Residuos evitables:** en España se generan unos **19 kg de residuo textil por persona y año**, de los cuales el **87 %** acaba en vertedero. Fabricar para almacén sin demanda asegurada es fabricar residuo por adelantado.

---

## Cómo funciona

1. **Familias de materia:** en lugar de especializar máquinas en un único producto, los nodos se agrupan por especialidad material:
   * **Rígidos** (madera, polímeros): corte y ensamblaje estructural.
   * **Flexibles** (textil, compuestos): gestión de tensiones y unión de fibras.
2. **Agnóstico al hardware:** el protocolo traduce la geometría y parámetros a distintos equipos y brazos robóticos (p. ej., KUKA, Fanuc, UR) o máquinas locales.
3. **Cartuchos estandarizados:** estandarización de formatos de materia prima para reducir la incertidumbre en máquina.
4. **La Ficha NEXO:** cada referencia viaja por la red como una ficha común con diseño, familia de material, cartucho, tolerancias, tiempo estimado, precio orientativo, control de calidad y protocolo ante incidencias (ejemplo inicial: `NEXO-R01`, pata de repuesto para silla escolar).

---

## Propuesta de proyecto piloto municipal

NEXO plantea desplegarse mediante un piloto acotado en tres fases:
* **Fase A:** creación de la **Mesa Técnica** (Ayuntamiento + Universidad + Industria/Talleres).
* **Fase B:** definición del **lenguaje común** (fichas, cartuchos, tolerancias).
* **Fase C:** puesta en marcha del **primer Nodo Público** con un catálogo cerrado inicial de **12 productos** (6 repuestos no críticos, 4 módulos de mobiliario/equipamiento a medida y 2 productos textiles útiles o reparables), excluyendo en el arranque piezas críticas o de alta certificación.

El piloto se evalúa a los **seis meses** con cinco indicadores:
1. Tiempo desde el pedido hasta la entrega.
2. Coste total frente a comprar fuera o sustituir el objeto.
3. Kilos de material no desperdiciados.
4. Objetos reparados que vuelven al uso.
5. Horas de máquinas locales antes ociosas incorporadas a la red.

---

## Estructura del repositorio

* `docs/whitepaper-v1.1.md` — Documento base completo del protocolo NEXO (v1.1).
* `fichas/` — Fichas técnicas estandarizadas de producto (empezando por `NEXO-R01`).
* `CONTRIBUTING.md` — Normas para colaborar, proponer mejoras y citar la autoría.
* `LICENSE.md` — Texto de la licencia CC BY-SA 4.0.

---

## Cómo participar y citar

NEXO es una semilla abierta: la autora define la visión, el marco y las reglas del protocolo, y la comunidad técnica, los talleres y las instituciones pueden probarlo, adaptarlo y mejorarlo.

* **Para debatir ideas o dudas:** abre un hilo en **Discussions**.
* **Para reportar errores o ajustes técnicos en fichas/tolerancias:** abre un **Issue** o envía un **Pull Request**.
* **Citación obligatoria:** cualquier adaptación, derivado o uso debe citar expresamente a **Snezhana Petrova Gigova** como autora del protocolo y compartirse bajo **CC BY-SA 4.0**.
