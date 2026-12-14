# *Filogenómica comparativa y arquitectura evolutiva del pangenoma de micobacterias en peces ornamentales*

# 1. Descripción del proyecto
Las micobacterias no tuberculosas (MNT) son los principales agentes causales de la micobacteriosis en peces ornamentales y representan un riesgo zoonótico relevante en el comercio acuícola. Sin embargo, los métodos tradicionales basados en un solo gen marcador (como el 16S rRNA) carecen de resolución para diferenciar especies estrechamente emparentadas y no capturan los cambios genómicos responsables de la adaptación al entorno acuático.
Este proyecto propone un estudio in silico de genómica comparativa y evolutiva utilizando genomas completos de referencia de las principales especies de Mycobacterium asociadas a peces ornamentales (*M. marinum, M. fortuitum, M. chelonae y M. abscessus*). Mediante el análisis de identidad nucleotídica, la descomposición del pangenoma y la reconstrucción filogenómica multilocus, se busca establecer un marco evolutivo de referencia que servirá de base bioinformática para clasificar futuros aislados locales procedentes de Lima, Perú.

# 2. Hipótesis
Las especies de micobacterias asociadas a peces ornamentales poseen una arquitectura genómica compartimentada: un genoma central (core) altamente conservado que resuelve claramente la divergencia evolutiva entre los linajes de crecimiento lento (*M. marinum*) y de crecimiento rápido (M. fortuitum, M. chelonae, M. abscessus), acompañado de un genoma accesorio amplio y variable que refleja procesos de ganancia y pérdida asociados a sus hospedadores acuáticos.

# 3. Objetivos
## 3.1 Objetivo General
Caracterizar la arquitectura evolutiva del pangenoma y las relaciones filogenómicas de las principales especies de micobacterias asociadas a peces ornamentales mediante herramientas bioinformáticas.

## 3.2 Objetivos Específicos
3.2.1 Filtrar ensamblajes de referencia según estándares de completitud y contaminación, y calcular la Identidad Nucleotídica Promedio (ANI) entre las especies seleccionadas.

3.2.2 Cuantificar la proporción de genes pertenecientes al genoma central (core), genoma accesorio y genes específicos de cada linaje mediante el agrupamiento de familias de genes ortólogos.

3.2.3 Inferir un árbol filogenómico de alta resolución basado en la concatenación de genes ortólogos conservados de copia única y evaluar la congruencia con los grupos taxonómicos.

# 4 Datos y muestras
Se utilizará un conjunto curado de 12 genomas bacterianos completos descargados de la base de datos pública NCBI RefSeq, seleccionados bajo criterios estrictos de calidad de ensamblaje: una completitud igual o superior al 95 % y una contaminación igual o inferior al 5 %. Para cada genoma se emplearán tres formatos complementarios que permiten integrar distintos niveles de resolución evolutiva: el cromosoma completo en nucleótidos (.fna), las secuencias codificantes en ADN (.ffn) y los proteomas anotados en aminoácidos (.faa).
La muestra abarca cuatro especies representativas del género *Mycobacterium* con distintos fenotipos de crecimiento y relevancia sanitaria en acuariofilia: tres genomas de Mycobacterium marinum (crecimiento lento, principal agente causal de micobacteriosis en peces ornamentales y patógeno zoonótico), tres de Mycobacterium fortuitum (crecimiento rápido, patógeno oportunista frecuente en peces y sistemas acuáticos), tres de Mycobacterium chelonae (crecimiento rápido, causante de infecciones en teleósteos de agua dulce y marina) y dos del complejo Mycobacterium abscessus (crecimiento rápido, patógeno emergente de importancia veterinaria y clínica). Adicionalmente, se incluirá un genoma de Nocardia seriolae como grupo externo (outgroup), al tratarse de otra bacteria ácido-alcohol resistente (BAAR) patógena de peces que permite enraizar adecuadamente la filogenia.

