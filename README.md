# HOE en vidrio laminado para un HUD automotriz

Reto de Análisis de Fenómenos Ópticos (F2005B, Gpo 601), Tecnológico de Monterrey, con Vitro como socio formador.

Equipo: Oswaldo Torres Alcubilla, Luis Daniel González Alcocer, Andrés Saul Perez Martinez, Manuel Castillo Zamora, Orlando Gael Cardozo Beltrán.

## Qué hay aquí

Diseño y simulación de un elemento óptico holográfico (HOE) de reflexión en el parabrisas. Iluminado a 45° con luz de 532 nm, el HOE forma una imagen virtual a 2 m del conductor, que está a 0.8 m del vidrio. El modelo principal está en Zemax OpticStudio (modo no secuencial, con el CAD real del parabrisas) y se validó contra un cálculo analítico de Kogelnik con pérdidas de Fresnel (diferencias menores a 0.05 %).

| Ruta | Contenido |
|---|---|
| `zemax/trabajo optica/optica1funcional.zmx` | Modelo base: proyector, HOE, ojo y retina. Con él se obtienen las Tablas 2 a 4 del reporte. |
| `zemax/trabajo optica/optica1B.zmx` | Copia idéntica de `optica1funcional.zmx`. |
| `zemax/trabajo optica/optica1_A.zmx` | Versión anterior, antes de las correcciones (puntos de grabado en el orden original y orden -1). Solo como historial. |
| `zemax/trabajo optica/optica_veloc_listo.zmx` | Modelo con la imagen del velocímetro (pantalla, imagen y lente colimadora). |
| `zemax/trabajo optica/velocimetro_completo.bmp` | Imagen de entrada del velocímetro. |
| `zemax/README.md` | Configuración detallada de cada objeto de Zemax y resultados. |
| `docs/rutaA/derivacion_rutaA.pdf` (y `.tex`) | Derivación analítica de las pérdidas de Bragg y Fresnel. |
| `docs/rutaA/capturas_zemax_rutaA.pdf` | Capturas de Zemax de los siete casos de la Ruta A. |
| `laboratorio_hoe.ipynb` | Modelo propio en Python: vector de red, Kogelnik, contracción y trazado. |
| `hud_optiland_paso1.ipynb`, `hud_hoe_prototipo.ipynb` | Primeros prototipos del sistema en Optiland. |
| `codigo_optica.ipynb`, `optica_gpu.ipynb` | Ejercicios de aprendizaje de Optiland; no son parte del resultado final. |

## Requisitos

**Zemax**
- Ansys Zemax OpticStudio 2025 R1 o posterior, con licencia (usamos la licencia académica del Tec). Una versión anterior puede no abrir los archivos.
- El CAD del parabrisas `CADsocio formador optica IFI.stp` (52 MB) no está en el repositorio porque es un archivo de Vitro. Pídelo al equipo o al profesor y colócalo en la misma carpeta que los `.zmx`.
- Para el velocímetro, copia `velocimetro_completo.bmp` a la carpeta de imágenes de Zemax: `Documents\Zemax\IMAFILES\`. Si no, Zemax marca "Can't open file".

**Python** (solo para los notebooks)
- Python 3.10 o posterior y Jupyter.
- Paquetes: `numpy`, `scipy`, `matplotlib`, `ipywidgets`, `optiland`, `Pillow`, `vtk`.
- Opcionales para GPU: `cupy`, `torch`, `holopy`.

```bash
pip install numpy scipy matplotlib ipywidgets optiland pillow vtk jupyter
```

## Cómo reproducir el resultado principal

Ejemplo: fracción de la luz del proyector que llega al ojo con luz no polarizada (caso 5 de la Tabla 2, valor esperado 0.678).

1. Abre `zemax/trabajo optica/optica1funcional.zmx` con el CAD en la misma carpeta.
2. En el Non-Sequential Component Editor, fila 3 (Hologram Surface), revisa que Volume Hologram? = 1, Thickness = 0.016 (Zemax lo lee en mm), n = 1.5, dn = 0.025 y pon Consider Fresnel? = 1.
3. Fila 4 (proyector): Analysis Rays = 10000, Power = 1. En Object Properties > Sources, activa Random Polarization.
4. Fila 6 (detector): X/Y Half Width = 0.05, para medir todo el haz en el plano del ojo.
5. System Explorer > Non-Sequential: Minimum Relative y Absolute Ray Intensity = 1E-10.
6. Analyze > Ray Trace: activa Use Polarization, limpia los detectores y traza.
7. Abre el Detector Viewer de la fila 6. La potencia total debe ser cercana a 0.678 W (Zemax dio 0.67805 W).

Para los demás casos, cambia la polarización (s: Jx 0.991, Jy -0.133; p: Jx 0.133, Jy 0.991), Consider Fresnel o dn y d según la Tabla 2 o 3 del reporte. Para la luz en la retina, usa X/Y Half Width = 0.001 en la fila 6.

## Entradas y salidas

| Entrada | Dónde se cambia | Unidades |
|---|---|---|
| Longitud de onda de grabado y de la fuente | Fila 3 (Construction Wavelength) y System Explorer | µm |
| Espesor y modulación de la película | Fila 3 (Thickness, dn) | mm (ver nota), adimensional |
| Polarización | Fila 4, Object Properties > Sources | |
| Tamaño del haz | Fila 4 (X/Y Half Width) | m |
| Pupila | Fila 5 (X/Y Half Width) | m |

Salidas: potencia en el plano del ojo y en la retina (Detector Viewer, en W) e imagen de irradiancia en la retina.

## Notas y limitaciones
- Zemax lee el espesor del holograma en milímetros aunque las unidades del sistema sean metros.
- El modelo de volumen solo acepta el orden +1, por eso los puntos de grabado están intercambiados respecto al diseño original. Es el mismo holograma.
- Hologram Surface no traza como rayos el orden 0 ni los reflejos de Fresnel; las imágenes fantasma se estimaron analíticamente.
- El HOE está en aire, 1 mm frente al vidrio, y se supone sin contracción. Los resultados valen para 532 nm y la geometría fija del reto.
- Para que Zemax no se congele al editar, usa Update: Editors Only y cierra el Shaded Model y el 3D Layout.

## Reporte
El reporte final (PDF) explica el diseño, la validación y los resultados.
