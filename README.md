# UNO62 en 3D

Visor web de UNO62 Apartaestudios (Bogotá) y su barrio, y el diseño interior del apartaestudio.

- Ciudad: https://cubillos22.github.io/uno62-3d/
- Diseño interior: https://cubillos22.github.io/uno62-3d/interior/
- El 317 como Gaussian splat (entrenado con 260 fotos de Cycles del diseño D): https://cubillos22.github.io/uno62-3d/splat/
- Modelo BIM (IFC4 y Revit 2026) del conjunto y del apto 317: https://cubillos22.github.io/uno62-3d/bim/ (botón «Fotos y Revit» con las vistas exportadas desde Revit)

Hecho con software libre (three.js, Blender) y datos abiertos.

## Fuentes y licencias
- Foto aérea: Ortoimagen urbana 2025 de Bogotá (5 cm), Secretaría Distrital de Planeación, publicada por IDECA. Licencia CC BY 4.0.
- Edificios: Catastro Bogotá / IDECA, capa Construcción (huella y número de pisos). La altura se estima a 2,8 m por piso.
- Calles, parques, río y árboles: © colaboradores de OpenStreetMap, ODbL.
- Relieve: Terrain Tiles (AWS Open Data, derivado de SRTM).
- Texturas de materiales: ambientCG (CC0). Fachadas en textura de los edificios lejanos: generadas con IA.
- Cielo (HDRI) y árbol (jacaranda): Poly Haven (CC0); el árbol se renderizó en Blender como sprite.
- Muebles reales del 317: silla lounge mid-century, otomana, butacos, mesa de centro, lámpara colgante, planta y cojines escaneados de Poly Haven (CC0). El edredón y el pie de cama son tela simulada en Blender; el sofá, la cama y el resto del mobiliario a medida siguen modelados con las medidas del diseño.
<!-- creditos -->
- Muebles y equipos reales del 317 (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/, salvo donde se indica):
  - AmazonBasics sofá cama de 3 puestos, 180 × 86 × 81 cm: Amazon Berkeley Objects, modelo B07R3TX83H, CC BY 4.0 (Amazon.com).
  - Rivet Swope, silla giratoria de escritorio: Amazon Berkeley Objects, modelo B075Z8769G, CC BY 4.0 (Amazon.com).
  - Stone & Beam, colgante de domo (teñido al naranja del diseño): Amazon Berkeley Objects, modelo B0716WM8TJ, CC BY 4.0 (Amazon.com).
  - Laufen Pro H8209660, sanitario suspendido sin borde: laufen.com, archivo 3D de la ficha del producto, CAD del fabricante para planear y renderizar espacios. Solo en renders y en el splat; el visor y el IFC llevan una pieza genérica en su lugar.
  - Grohe Essence 23590001, monomando de lavamanos (acabado negro): grohe.com, archivo STEP de la ficha del producto, CAD del fabricante para proyectos. Solo en renders y en el splat; el visor y el IFC llevan una pieza genérica en su lugar.
  - Stone & Beam, tapete redondo de 1,60 m, gris y naranja: Amazon Berkeley Objects, modelo B07HSF7LWP, CC BY 4.0 (Amazon.com).
  - Stone & Beam Elden, butaco de barra sin espaldar en cuero cognac, 66 cm: Amazon Berkeley Objects, modelo B07QFRT4NR, CC BY 4.0 (Amazon.com).
  - Microondas en acero con frente negro: Objaverse / Sketchfab: «Micro-ondes» de boitaloran, CC BY 4.0 (boitaloran) (https://sketchfab.com/3d-models/3e4e78ea50844879a87064c6ee021762).
  - Nevera de dos puertas en acero gris: Objaverse / Sketchfab: «Refrigerator - Grey Polished Metal» de Glowbox 3D, CC BY 4.0 (Glowbox 3D) (https://sketchfab.com/3d-models/2071bda681b642218b6829b82e4fd93b).
  - Lavadora de carga frontal blanca (abajo de la torre de ropas): Objaverse / Sketchfab: «غساله4» de eyes360vr, CC BY 4.0 (eyes360vr) (https://sketchfab.com/3d-models/a2dce5767c2941988e3bd90e41ba80c9).
  - Secadora de carga frontal blanca (arriba de la torre de ropas): Objaverse / Sketchfab: «غساله4» de eyes360vr, CC BY 4.0 (eyes360vr) (https://sketchfab.com/3d-models/a2dce5767c2941988e3bd90e41ba80c9).
  - Bicicleta de ruta clásica, colgada vertical del gancho: Objaverse / Sketchfab: «old bicycle» de Jonefv, CC BY 4.0 (Jonefv) (https://sketchfab.com/3d-models/0d4592517dd0436a8c9bcddb63099659).
  - Laufen Pro H8189514, lavamanos de 55 × 48 cm: laufen.com, archivo 3D de la ficha del producto, CAD del fabricante para planear y renderizar espacios. Solo en renders y en el splat; el visor y el IFC llevan una pieza genérica en su lugar.
  - Robot aspiradora con torre láser y base de carga (tipo Xiaomi): Objaverse / Sketchfab: «Xiaomi Robot Mop - Automatic Vacuum Cleaner» de Kaktus, CC BY 4.0 (Kaktus) (https://sketchfab.com/3d-models/01c808d0ab9f44e184ef3005cf0fe82d).
<!-- /creditos -->
- Fotos: renders de Blender Cycles con la geometría del visor; la versión «como foto» es el render retocado con IA (ChatGPT), con personas, carros, árboles y cielo ilustrativos.
- UNO62: modelado a partir del ayudaventas publicado por el proyecto (representación aproximada, no planos de obra).
- Parqueaderos, bloque comunal y cerramiento de UNO62: planta general del ayudaventas (la altura del muro es supuesta).
- Lote de atrás (otro predio): ramadas y carros donde se ven en la ortoimagen 2025; los carros son ilustrativos.
- Carros, postes, tanques, nubes y los árboles de los parques son ilustrativos.
- Modelo BIM: generado con IfcOpenShell a partir del ayudaventas (planta general y renders), el plano de tipología 217-317-417 y los correos de entrega. El conjunto va como BIM general (torres, zonas comunes, parqueaderos, patio y cerramiento); el apto 317 lleva el diseño D completo, pieza por pieza. Cada elemento trae su fuente y su precisión. Los .rvt salen de importar el IFC en Revit 2026 por su API (importación de referencia) y llevan texturas CC0 de ambientCG teñidas con los colores del diseño; las texturas apuntan a la carpeta local del proyecto, así que en otro equipo se ven los colores. Es un modelo de referencia, no un plano de obra.
- Gaussian splat: entrenado en local con gsplat (MCMC, 253 mil gaussianas, PSNR medio 32,5 dB) sobre renders de Blender Cycles; visor con GaussianSplats3D (MIT).
