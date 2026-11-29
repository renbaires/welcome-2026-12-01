# R, IA y comunidad

**¡Nos encontramos para cerrar el año!**

Presentación del encuentro de cierre de año organizado por **R en Buenos Aires**, **R-Ladies Buenos Aires** y el **Núcleo de Innovación Social (NIS)**.
---

## Agenda

1. **IA generativa y *vibe coding* en I+D**: herramientas, datos sensibles, sostenibilidad y aplicaciones en R.
2. **Comunidad: cómo sumarte y contribuir**: useR! Chile, posit::conf 2027, R Contributors, NIS Academy y otros proyectos.
3. **Networking y cierre**

## Quiénes organizan

| | |
|---|---|
| **R en Buenos Aires** | Conecta a quienes usan R en Buenos Aires, sin importar su nivel ni su área. [LinkedIn](https://www.linkedin.com/company/r-en-buenos-aires/) · [GitHub](https://github.com/renbaires) · [Instagram](https://www.instagram.com/renbuenosaires) |
| **R-Ladies Buenos Aires** | Capítulo local de R-Ladies Global. Promueve la diversidad de género en la comunidad R. [Web](https://rladiesba.netlify.app) |
| **Núcleo de Innovación Social** | Laboratorio multidisciplinario de investigación, desarrollo y formación. [Web](https://nucleodeinnovacionsocial.com.ar/) · [LinkedIn](https://www.linkedin.com/company/nucleois) · [Instagram](https://www.instagram.com/nucleodeinnovacion) |

## Código de conducta

Todos los espacios de R en Buenos Aires se rigen por nuestro [Código de conducta](https://renbaires.github.io/cdc).

---

## Cómo renderizar

La presentación está hecha con [Quarto](https://quarto.org) y [reveal.js](https://revealjs.com).

**Requisitos:** Quarto ≥ 1.4

```bash
# clonar el repo
git clone LINK_DEL_REPO
cd NOMBRE_DEL_REPO

# instalar las extensiones (si no vienen incluidas en _extensions/)
quarto add jansim/quarto-revealjs-themes
quarto add quarto-ext/fontawesome

# renderizar
quarto render index.qmd

# o previsualizar con recarga automática
quarto preview index.qmd
```

## Estructura

```
.
├── index.qmd            # contenido de las slides
├── custom.css           # estilos propios (secciones, tarjetas, agenda)
├── logo.png             # logos de las organizaciones
├── patrocinadores.png
├── organizadores.png
├── nis.png
└── _extensions/
    ├── pop/             # theme Brutalist Pop
    └── fontawesome/     # íconos de redes
```

## Créditos

- Theme **Brutalist Pop** de [Jan Simson](https://github.com/jansim/quarto-revealjs-themes).
- Íconos de [Font Awesome](https://fontawesome.com) vía [quarto-ext/fontawesome](https://github.com/quarto-ext/fontawesome).
- Estilos adicionales (secciones con cinta, tarjetas y agenda) en `custom.css`.
- Presentación realizada por Ariana Bardauil 

---

Hecho con 💜 por la comunidad R de Buenos Aires.
