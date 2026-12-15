# La ficha NEXO: plantilla y primer ejemplo

**Autora:** Snezhana (Snejistudio)
**Nota de trabajo:** 14 de diciembre de 2026
**Licencia:** CC BY-SA 4.0

La ficha es el corazón del estándar. La máquina puede ser cualquiera;
lo que viaja por la red es la ficha: qué se fabrica, con qué material,
con qué tolerancias, en cuánto tiempo, a qué precio orientativo y qué
pasa si sale mal. Si dos talleres distintos pueden fabricar el mismo
producto siguiendo la misma ficha, el protocolo funciona.

---

## Plantilla de ficha NEXO

| Campo | Qué contiene |
|---|---|
| Código NEXO | Identificador único del producto y versión |
| Nombre | Nombre común, sin marca |
| Familia de materia | Rígidos / Flexibles |
| Uso | Para qué sirve y dónde se instala |
| Diseño | Archivo geométrico abierto y parámetros ajustables |
| Cartucho de material | Materiales permitidos y formatos estándar |
| Tolerancias | Medidas críticas y margen admitido |
| Proceso | Operaciones necesarias (corte, unión, acabado…) |
| Tiempo estimado | Horas de máquina y de mano de obra |
| Precio orientativo | Rango, con desglose material / máquina / mano de obra |
| Control de calidad | Qué se comprueba antes de entregar |
| Si sale mal | Reparación, repetición o devolución: quién responde |
| Fin de vida | Cómo se desmonta, repara o recicla |
| Autoría y licencia | Quién diseñó la ficha y bajo qué licencia |

---

## Ejemplo relleno: NEXO-R01 — Pata de repuesto para silla escolar

| Campo | Contenido |
|---|---|
| Código NEXO | NEXO-R01 v1.0 |
| Nombre | Pata de repuesto para silla escolar |
| Familia de materia | Rígidos (madera / polímero) |
| Uso | Sustituir la pata rota de una silla de aula y devolverla al uso sin comprar una silla nueva |
| Diseño | Archivo paramétrico abierto: longitud 380–460 mm, sección 30×30 mm, inclinación y agujeros de fijación ajustables a la silla concreta |
| Cartucho de material | Listón de pino laminado 30×30 mm o polímero reciclado equivalente, de proveedores locales homologados |
| Tolerancias | Longitud ±1 mm; agujeros de fijación ±0,5 mm; sin aristas vivas |
| Proceso | Corte a medida, taladrado de fijaciones, lijado, acabado con aceite o barniz al agua |
| Tiempo estimado | 25 min de máquina, 20 min de mano de obra |
| Precio orientativo | 8–12 € la pieza, frente a 40–70 € de una silla nueva |
| Control de calidad | Medida de longitud, prueba de encaje, revisión de aristas y acabado |
| Si sale mal | Si no encaja por error de medida del nodo, se repite sin coste; si la medida la dio mal el cliente, segunda pieza a mitad de precio |
| Fin de vida | Desmontable con tornillos; la madera puede reutilizarse o compostarse según acabado |
| Autoría y licencia | Ficha de ejemplo del Proyecto NEXO, CC BY-SA 4.0 |

### Por qué este ejemplo

- Es un problema real y recurrente en colegios y centros cívicos.
- Una pieza de 10 € evita tirar una silla entera: residuo evitado
  visible y medible.
- No exige certificaciones complejas.
- Demuestra lo esencial del protocolo: diseño paramétrico que se
  adapta a cada silla, cartucho estándar, cualquier taller de la red
  puede fabricarla y el precio es transparente.

### Qué habría que validar con un ingeniero o taller

- Si la sección y el material aguantan el uso escolar real.
- Qué fijaciones son las más comunes en las sillas de la localidad.
- Precio real con costes locales de material y mano de obra.