# 5. Metodología y herramientas 
Todo el flujo de trabajo bioinformático será reproducible, se ejecutará  en la nube mediante Google Colab (gestionando las dependencias en un entorno aislado con Micromamba) y se documenta con control de versiones en GitHub. constará de 5 fases: 
## 5.1 Primera fase: Curaduría, control de calidad y anotación
Se descargaron 13 genomas ensamblados desde NCBI RefSeq (12 especies de Mycobacterium y Nocardia asteroides como grupo externo). En la plataforma Galaxy Europe, se verificó su integridad mediante CheckM (completitud >98% y contaminación <4%) y se estandarizó la anotación estructural y funcional con Prokka, generando archivos en formato .gff3
## 5.2 Segunda fase: Similitud genómica global (ANI)
Se empleó FastANI en Galaxy Europe sobre los ensamblajes nucleotídicos (.fna) en una comparación todos-contra-todos para calcular la Identidad Nucleotídica Promedio (ANI) y evaluar la delimitación taxonómica de las especies respecto al umbral clásico del 95%.  
## 5.3 Tercera fase: Inferencia y cuantificación del pangenoma
Se ejecutó Roary a partir de las anotaciones .gff3 de Prokka para agrupar familias de genes ortólogos y cuantificar la proporción del genoma central (core), intermedio (shell) y único (cloud).
## 5.4 Cuarta fase: Reconstrucción filogenómica
A partir del alineamiento concatenado de los 235 genes core generado por Roary, se infirió un árbol filogenómico de Máxima Verosimilitud en IQ-TREE mediante selección extendida del modelo evolutivo (ModelFinder / MFP) y 1000 réplicas de Ultrafast Bootstrap.
## 5.5 Quinta fase: Visualización e integración de resultados
El árbol filogenómico fue enraizado con Nocardia asteroides y anotado en iTOL, mientras que las matrices de identidad ANI y los gráficos de composición del pangenoma se procesaron y graficaron mediante Excel y Python (Pandas y Matplotlib).

# 6.Instrucciones de ejecución
## Paso 1: Descargar los genomas desde NCBI 
Descargar 13 genomas completos en formato fasta, de referencia para que el análisis sea rápido pero científicamente sólido (ej. 2 o 3 cepas de M. marinum, M. fortuitum, M. chelonae, M. abscessus, más M. tuberculosis H37Rv como grupo externo / outgroup).
- 1.1.	Entrar a NCBI Datasets (ncbi.nlm.nih.gov/datasets/genome/).
- 1.2.	Buscar cada especie (ej. Mycobacterium marinum).
- 1.3.	En los filtros de la izquierda marcar: Assembly level: Complete Genome y Reference Representative.
- 1.4.	Descargar el paquete (el archivo genomic.fna dentro de cada carpeta) y renombra cada archivo de forma limpia antes de subirlo, sin espacios ni caracteres raros:
- o	Ejemplos:
- o	 Mycobacterium_marinum.fna
- o	Mycobacterium_ulcerans.fna

## Paso 2: Subir los datos a Galaxy Europe
- 2.1.	Entra a usegalaxy.eu 
- 2.2.	Haz clic en Upload Data (arriba a la izquierda) y sube todos tus archivos. fasta.
- 2.3.	Una vez subidos (se pondrán en verde en el panel derecho), agrúpalos en una Colección:
- o	Hacer click en el icono de Selección múltiple (la cajita con un check arriba del historial derecho).
- o	Marcar todos tus archivos fasta.
- o	Hacer clic en For all selected... -> Build Dataset List. Se le puso el nombre: Genomas_Mycobacterium. 

