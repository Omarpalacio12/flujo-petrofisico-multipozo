# Flujo petrofísico multipozo en Python

**Omar Alejandro Palacio Ojeda**  
Geólogo de la Universidad Industrial de Santander (UIS)

El proyecto optimiza la evaluación petrofísica de varios pozos al integrar en una sola ejecución la lectura de registros LAS y la estimación del volumen de arcilla, la porosidad, la saturación de agua y la permeabilidad. El flujo aplica una secuencia común de cálculo y reduce el trabajo manual repetido.

Uno de sus aportes es la asignación automática de referencias cuando faltan datos de porosidad o resistividad de la arcilla. El flujo prioriza los datos del mismo pozo y formación, recurre a otros pozos de la misma formación y, cuando hace falta, utiliza referencias de otras formaciones del mismo pozo. Cada valor conserva su procedencia para que se pueda revisar qué referencia sustenta la estimación.

El volumen de arcilla se estima a partir del registro de rayos gamma. Los registros de densidad y neutrón se combinan para calcular la porosidad total, que se corrige por el aporte de la arcilla para obtener la porosidad efectiva. La saturación de agua se calcula con el modelo de Simandoux modificado y la permeabilidad se estima mediante la correlación empírica de Timur.

El flujo sirve como base para comparar propiedades petrofísicas por formación y profundidad, seleccionar intervalos de interés y orientar una evaluación más detallada del reservorio.

## Guía de uso

### Preparar y ejecutar el ejemplo

El notebook recibe **registros acondicionados** con profundidad en pies y paso vertical uniforme de **0,5 ft**, porosidad de neutrón como fracción y una curva SP con la línea base de arcilla ajustada a cero. La carga verifica el paso y las curvas disponibles, ordena las muestras e identifica profundidades duplicadas. Si el muestreo de profundidad presenta saltos, muestra el pozo y las profundidades contiguas que se deben corregir antes de continuar. La curva REST se admite como alias de RD cuando falta RD. Los topes deben usar la misma referencia de profundidad y cada muestra se asigna a una formación entre su tope y su base.

### Cobertura e interpolación de gaps

La cobertura se calcula como el porcentaje de muestras finitas de cada curva por pozo, antes de interpolar y de aplicar recortes. El notebook lista cada gap con pozo, curva, profundidades inicial y final, número de muestras y espesor estimado. Interpola linealmente solo gaps internos de hasta **5 ft** con valores válidos a ambos lados; no extrapola los extremos. Los gaps mayores o sin anclas permanecen vacíos y quedan señalados para revisión, de modo que no se presentan como datos corregidos. El límite de 5 ft y el paso de 0,5 ft se pueden ajustar según la resolución y el criterio de calidad del registro.

La carpeta `entradas/` incluye los LAS y tres tablas. Los **topes estratigráficos** definen los intervalos de cada formación, la tabla de **proximidad** ordena los pozos vecinos y la de **temperatura y resistividad** aporta las mediciones para estimar la resistividad del agua de formación. El [diccionario de entradas](entradas/entradas.txt) especifica los campos y sus unidades. Para usar datos propios, conserva esos esquemas y actualiza las tablas con los identificadores de los LAS.

Desde la carpeta del proyecto, instala las dependencias con `python -m pip install -r requirements.txt` y ejecuta el notebook de arriba abajo en Jupyter o VS Code. El ejemplo se ejecutó con Python 3.11.6.

### Cómo se calculan las propiedades

**Volumen de arcilla y revisión de compactación.** El índice de rayos gamma se calcula con referencias de arena limpia y arcilla elegidas por inspección de histogramas. El ejemplo usa **35 y 110 API**, respectivamente. El índice se limita al intervalo entre 0 y 1 y se transforma a volumen de arcilla (Vsh) mediante la corrección de Larionov para rocas terciarias. Después se comparan el tiempo de tránsito sónico (DTC) y la densidad volumétrica (RHOB) con la profundidad. Para esa comparación se toman arenas limpias con Vsh ≤ 10 % y arcillas con Vsh ≥ 90 %. Cuando hay datos de calibre, se exige una diferencia absoluta entre calibre y broca menor de 1,5 in. Los diagramas permiten examinar tendencias de compactación y consolidación para orientar la selección de parámetros petrofísicos. Las líneas de DTC de 95 µs/ft para areniscas y 100 µs/ft para arcillas sirven como referencias gráficas.

