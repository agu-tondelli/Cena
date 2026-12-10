# 🍽️ Cena

**Qué cenar hoy según lo que comieron en el cole.** Recetas fáciles, versión Thermomix, desayunos para el tupper y la lista del súper de la semana, pensadas para las familias de L'Olivera.

👉 **Abrir la app: https://agu-tondelli.github.io/Cena/**

---

## Qué hace

Cada día, la app muestra lo que los chicos comieron al mediodía en el comedor y propone una cena que lo complemente, siguiendo la cena sugerida del menú del cole.

| Pestaña | Para qué sirve |
|---|---|
| **Semana** | Los días de la semana con el almuerzo del cole y la cena propuesta. Los días que ya pasaron quedan en gris y plegados; los festivos y vacaciones aparecen como días sin cole. |
| **A cocinar** | La receta del día elegido, paso a paso, con las cantidades para 4 (2 adultos + 2 chicos). |
| **Súper** | La lista de la compra de los días que quedan de la semana, agrupada por sección, para marcar mientras comprás o copiar y mandar por WhatsApp. |

### Funciones

- **Menú del cole por variante.** Las 16 variantes del comedor: General, sin gluten, sin lactosa, sin proteína de leche (PLV), sin huevo, sin pescado, sin cerdo, sin carne, sin legumbres, sin frutos secos, vegano, etc.
- **Tres opciones de cena por día.**
  - **A**: la cena que sugiere el cole.
  - **B**: la misma, con un toque más (💫).
  - **C**: otra opción rápida que equilibra lo que comieron al mediodía.
- **Modo Thermomix.** Para cada cena, la receta de Cookidoo que mejor encaja, con los ingredientes en gramos y avisos cuando hay algo que planificar (amasado, remojo de la noche anterior, reposos largos). Cuando hace falta, deja elegir entre masa ya hecha o casera, o entre legumbre de bote o seca.
- **🍎 Desayunos para el cole (tupper).** De lunes a viernes, una propuesta de media mañana con **fruta de temporada** y un acompañamiento que respeta la variante del menú. Nada líquido y nada con frutos secos. Se activa con el selector «Desayuno» (1 a 3 niños/as), con tres preguntas iniciales: restricciones, qué fruta no come y si es de comer poco. Los ingredientes se suman solos a la lista del súper.
- **Castellano y catalán**, con un selector arriba de todo.
- **Se actualiza sola.** Cuando se publica una versión nueva, la app se recarga al abrirla.

### Privacidad

No hay servidor, cuentas ni registro. Todo lo que elegís (variante, Thermomix, desayunos, idioma, lo que marcaste en el súper) se guarda **solo en tu teléfono**, en el almacenamiento del navegador.

## Instalarla en el celular

Es una web instalable (PWA): se abre como una app, a pantalla completa y con su propio ícono.

- **iPhone (Safari):** abrí el link → botón **Compartir** → **Añadir a pantalla de inicio**.
- **Android (Chrome):** abrí el link → menú **⋮** → **Instalar app** (o **Añadir a pantalla de inicio**).

La app también tiene una ayuda de instalación con estos pasos.

## Cómo se mantiene

El menú del comedor cambia cada mes, así que se carga a mano cuando llega el PDF del cole. El proceso completo está en **[PROCESO-MENU.md](PROCESO-MENU.md)**:

1. Transcribir el almuerzo y la cena sugerida de cada día, para las 16 variantes.
2. Escribir las recetas A, B y C de las cenas nuevas.
3. Buscar la versión Thermomix en Cookidoo.
4. Marcar las "trampas" de cada receta (amasados, remojos, reposos, tiempos largos).
5. Revisar porciones con `node check-porciones.js`, que tiene que dar ✅.
6. Cargar los días sin cole (festivos y vacaciones) en el mapa `OFF`.
7. Subir la versión en `APPV` y `version.json`.

Los desayunos no necesitan carga mensual: la fruta sale por temporada y los días sin cole se toman del mismo mapa `OFF`.

**Publicar** es hacer merge a `main`: GitHub Pages despliega solo en un par de minutos.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app: interfaz, menús, recetas, Thermomix y desayunos, en un solo archivo. |
| `manifest.json`, `icon-*.png`, `icon.svg` | Datos e íconos para instalarla como app. |
| `version.json` | Versión publicada; la app la consulta para recargarse cuando hay una nueva. |
| `PROCESO-MENU.md` | Paso a paso de la carga mensual del menú. |
| `check-porciones.js` | Chequeo automático de cantidades: recetas para 4, con límites por tipo de ingrediente. |

---

Hecha para las familias de L'Olivera. No es una app oficial del cole: el menú de referencia es siempre el PDF que manda el comedor.