## Paso 3: Objetivo 1 — Control de Calidad (CheckM) e Identidad Nucleotídica (FastANI)
Con esto se alcanza el Objetivo Específico 1. 
- A. Control de calidad (Completitud y Contaminación)
- 3.A.1.	En el buscador de herramientas (panel izquierdo), escribir CheckM lineage_wf.
- 3.A.2.	Seleccionar tu colección Genomas_Mycobacterium, usando el icono de carpeta en el input.
- 3.A.3.	Ejecutar Run Tool.
- 3.A.4.	Qué obtener para tu PPT: Descarga la tabla de resultados. Verifica que todos tus genomas tengan >95% de completitud (Completeness) y <5% de contaminación (Contamination). Haz una tabla resumen bonita para la diapositiva de Resultados. 

B. Identidad Nucleotídica Promedio (ANI)
- 3.B.1.	Buscar la herramienta FastANI.
- 3.B.2.	En Query sequences y Reference sequences, seleccionar la colección Genomas_Mycobacterium (así compara todos contra todos).   Al poner la misma colección en ambos campos, FastANI realiza una comparación "todos contra todos" (all-vs-all). Es decir, compara cada uno de tus 13 genomas contra los otros 12, generando una matriz completa de 13 × 13 valores de identidad nucleotídica (ANI), que es exactamente lo que se necesita para demostrar qué especies superan o no el umbral del 95% en el Objetivo 1.
- 3.B.3.	Ejecutar Run Tool
- 3.B.4.	Se  Obtendra una matriz/tabla de porcentajes de similitud. El umbral de especie es 95%. Verás cómo las cepas de la misma especie tienen >98% de ANI entre sí, mientras que entre M. marinum (crecimiento lento) y el grupo M. abscessus/chelonae (crecimiento rápido) baja a ~75-80%. 

## Paso 4: Anotación Genómica (Prokka)
Para analizar el pangenoma y los genes ortólogos necesitas saber dónde están los genes en cada genoma.
- 4.1.	Buscar la herramienta Prokka.
- 4.2.	En Contigs to annotate, seleccionar la colección Genomas_Mycobacterium.
- 4.3.	En Genus, escribir Mycobacterium.
- 4.4.	Ejecutar Run Tool
- 4.5.	Prokka generará varias colecciones de salida. La más importante para el siguiente paso es la colección que termina en .gff (Prokka on collection: gff).

## Paso 5: Objetivo 2 — Análisis del Pangenoma (Roary)
Para alcanzar el Objetivo Específico 2 (core, accesorio y genes específicos). Buscar la herramienta Roary.
- 5.1.	En Input files (GFF3), seleccionar la colección.gff que salió de Prokka.
- 5.2.	Marca la opción para que genere el alineamiento de genes core (Create a multiFASTA alignment of core genes using PRANK -> poner Yes). ¡Esto es vital para el Paso 6
- 5.3.	Ejecutar Run Tool.
- 5.4.	Se obtendrá
- o	Summary statistics (archivo de texto): Te dirá exactamente cuántos genes pertenecen al Core genome (presentes en el 99-100% de las cepas), Soft-core, Shell y Cloud (genoma accesorio). Con estos números haces un gráfico de torta o barras en Excel/Canva.
- o	Gene presence and absence (CSV) + Herramienta Roary plots: Busca en Galaxy la herramienta Roary plots (o descarga el archivo gene_presence_absence.csv y el árbol de Roary) para generar la clásica matriz de presencia/ausencia de genes (bloques azules y blancos) que demuestra visualmente la arquitectura compartimentada de tu hipótesis.

## Paso 6: Objetivo 3 — Árbol Filogenómico en Nucleótidos (IQ-TREE)
Para logar el Objetivo Específico 3 (filogenia concatenada de genes ortólogos de copia única). 
- 6.1.	Buscar la herramienta IQ-TREE en Galaxy.
- 6.2.	En Alignment file, seleccionar el archivo Core gene alignment (core_gene_alignment.aln) que produjo Roary en el paso anterior.
- 6.3.	En Sequence type, seleccionar DNA (nucleótidos). 
- 6.4.	En Substitution model, dejar Auto (ModelFinder elegirá el mejor modelo evolutivo automáticamente).
- 6.5.	En Bootstrap, poner Ultrafast bootstrap con 1000 réplicas.
- 6.6.	Ejecutar Run Tool. 
- 6.7.	Descargar el archivo.treefile (formato Newick).
   