**Porosidad total y efectiva.** La porosidad de densidad se estima a partir de RHOB y de las densidades supuestas de matriz y fluido, **2,65 y 1,05 g/cm³** en el ejemplo. Se combina con la porosidad de neutrón mediante una media cuadrática, útil cuando las dos herramientas responden de manera diferente en intervalos con gas. Para obtener la porosidad efectiva se descuenta de la total la contribución de la arcilla, estimada como el producto de Vsh y la porosidad de referencia de la arcilla. Para esa referencia se seleccionan muestras con **Vsh > 90 %** y **porosidad total ≥ 15 %**. Si hay calibre disponible, se exige una diferencia absoluta menor de **1,5 in** respecto al diámetro de broca.

**Cómo se completan las referencias de arcilla.** La referencia **local** es la mediana de las muestras válidas del mismo pozo y formación. Cuando falta, el nivel **regional** busca referencias locales de esa formación en pozos vecinos. Entre los candidatos que están dentro de los **400 ft** de diferencia entre puntos medios de formación, se elige por proximidad espacial. Si ninguno cumple la tolerancia, se toma el candidato con la menor diferencia de profundidad disponible o se sigue el orden de proximidad cuando faltan las profundidades comparables. Para completar una referencia **vertical**, se aprovechan los valores disponibles de otras formaciones del mismo pozo. En el caso de la porosidad se propagan por profundidad. En el de la resistividad se priorizan las referencias locales y se elige la formación con el punto medio más cercano. El perfil conserva la procedencia de ambas propiedades.

**Potencial espontáneo estático (SSP).** Se identifican intervalos consecutivos con **SP ≤ −15 mV** y se exige un espesor mínimo de **20 diámetros de broca** para favorecer capas donde la deflexión pueda desarrollarse. De los intervalos que cumplen los filtros se toma el SP más negativo por pozo y ventana de **200 ft**. Los valores se propagan dentro de cada formación y, cuando quedan intervalos sin referencia, se extienden por interpolación dentro del pozo sobre el muestreo uniforme. La curva `SSP` reúne las referencias intraformación y los valores extendidos y se usa de forma continua en el cálculo de Rw.

**Resistividad del agua y de la arcilla.** La temperatura de formación se estima con el gradiente geotérmico calculado a partir de la temperatura superficial, la de fondo y la profundidad de referencia. Se lleva la resistividad del filtrado de lodo a esa temperatura con Arps y se aplica el factor **0,85** para obtener su resistividad equivalente bajo el supuesto de lodo salino. Con el SSP y el factor dependiente de la temperatura se obtiene la resistividad equivalente del agua. Se aplica la corrección de Bateman cuando supera **0,12 Ω·m**. Para obtener Rsh se seleccionan muestras arcillosas con Vsh > 90 %, resistividad profunda positiva, porosidad de arcilla ≥ 10 % y un ensanchamiento de hueco de hasta **1,5 in**. Se normalizan a **80 °F** con Arps, se aplica la jerarquía de referencias y se vuelven a proyectar a la temperatura de formación.

**Saturación de agua y permeabilidad.** La saturación de agua (Sw) se estima con Simandoux modificado a partir de la porosidad efectiva, Vsh, resistividad profunda, Rw y Rsh. La implementación resuelve la forma cuadrática con a = 1, m = 2,2 y n = 2 para el ejemplo. La saturación irreducible (Swi) se estima con el número de Buckles, usando **0,05** como valor supuesto para arenas. La permeabilidad se calcula con la correlación de Timur a partir de la porosidad efectiva y Swi. El cálculo utiliza mínimos numéricos de **0,001** para la porosidad efectiva y **0,01** para Swi, ambas en fracción, para estabilizar los cocientes, y un piso de **0,003 mD** en la permeabilidad estimada. La interpretación de estas propiedades depende de la litología, los parámetros adoptados y la calibración disponible.

