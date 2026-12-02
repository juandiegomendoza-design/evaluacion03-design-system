# DS-SaludTec — Sistema de Diseño (Evaluación 04)

![Figma](https://img.shields.io/badge/Figma-DS--Mendoza--Eval03-F24E1E?logo=figma&logoColor=white)
![WCAG](https://img.shields.io/badge/WCAG-2.2_AA-15803D)
![Design Tokens](https://img.shields.io/badge/Design_Tokens-DTCG_2025.10-1D4ED8)
![Estado](https://img.shields.io/badge/Estado-Completado-0F172A)

Sistema de diseño modular desarrollado para estandarizar la aplicación de reserva de citas médicas de **SaludTec**, eliminando la dispersión visual mediante tokens semánticos, escala tipográfica modular y componentes accesibles en Figma.

🔗 **Archivo de Figma (Can View):** [Abrir DS-Mendoza-Eval03 en Figma](https://www.figma.com/design/R2V1t0DhwpnLZkFFlZ04Mc/DS-Mendoza-Eval03?node-id=6-5&t=5l2jdYM82yfwZexH-1)

---

## Tabla de contenidos
1. [Arquitectura del Sistema](#arquitectura-del-sistema)
2. [Pregunta 1: Fundamentos y Design Tokens](#pregunta-1-fundamentos-y-design-tokens)
3. [Pregunta 2: Tipografía, Espaciado y Button](#pregunta-2-tipografía-espaciado-y-button)
4. [Pregunta 3: Input, Card y Pantalla de Prueba](#pregunta-3-input-card-y-pantalla-de-prueba)
5. [Pregunta 4: Especificación DTCG y Bitácora de IA](#pregunta-4-especificación-dtcg-y-bitácora-de-ia)
6. [Checklist de Verificación](#checklist-de-verificación)
7. [Conclusión](#conclusión)

---

## Arquitectura del Sistema

```mermaid
flowchart LR
    P[Primitives] --> T[Tokens Semánticos]
    T --> B[Component: Button]
    T --> I[Component: Input]
    T --> C[Component: Card]
    B --> C
    B --> S[Pantalla: Reservar cita]
    I --> S
    C --> S
```

---

## Pregunta 1: Fundamentos y Design Tokens

### Inventario de interfaz
| Categoría | Valores encontrados | N.° de variantes | Valor propuesto para el sistema |
| :--- | :--- | :---: | :--- |
| **Azules de marca** | `#2B7BD6`, `#1A73E8`, `#3D8BFD` | 3 | Primary `#1D4ED8` (`blue/700`) · Hover `#1E40AF` (`blue/800`) |
| **Grises de texto** | `#222222`, `#1A1A1A`, `#333333`, `#9E9E9E` | 4 | Primary `#0F172A` (`neutral/900`) · Muted `#475569` (`neutral/600`) |
| **Bordes** | `#D9D9D9`, `#CCCCCC` | 2 | Default `#64748B` (`neutral/500`) · Focus `#1D4ED8` (`blue/700`) |
| **Estados** | `#E53935`, `#43A047` | 2 | Error `#B91C1C` (`red/700`) · Success `#15803D` (`green/700`) |
| **Tipografía** | `13, 14, 15, 17, 18, 22, 26, 30 px` | 8 | Escala modular base 16 px: `12, 14, 16, 18, 20, 24, 32, 40 px` |
| **Radios** | `4, 6, 8, 12 px` | 4 | `sm: 4 px` · `md: 8 px` · `lg: 16 px` |

**Conclusión de dispersión:** El sistema elimina la fragmentación de 3 azules, 4 grises y 4 radios arbitrarios que confunden a desarrollo y rompen la consistencia visual, consolidando además los 8 tamaños de texto en una escala predecible y accesible.

### Verificación de contraste (WCAG 1.4.3 y 1.4.11)
| Combinación original | Ratio | Umbral | ¿Cumple? | Reemplazo propuesto | Nuevo Ratio |
| :--- | :---: | :---: | :---: | :--- | :---: |
| Blanco / Reservar `#2B7BD6` | 4.27:1 | 4.5:1 | **No** (parece correcta) | Blanco / `#1D4ED8` | **6.70:1** (Sí) |
| Blanco / Confirmar `#1A73E8` | 4.50:1 | 4.5:1 | Sí (margen estrecho) | Blanco / `#1D4ED8` | **6.70:1** (Sí) |
| Blanco / Cancelar `#E53935` | 4.22:1 | 4.5:1 | **No** | Blanco / `#B91C1C` | **6.47:1** (Sí) |
| Blanco / Disponible `#43A047` | 3.30:1 | 4.5:1 | **No** | Blanco / `#15803D` | **5.01:1** (Sí) |
| Ayuda `#9E9E9E` / Blanco | 2.67:1 | 4.5:1 | **No** | `#475569` / Blanco | **7.57:1** (Sí) |
| Borde `#D9D9D9` / Blanco | 1.41:1 | 3.0:1 | **No** | `#64748B` / Blanco | **4.75:1** (Sí) |
| Borde `#CCCCCC` / Blanco | 1.60:1 | 3.0:1 | **No** | `#64748B` / Blanco | **4.75:1** (Sí) |
| Enlace `#3D8BFD` / Blanco | 3.32:1 | 4.5:1 | **No** | `#1D4ED8` / Blanco | **6.70:1** (Sí) |

### Justificación: Tokens semánticos vs. Primitivos y Hexadecimales
Los componentes consumen tokens semánticos (`color/bg/primary`) y no primitivos (`blue/700`) ni hexadecimales directos porque los tokens semánticos expresan la **intención de uso** y desacoplan el diseño del valor final. Si SaludTec cambia su identidad visual a otro color, con hexadecimales habría que editar manualmente cada capa; con primitivos se rompería la coherencia semántica (un botón verde llamándose `blue`). Con tokens semánticos, basta reasignar el alias en la colección `Tokens` o activar un modo Dark sin modificar ningún componente.

### Evidencias Pregunta 1
![Inventario y Contraste](img/01-inventario-contraste.png)
![WebAIM Contraste que Falla](img/falla.png)
![WebAIM Contraste Corregido](img/corregido.png)
![Variables y Alias en Figma](img/02-variables-figma.png)
![Fundamentos Tokens Parte 1](img/03-fundamentos-tokens1.png)
![Fundamentos Tokens Parte 2](img/03-fundamentos-tokens2.png)
![Prueba de Escalabilidad](img/04-prueba-escalabilidad.png)

---

## Pregunta 2: Tipografía, Espaciado y Button

### Cálculo de escala modular (Base 16 px · Razón 1.25)
* $16 \times 1.25^1 = 20\text{ px}$
* $16 \times 1.25^2 = 25\text{ px} \rightarrow 24\text{ px}$
* $16 \times 1.25^3 = 31.25\text{ px} \rightarrow 32\text{ px}$
* $16 \times 1.25^4 = 39.0625\text{ px} \rightarrow 40\text{ px}$

Se redondea a `20, 24, 32 y 40 px` (y los interlineados a múltiplos de `4 px`) para respetar la retícula de 4 puntos, evitar subpíxeles borrosos en pantalla y garantizar alineación vertical con íconos y contenedores.

### Mapeo de tamaños heredados
| Tamaño actual | Estilo asignado | Justificación |
| :---: | :--- | :--- |
| `13 px` | `Caption` (12 px) | Estándar para textos auxiliares y metadatos breves. |
| `14 px` | `Label/Medium` (14 px) | Etiquetas de campo y texto de botones. |
| `15 px` | `Body/Regular` (16 px) | Legibilidad óptima para lectura en dispositivos móviles. |
| `17 px` | `Body/Regular` (16 px) | Elimina una diferencia de 1 px sin jerarquía real. |
| `18 px` | `Body/Large` (18 px) | Introducciones y subtítulos destacados. |
| `22 px` | `Heading/H3` (20 px) | Subsecciones y títulos de tarjetas. |
| `26 px` | `Heading/H2` (24 px) | Títulos de bloques de contenido. |
| `30 px` | `Heading/H1` (32 px) | Título principal de pantalla. |

### Diagnóstico del botón heredado (`btn azul copia 3`)
| Problema | Consecuencia | Corrección en el sistema |
| :--- | :--- | :--- |
| **Ancho fijo (`120×32 px`)** | El texto se corta o desborda si crece la etiqueta. | Auto layout con ancho `Hug contents` y alto `44 px` (cumple WCAG 2.5.8 $\ge 24\times 24\text{ px}$). |
| **Sin Auto Layout (`X:22, Y:8`)** | Texto descentrado al editar el contenido. | Stack horizontal centrado con padding `space/12` y `space/24`. |
| **Fill `#2B7BD6` sin token** | Falla contraste (4.27:1) y dificulta cambios globales. | Vinculado a `color/bg/primary` (`#1D4ED8`, contraste 6.70:1). |
| **Texto `15 px` fuera de escala** | Inconsistencia tipográfica en la interfaz. | Estilo `Label/Medium` (14 px) / `Body/Medium`. |
| **Sin estados interactivos** | Sin feedback visual al pasar cursor o tabular. | 12 variantes: `Primary/Secondary/Ghost` × `Default/Hover/Focus/Disabled`. |
| **Nombres de capa desordenados** | Confusión para el equipo de desarrollo. | Estandarizado como Component Set `Button`. |

### Evidencias Pregunta 2
![Tipografía y Espaciado Parte 1](img/05-tipografia-espaciado1.png)
![Tipografía y Espaciado Parte 2](img/05-tipografia-espaciado2.png)
![Estilos de Texto y Efectos en Figma](img/06-estilos-figma.png)
![Component Set Button - 12 Variantes](img/07-component-button.png)
![Prueba de Auto Layout: Fixed vs. Hug](img/08-prueba-autolayout.png)

---

## Pregunta 3: Input, Card y Pantalla de Prueba

### Tabla de elementos y tokens en `Reservar cita`
| Elemento | Componente / Variante usada | Tokens aplicados |
| :--- | :--- | :--- |
| Frame `Reservar cita` | Frame 390×844 (Auto layout vertical) | `color/bg/canvas`, `space/24` (padding), `space/16` (gap) |
| Título "Reserva tu cita" | `Heading/H1` | `color/text/primary` |
| Input "Paciente" | `Input` (`State=Default`) | `color/bg/surface`, `color/border/default`, `radius/md`, `space/12` |
| Input "DNI" | `Input` (`State=Error`, `Show helper=true`) | `color/feedback/error` (borde, ícono y mensaje WCAG 1.4.1) |
| Input "Fecha" | `Input` (`State=Default`, `Show icon=true`) | `color/border/default`, `color/text/muted`, `radius/md` |
| Card "Dra. Rojas" | `Card` (`Layout=Horizontal`, `Show actions=true`) | `color/bg/surface`, `radius/lg`, `Elevation/1`, instancias `Button` |
| Card "Dr. Quispe" | `Card` (`Layout=Horizontal`, `Show actions=false`) | `color/bg/surface`, `radius/lg`, `Elevation/1` |
| Botón final | `Button` (`Type=Primary`, `State=Default`, `Fill`) | `color/bg/primary`, `color/text/on-primary`, `radius/md` |

### Decisión de arquitectura: Variante vs. Boolean
* **Ícono en `Button` (Boolean):** Si `Icon` fuera una variante, el set crecería de $3 \times 4 = 12$ a $3 \times 4 \times 2 = 24$ variantes innecesarias. Como el cambio solo oculta/muestra una capa interna sin alterar el layout base, se usa la propiedad **Boolean (`Show icon`)**.
* **Layout en `Card` (Variante):** Cambiar entre `Vertical` y `Horizontal` modifica la dirección del Auto Layout, las proporciones de la imagen y el flujo del contenido, por lo que **sí requiere ser una variante**.

### Evidencias Pregunta 3
![Component Set Input - 5 Estados](img/09-component-input.png)
![Component Set Card - 2 Layouts](img/10-component-card.png)
![Prueba de Anidamiento](img/11-prueba-anidamiento.png)
![Pantalla de Prueba: Reservar Cita](img/12-pantalla-prueba.png)
![Verificación Selection Colors](img/13-selection-colors.png)

---

## Pregunta 4: Especificación DTCG y Bitácora de IA

### Especificación Design Tokens Format Module 2025.10 (DTCG)
| Concepto | Cómo lo define la especificación | Ejemplo en `tokens/tokens.json` |
| :--- | :--- | :--- |
| **Grupo** | Objeto JSON que agrupa tokens relacionados jerárquicamente para organizar la estructura. | `"color": { "bg": { ... } }` |
| **`$value`** \vert{} Propiedad obligatoria que almacena el valor real del token (color, dimensión o alias). \vert{} `"$value": "#1D4ED8"` |
| **`$type`** \vert{} Define el tipo de dato del token (`color`, `dimension`, etc.) para su validación. \vert{} `"$type": "color"` |
| **`$description`** \vert{} Texto opcional que documenta el propósito o contexto de uso del token. \vert{} `"$description": "Color de fondo principal"` |
| **Alias** | Referencia dinámica al valor de otro token encerrando su ruta entre llaves `{}`. | `"$value": "{primitives.blue.700}"` |

### Bitácora de uso crítico de IA
| # | Pregunta | IA usada | ¿Qué propuso la IA? | Decisión | ¿Por qué? |
| - | -------- | -------- | ------------------- | :------: | --------- |
| 1 | P1 | Asistente Figma / Gemini | Paleta accesible con azul `#1D4ED8`, error `#B91C1C` y texto muted `#475569`. | **Aceptó** | Verificado en WebAIM Contrast Checker: arrojan 6.70:1, 6.47:1 y 7.57:1 (todos superan 4.5:1). |
| 2 | P1 | Gemini | Sugerencia inicial de gris `#94A3B8` para bordes y textos secundarios. | **Corrigió** | En WebAIM `#94A3B8` sobre blanco dio 2.56:1 (falla 3:1); se ajustó a `#64748B` (4.75:1). |
| 3 | P2 | Gemini | Aplicar Auto Layout (`Shift + A`), modo `Hug contents` y padding `12/24` en `Button`. | **Aceptó** | Comprobado en el panel de propiedades de Figma y probado con textos largos sin desbordamiento. |
| 4 | P2 | Gemini | Crear la opción con/sin ícono de `Button` como una variante adicional. | **Rechazó** | Aumentaría la matriz de 12 a 24 variantes; la documentación oficial de Figma recomienda Boolean para visibilidad de capas. |
| 5 | P3 | Asistente Figma | Construir los botones dentro de `Card` dibujando rectángulos nuevos con estilos locales. | **Rechazó** | Rompería el anidamiento y la prueba de propagación; se reemplazaron por instancias reales de `Button`. |
| 6 | P3 | Gemini | Revisión de accesibilidad de `Reservar cita`: agregar ícono + mensaje en el error de DNI. | **Aceptó** | Cumple WCAG 1.4.1 (no depender solo del color) y mantiene objetivos táctiles de 44 px (WCAG 2.5.8). |

---

## Checklist de Verificación
- [x] Inventario de interfaz y medición de contraste WCAG antes y después con capturas de WebAIM.
- [x] Colecciones `Primitives` y `Tokens` en Figma vinculadas mediante alias (sin hexadecimales directos).
- [x] Escala tipográfica modular (base 16 px, razón 1.25), `Spacing`, `Radius` y `Elevation/1`.
- [x] Component Set `Button` con 12 variantes, Auto Layout (`Hug contents`), alto 44 px y propiedades.
- [x] Componentes `Input` (5 estados con error accesible) y `Card` (2 layouts con instancias anidadas).
- [x] Pantalla `Reservar cita` (390×844) verificada con `Selection colors` 100% tokenizado.
- [x] Archivo `tokens/tokens.json` válido bajo especificación DTCG 2025.10.
- [x] Repositorio documentado en GitHub con diagrama Mermaid, bitácora y al menos 6 commits progresivos.

---

## Conclusión
El desarrollo de **DS-SaludTec** permitió comprender la diferencia entre diseñar pantallas aisladas y construir un sistema escalable basado en decisiones técnicas verificables. Las principales decisiones de arquitectura fueron tomadas bajo criterios de ingeniería y accesibilidad más allá de las sugerencias iniciales de la IA: separar los valores puros (`Primitives`) de las intenciones de uso (`Tokens`), elegir propiedades **Boolean** frente a variantes innecesarias para evitar la explosión combinatoria en `Button`, y prohibir el uso de *Detach instance* para preservar la herencia entre componentes anidados. Asimismo, contrastar las propuestas de la IA con herramientas objetivas como WebAIM Contrast Checker y el panel de *Selection colors* de Figma permitió detectar colores que aparentemente se veían bien pero incumplían WCAG AA. La IA resultó muy útil para acelerar la generación de estructuras JSON y tablas comparativas, pero exigió supervisión humana constante en el manejo de variables nativas, jerarquía de capas y validación real de accesibilidad.