# Modelo en Zemax OpticStudio (HOE en parabrisas CAD)

Modelo no secuencial del HUD con el CAD real del parabrisas (socio formador). Unidades en metros, λ = 532 nm, OpticStudio 2025 R1.

Estado: la luz del proyector llega a la retina y la Ruta A (pérdidas de Bragg vs Fresnel) está validada contra el cálculo analítico.

## Objetos (Non-Sequential Component Editor)

| # | Objeto | Ref | Posición (X, Y, Z) | Tilts (X, Y, Z) | Material |
|---|---|---|---|---|---|
| 1 | CAD Part: STEP/IGES/SAT (parabrisas) | 0 | 0, 0, 0 | 0, 0, 0 | 1.52, 0.0 M |
| 2 | Null Object (marco del HOE) | 0 | 0.3946, -0.3776, 0.8047 | -174.35, 29.78, -101.26 | |
| 3 | Hologram Surface (HOE) | 2 | 0, 0, 0.001 | 0, 0, 0 | MIRROR |
| 4 | Source Ellipse (proyector) | 2 | 0.0394, -0.2084, 0.2121 | -135.5, -7.56, 0 | |
| 5 | Paraxial Lens (cristalino) | 0 | 1.1915, -0.3776, 0.8744 | 0, 85, 0 | |
| 6 | Detector Rectangle (retina) | 0 | 1.208435, -0.3776, 0.875882 | 0, 85, 0 | |

### Fila 3, Hologram Surface

| Par | Nombre | Valor |
|---|---|---|
| 1-4 | Radius, Conic, Max Aper, Min Aper | 0, 0, 0.06, 0 |
| 7 | Holo Type | 1 |
| 8 | Diffraction Order | 1 |
| 9 | Construction Wavelength | 0.532 |
| 10-12 | X1, Y1, Z1 (imagen virtual) | 0.2026, -1.0703, -0.5034 |
| 13-15 | X2, Y2, Z2 (proyector a 1000 m) | 131.497, -694.772, 707.107 |
| 17 | Volume Hologram? | 1 |
| 18 | Hologram Thickness | 0.016 (Zemax lo lee en mm) |
| 19, 20 | n1, n2 | 1, 1 |
| 21, 22 | n, dn | 1.5, 0.025 |
| 23, 24 | Shrinkage, Index Shift | 0, 0 |
| 25 | Consider Fresnel? | 0 o 1 según el caso |

### Otras filas
- Fila 4: Layout Rays 15, Analysis Rays 10000, Power 1 W, X/Y Half Width 0.02, Source Distance 0. Polarización (Object Properties > Sources): s = Jx 0.991, Jy -0.133; p = Jx 0.133, Jy 0.991; o Random Polarization.
- Fila 5: X/Y Half Width 0.002 (pupila cuadrada de 4 mm), Focal Length X = Y = 0.0168567.
- Fila 6: X/Y Half Width 0.001 (retina) o 0.05 (haz completo), 100 x 100 px.
- System Explorer > Non-Sequential: Minimum Relative y Absolute Ray Intensity = 1E-10.
- Ray Trace: Use Polarization activado (necesario para la eficiencia del volumen).

## Resultados

Geometría (holograma ideal, Volume = 0):
- Haz en el ojo: elipse de 4.0 x 6.7 cm centrada, 1.000 W (cálculo: 3.96 x 6.67 cm para imagen virtual a 2 m).
- Retina: 79 de 10000 rayos (0.79 %), punto enfocado al centro. Coincide con la pupila cuadrada: 0.16 / 20.7 cm² = 0.77 %.

Ruta A (detector de 0.1 x 0.1 m, fracción de la potencia de la fuente):

| Caso | Configuración | Polarización | Predicción | Zemax |
|---|---|---|---|---|
| 1 | Volume 0 | no aplica | 1.00000 | 1.00000 |
| 2 | Volumen, sin Fresnel | aleatoria | 0.83396 | 0.83433 |
| 3 | Volumen, sin Fresnel | s | 0.98586 | 0.98585 |
| 4 | Volumen, sin Fresnel | p | 0.68206 | 0.68211 |
| 5 | Volumen + Fresnel | aleatoria | 0.67794 | 0.67805 |
| 6 | Volumen + Fresnel | s | 0.68886 | 0.68897 |
| 7 | Volumen + Fresnel | p | 0.66702 | 0.66707 |

Sin polarizar se pierde 16.6 % por Bragg y 15.6 % por Fresnel. La derivación está en `../docs/rutaA/derivacion_rutaA.pdf`.

## Notas de Zemax
- Con los puntos de construcción en el orden original (proyector = punto 1) el orden correcto es -1. El modelo de volumen solo acepta 0 o 1, por eso se intercambiaron los puntos y se usa +1 (mismo holograma).
- Hologram Thickness se interpreta en milímetros aunque Lens Units esté en metros.
- Con el umbral de intensidad por defecto (0.001), los rayos de eficiencia muy baja se eliminan y el detector marca 0 hits.
- Hologram Surface no propaga el orden 0 ni los reflejos de Fresnel como rayos (Path Analysis: ramas = rayos); los fantasmas se estiman analíticamente.
- Para que no se congele al editar: Update: Editors Only y cerrar Shaded Model / 3D Layout.

## Archivos
- `optica1funcional.zmx`: modelo de Zemax (copiar aquí desde la computadora de Zemax).
- El CAD `CADsocio formador optica IFI.stp` no se sube al repositorio (archivo del socio formador, 52 MB). Para abrir el modelo, colócalo en la misma carpeta que el .zmx.
