# Subir la web a GitHub

Esta carpeta contiene la versión de publicación. Los HTML cargan algunos archivos
de la carpeta `assets`; deben subirse juntos, conservando sus rutas.

## Subida preparada en cuatro pasos

Usa la carpeta `Subida_GitHub_en_4_pasos`, que está junto al ZIP.

1. Entra en `01`, selecciona todo su contenido y arrástralo a **Add file → Upload files** en la raíz del repositorio. Confirma los cambios.
2. Repite con el contenido de `02` y confirma los cambios.
3. Repite con el contenido de `03` y confirma los cambios.
4. Repite con el contenido de `04` y confirma los cambios.

En cada paso se sube el contenido de la carpeta numerada. Las carpetas `01`, `02`,
`03` y `04` sirven para organizar la subida y se quedan en tu ordenador.

Al terminar, `index.html`, `estadisticas.html` y `japoneses.html` deben aparecer en
la raíz del repositorio, y los archivos de `assets` dentro de `assets`.
La web queda completa después de los cuatro pasos.
Los tres primeros pasos suben las imágenes y los archivos de apoyo; el cuarto
actualiza las páginas HTML.

El ZIP es una copia de transporte: para usarlo, extráelo primero.
Los HTML originales que puedes abrir por separado siguen en `aoe4_comparador`.

---

El gráfico de **Estadísticas 1v1 → Resumen** usa los histogramas públicos completos de AoE4 World: ELO de clasificatoria 1v1, puntos de clasificatoria 1v1 y ELO de partida rápida 1v1. Tras buscar a un jugador, permite consultar su posición con el valor actual correspondiente a cada clasificación. Cada actualización consulta solo dos páginas agregadas; no recorre perfiles, partidas ni páginas del ranking.

Para activar la actualización diaria en [hydrus85/tercioviejo](https://github.com/hydrus85/tercioviejo):

1. Sube los archivos de la web a la raíz del repositorio en la rama `main`, incluyendo `estadisticas-generales-datos.js` y la carpeta oculta `.github` completa. Dentro de ella deben quedar `.github/scripts/update_general_statistics.py` y `.github/workflows/actualizar-estadisticas-generales.yml`.
2. En **Settings → Pages → Build and deployment → Source**, selecciona **GitHub Actions**. Esta configuración se hace una vez.
3. En **Actions**, abre **Publicar web y actualizar estadísticas generales** y ejecuta **Run workflow** en `main`. Comprueba que termine en verde.
4. Abre [Estadísticas 1v1](https://hydrus85.github.io/tercioviejo/estadisticas.html), busca a un jugador y entra en **Resumen**. A partir de entonces se programa una actualización diaria a las **06:15 UTC**, también al cambiar los archivos de la web y de forma manual desde Actions. GitHub puede retrasar una ejecución programada.

El proceso publica el sitio completo mediante un artefacto de Pages, sin crear commits automáticos. Solo incluye las tres páginas HTML, los iconos, el archivo de datos y los recursos estáticos permitidos de `assets`. Los documentos, hojas de cálculo, respaldos y archivos de configuración privados de la carpeta de trabajo no se publican.

En repositorios públicos, GitHub desactiva los flujos programados después de **60 días sin actividad en el repositorio**. Las publicaciones de este flujo no crean commits para mantenerlo activo. Si GitHub lo desactiva, abre **Actions → Publicar web y actualizar estadísticas generales → Enable workflow** y ejecútalo de nuevo. La sección de la web avisa cuando la captura es antigua; conviene comprobar su fecha y el estado de Actions si deja de renovarse.

Si una fuente no responde o cambia su formato, la actualización falla antes de publicar: la web que ya estaba publicada conserva sus datos. Revisa la ejecución fallida en Actions y vuelve a ejecutarla después de resolver el problema.

Al abrir `estadisticas.html` como archivo local se utiliza la copia incorporada; si hay conexión, la página puede cargar el archivo de datos publicado en GitHub Pages. Una copia descargada no se reescribe sola. Para actualizar una carpeta local con Python 3.10 o posterior:

```text
python .github/scripts/update_general_statistics.py --site-dir .
```

La fecha de captura indica cuándo se recogieron los histogramas. La fuente no indica aquí la fecha exacta de corte ni el criterio de actividad. Las series de ELO y puntos corresponden a distribuciones distintas y pueden tener poblaciones diferentes.

El indicador **APM medio** utiliza los APM publicados en resúmenes de partidas ya recopilados y los detalles guardados en el navegador. Respeta los filtros del historial, indica su cobertura como X / N partidas y señala las medias parciales. El historial básico no incluye APM. La tarea diaria actualiza los histogramas de población; no descarga resúmenes ni completa automáticamente el APM de todo el historial.

El indicador **Ratio E/P** usa los contadores publicados de unidades eliminadas y perdidas de esos mismos resúmenes. Muestra el cociente entre los totales y, por separado, la media de ratios de las partidas con pérdidas mayores que cero. Ambos respetan los filtros. La cobertura, los casos sin pérdidas y los totales 0 / 0 se indican expresamente; los datos ausentes no se sustituyen por cero. La tarea diaria tampoco descarga nuevos contadores de combate.

Fuentes: [histogramas de clasificatoria](https://aoe4world.com/stats/rm_solo/ladder), [histograma de partida rápida](https://aoe4world.com/stats/qm_1v1/ladder), [frecuencia de actualización](https://aoe4world.com/faq), [uso responsable de los datos](https://aoe4world.com/api), [publicación de Pages con GitHub Actions](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [desactivación y reactivación de flujos programados](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows).
