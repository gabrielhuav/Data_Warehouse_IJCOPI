# Artículo 38 · Almacén de datos de agua

**Última revisión del contexto · 27 de diciembre de 2026**

IJCOPI acusó recibo del artículo **Territorial Information Retrieval from Heterogeneous Open Data: Extending a Water Data Warehouse from Mexico City to its Metropolitan Area** en la sección **ICOKG 2026**. El expediente es [OJS 1682](https://ijcopi.org/ojs/authorDashboard/submission/1682). El acuse confirma la recepción. Aún se necesita una decisión editorial para hablar de aceptación.

## Cuando llegue el dictamen

1. Leer [AGENTS.md](../AGENTS.md), este documento y la [memoria del proyecto](../contexto/MEMORIA_COMPARTIDA.md). Revisar primero el remoto, la rama, los cambios locales y la identidad de Git. Responder a Gabriel en español y con brevedad.
2. Partir del [Word y PDF anónimos enviados el 27 de noviembre](../paper/ijcopi/2026-11-27_ID38_APA7_enviado/). Los dos archivos con APA 7 corresponden al commit `620f7ec` de `codex/revision-anonima` y se archivaron en `main` mediante `a37e5ac`. El PDF tiene 14 páginas. Conservar ambos sin sobrescribirlos ni repetir el envío.
3. Guardar una versión nueva y preparar una respuesta por observación que indique la página o sección, el cambio, la evidencia y cualquier punto que siga abierto. Si la revisión continúa a ciegas, comprobar el contenido visible, las propiedades de Word y PDF, los comentarios, los cambios registrados, los enlaces y los metadatos de imágenes. No inferir quién revisa el artículo.
4. Conservar las autocitas pertinentes en tercera persona, los créditos de las fuentes y la declaración de asistencia de IA. La interpretación de resultados y la responsabilidad científica corresponden a los autores. Confirmar con Gabriel cualquier cambio de autoría, envío, correo o publicación.

## Versiones y archivos de referencia

| Material | Cómo usarlo |
| --- | --- |
| [Revisión 9 identificada](../paper/ijcopi/38_IJCOPI_agua_revision_editorial_r9.docx), [PDF](../paper/ijcopi/38_IJCOPI_agua_revision_editorial_r9.pdf) e [informe de iThenticate](../paper/ijcopi/38_IJCOPI_informe_IA_r9.pdf) | El commit `8971c9b` reúne el juego evaluado. El PDF anónimo con APA 7 es posterior. No trasladar a éste las mediciones de r9. |
| [Versiones históricas](../paper/ijcopi/) | Mantener la base v0 y la v3 del grafo. Las referencias a v3 como versión actual en instrucciones antiguas son anteriores a r9 y al envío. |
| [Fuentes del original](https://github.com/gabrielhuav/Data_Warehouse_static/tree/ijcopi-zmvm/paper/ijcopi) | En la rama `ijcopi-zmvm`, localizar `dw_agua_ijcopi.tex`, `latex_a_ijcopi.py` y `word_a_pdf.ps1`. Cotejar el fuente con r9 y el envío antes de regenerar. No presuponer que la última edición de Word ya está en LaTeX. |
| Carpeta editorial de Drive, ID 38 | La entrega previa por correo y Drive es distinta del envío formal a OJS. Si se actualiza un archivo compartido, mantener su enlace mediante el historial de versiones. El espejo anónimo procede de una instantánea anterior y no se sincroniza con un push a GitHub. |

Para la versión identificada se acordó que el Dr. Roberto Eswart Zagal Flores y su correo fueran los últimos del bloque de autores. Usar la plantilla de la revista e inglés británico. La invitación pedía una ampliación de al menos 40 % y un máximo de 15 páginas. Los resaltados amarillos de extensión y el turquesa del comparativo tienen fines de revisión. Verificar que no pasen al archivo limpio. Revisar el PDF página por página y cotejar tablas, cifras, ecuaciones, figuras, referencias y vínculos con el Word.

En el historial editorial se distinguieron la similitud textual y el indicador de escritura con IA. La revisión 9 registró 5 % de similitud y `*%` en el segundo indicador. Ese resultado no demuestra un porcentaje exacto ni que se alcanzara la meta inicial de menos de 5 %. Conservar los informes anterior y posterior, el comparativo y el registro de las mediciones. No atribuir resultados a una versión que no se haya evaluado.

## Datos y resultados que deben poder reproducirse

- El [índice del corpus](../corpus/INDICE.md) distingue dos CSV originales, 62 archivos adicionales y un CSV auxiliar. De las 71 102 filas de SACMEX se obtuvieron 70 886 hechos. Las 4 344 horas de Open-Meteo corresponden a 181 días. Se habla de facturación de agua. Evitar presentarla como demanda medida.
- La ampliación documentó 45 tablas y 2 794 184 filas, incluidas 97 de control. Las tablas tienen distintas unidades de observación. No sumar sus filas como observaciones independientes ni extrapolar la cobertura territorial de una tabla a todas.
- La verificación histórica de PostgreSQL en modo de lectura cubrió las 15 consultas SQL frente a sus JSON, con conteos y huellas, las correlaciones de 89 municipios y 39 685 reportes del primer semestre de 2019. No hay registros de fugas anteriores a 2021. Para cambiar una cifra, recalcularla e identificar fuente, periodo, unidad y denominador. No reinicializar las bases para hacer una consulta.
- En el [mapa](https://gabrielhuav.github.io/Data_Warehouse_IJCOPI/ijcopi/mapa-zm.html) y el [grafo](https://gabrielhuav.github.io/Data_Warehouse_IJCOPI/ijcopi/grafo-zm.html), comprobar escritorio y móvil, español e inglés, créditos de OpenStreetMap y navegación de municipio o alcaldía a colonias. Revisar colindancias que cruzan límites y distancias aproximadas entre centroides. La prueba histórica de Tepalcates encontró siete vecinas, dos externas y 1.78 km hasta Agrícola Oriental. Conservar la carga de RDF en segundo plano y las consultas SPARQL bajo demanda.
- Se propuso ampliar el análisis de población y contexto geográfico. Revisar primero lo ya integrado de CONAPO. Tratar esa ampliación como trabajo futuro hasta contar con resultados comprobados.

## Preservación de fuentes

Los 65 insumos se preservaron localmente. El [registro CSV](../corpus/consultas_fuentes_y_snapshots.csv) y su [versión JSON](../corpus/consultas_fuentes_y_snapshots.json) distinguen la consulta original, la fecha de captura y la consulta de la captura. Las [copias visuales](../corpus/copias_locales/index.html) documentan lo observado. Una captura visible no demuestra que una aplicación interactiva funcione o que se haya guardado en la cuenta de Internet Archive.

El [registro de INEGI](../corpus/wayback_revision_historica_inegi.json) reúne 14 revisiones seleccionadas. Quedan dos limitaciones externas. La ficha del Marco Geoestadístico de 2020 puede redirigir al catálogo y DENUE puede mostrar controles sin el mapa. La [documentación alternativa](../corpus/respaldos_inegi/index.html) conserva evidencia adicional. El ZIP histórico de DENUE de 2025 no sustituye el insumo de 2026. Conservar los originales y sus hashes, incluidas las diferencias de fin de línea entre distribuciones.

Si se retoma la búsqueda, limitarla a las fuentes del corpus, una fecha no revisada por vez, con pausas. Registrar el destino final y probar el componente. No solicitar nuevos guardados ni alterar las URL del artículo. Acumular localmente los intentos fallidos y comunicar los avances funcionales. Evitar un commit por intento.

## Git y continuidad

- El repositorio de trabajo es [Data_Warehouse_IJCOPI](https://github.com/gabrielhuav/Data_Warehouse_IJCOPI), rama `main`. En esta PC se eligió como destino el clon completo de `C:\dev\Data_Warehouse_IJCOPI`. Comprobar el estado real antes de trabajar. Una copia parcial con objetos prestados no sustituye al clon completo.
- Conservar intactos el `main` original, la presentación de ICOKG, la versión `v1.5-icokg2026`, los enlaces publicados y el sitio anterior de ZMVM. Mantener separado el proyecto de obras públicas.
- Cada commit, amend, push, publicación y correo requiere permiso expreso para esa acción. Usar la identidad humana de Gabriel, sin atribuciones automáticas ni firmas de asistentes. Ejecutar `scripts/verificar_enlaces_springer.ps1` del original antes de cada push. Exigir cero fallos o una excepción expresa para ese intento. No reutilizar permisos o excepciones anteriores.
- Mantener las transcripciones, los datos de sesión y los borradores fuera del repositorio público. La carpeta privada de respaldo conserva el inventario, los mensajes disponibles y los controles de integridad. No clonar el repositorio otra vez para recuperar esos datos.

## Registro de limpieza

El 27 de diciembre se cotejaron dos conversaciones anteriores de ChatGPT y una local con doce hilos auxiliares. Se verificó una copia privada de 451 mensajes disponibles y del texto adjunto. La lista de chats archivados en la web estaba vacía. Se separó el historial privado del contexto compartido. El registro privado de la operación distingue los borrados confirmados de los que siguen pendientes.