### Diagnósticos del flujo

Las figuras del notebook permiten comparar los histogramas de GR entre pozos y formaciones, revisar las distribuciones de porosidad y permeabilidad e inspeccionar los perfiles integrados por profundidad. Los puntos que superan **40 % de porosidad total**, **35 % de porosidad efectiva** (o **40 %** en el panel complementario) o **1.000 mD de permeabilidad** se resaltan en los gráficos cruzados con la escala rojo–azul de la diferencia entre calibre y diámetro de broca, centrada en cero. Los tonos rojos indican un diámetro mayor que el de broca y los azules, un diámetro menor. En el ejemplo, tres intervalos sintéticos simulan respuestas de registro que superan esos umbrales. Esos cortes son editables y sirven para la revisión visual.

Los perfiles y diagnósticos se ven en las salidas de Jupyter y se guardan localmente al ejecutar el notebook.

## Referencias

- Asquith, G. y Krygowski, D. (2004). *Basic well log analysis* (2.ª ed.). AAPG. Base para la interpretación de GR, porosidad, SSP y resistividades. [DOI](https://doi.org/10.1306/Mth16823).
- Bateman, R. M. (1985). *Open-hole log analysis and formation evaluation*. International Human Resources Development Corporation.
- Rider, M. H. (1996). *The geological interpretation of well logs* (2.ª ed.). Whittles. Fuente secundaria del criterio de espesor atribuido a Ellis, D. V. (1987), *Well logging for earth scientists*, Elsevier. [Registro bibliográfico de Ellis](https://catalog.library.tamu.edu/Record/in00000009970/Description).
- Liu, H. (2017). *Electrical Logging*. En *Principles and Applications of Well Logging*. Springer. Efecto del espesor y del diámetro del hueco en la deflexión de SP. [DOI](https://doi.org/10.1007/978-3-662-54977-3_2).
- Pham, Q. N., Nguyen, V. T., Pham, T. G. y Nguyen, M. Q. (2025). Sand production risk prediction in weakly consolidated formations using an integrated geomechanical approach. *Petrovietnam Journal*, 6, 4–12. Contexto para la referencia sónica atribuida a Dong et al. (2013). [DOI](https://doi.org/10.47800/PVSI.2025.06-01).
- Larionov, V. V. (1969). *Borehole radiometry*. Nedra.
- Arps, J. J. (1953). The effect of temperature on the density and electrical resistivity of sodium chloride solutions. *Journal of Petroleum Technology*, 5(10), 17–20. [DOI](https://doi.org/10.2118/953327-G).
- Bardon, Ch. y Pied, B. (1969). *Formation water saturation in shaly sands*. SPWLA 10th Annual Logging Symposium. [SPWLA](https://onepetro.org/SPWLAALS/proceedings-abstract/SPWLA-1969/SPWLA-1969/SPWLA-1969-Z/18003).
- Buckles, R. S. (1965). Correlating and averaging connate water saturation data. *Journal of Canadian Petroleum Technology*, 4(01), 42–52. [DOI](https://doi.org/10.2118/65-01-07).
- Timur, A. (1968). *An investigation of permeability, porosity, and residual water saturation relationships*. SPWLA 9th Annual Logging Symposium. [SPWLA](https://onepetro.org/SPWLAALS/proceedings-abstract/SPWLA-1968/All-SPWLA-1968/SPWLA-1968-J/17831).

## Licencia y citación

El proyecto se distribuye bajo la [licencia MIT](LICENSE). Para citar el flujo, usa el botón «Cite this repository» en GitHub o consulta [CITATION.cff](CITATION.cff).