## Paso 7: Visualización profesional del Árbol (iTOL)
Para que tu árbol filogenómico se vea de nivel publicación científica en la exposición del miércoles:
- 7.1.	Entrar a iTOL (Interactive Tree Of Life) -> haz clic en Upload (es gratis, no requiere cuenta).
- 7.2.	Subir el archivo.treefile que descargaste de IQ-TREE.
- 7.3.	En el panel flotante de iTOL:
- o	En Basic: poner en modo Rectangular, activa los Bootstrap values (números en los nodos) y enraízar el árbol haciendo clic en la rama de tu outgroup (Nocardia asteroides) -> Tree structure -> Re-root the tree here.
- o	Colorear las etiquetas de los clados: un color para crecimiento lento (M. marinum) y otro color para crecimiento rápido (M. fortuitum, M. chelonae, M. abscessus). 
- 7.4.	Exportar la imagen en PNG o SVG de alta resolución (Export -> PNG -> 300 dpi).

# Conclusiones
- Identidad genómica (Objetivo 1): Los genomas cumplieron estándares estrictos de calidad (completitud >98.8%, contaminación <3.1%). FastANI confirmó que M. marinum, M. shottsii, M. pseudoshottsii y M. ulcerans comparten 97.88–99.10 % de identidad (≥95%)

- Arquitectura del pangenoma (Objetivo 2): De las 39,342 familias génicas, el 99.40 % corresponde al genoma accesorio (32.88% shell y 66.52%cloud) y solo 0.60 % (235 genes) al núcleo core, evidenciando un pangenoma abierto asociado a la adaptación acuática y virulencia.

- Filogenómica (Objetivo 3): El árbol de Máxima Verosimilitud (235 genes core, modelo GTR+F+I+R4) resolvió con 100 % de soporte bootstrap la divergencia entre linajes de crecimiento rápido (RGM) y crecimiento lento (SGM), validando la monofilia del complejo patógeno M. marinum.

- Proyección sanitaria: El flujo implementado establece una línea base genómica reproducible para clasificar futuros aislados locales de micobacterias en peces ornamentales de Lima, Perú. 

# Referencias bibliográficas
- Galaxy Community. (2024). The Galaxy platform for accessible, reproducible, and collaborative data analyses: 2024 update. Nucleic Acids Research, 52(W1), W83–W94.
- Jain, C., Rodriguez-R, L. M., Phillippy, A. M., Konstantinidis, K. T., & Aluru, S. (2018). High throughput ANI analysis of 90K prokaryotic genomes reveals clear species boundaries. Nature Communications, 9(1), 5114. (FastANI)
- Letunic, I., & Bork, P. (2024). Interactive Tree of Life (iTOL) v6: recent updates to the phylogenetic tree display and annotation tool. Nucleic Acids Research, 52(W1), W78–W82.
- Minh, B. Q., Schmidt, H. A., Chernomor, O., Schrempf, D., Woodhams, M. D., von Haeseler, A., & Lanfear, R. (2020). IQ-TREE 2: New models and efficient methods for phylogenetic inference in the genomic era. Molecular Biology and Evolution, 37(5), 1530–1534. 
- Page, A. J., Cummins, C. A., Hunt, M., Wong, V. K., Reuter, S., Holden, M. T., ... & Parkhill, J. (2015). Roary: rapid large-scale prokaryote pan genome analysis. Bioinformatics, 31(22), 3691–3693. 
- Parks, D. H., Imelfort, M., Skennerton, C. T., Hugenholtz, P., & Tyson, G. W. (2015). CheckM: assessing the quality of microbial genomes recovered from isolates, single cells, and metagenomes. Genome Research, 25(7), 1043–1055. 
- Seemann, T. (2014). Prokka: rapid prokaryotic genome annotation. Bioinformatics, 30(14), 2068–2069. 


