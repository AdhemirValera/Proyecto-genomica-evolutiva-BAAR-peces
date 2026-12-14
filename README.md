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
## 5.1 La primera fase de curaduría y control de calidad
se realizará la descarga automatizada de los ensamblajes RefSeq mediante NCBI Datasets CLI, verificando las métricas de completitud y contaminación reportadas por CheckM, así como el tamaño genómico y el porcentaje de contenido GC con SeqKit (generando los reportes qc_metadatos.tsv y stats_seqkit.tsv).
## 5.2 La segunda fase de similitud genómica global
Se empleará FastANI sobre los genomas completos en nucleótidos (.fna) para calcular la Identidad Nucleotídica Promedio (ANI) todos-contra-todos (matriz_fastani.tsv) y evaluar la delimitación evolutiva de las especies respecto al umbral clásico del 95 %.  
## 5.3 La tercera fase de inferencia del pangenoma
Se utilizará OrthoFinder sobre los proteomas anotados (.faa) para agrupar las familias de genes ortólogos —evitando el ruido por saturación mutacional entre especies distintas— y cuantificar la proporción del genoma central (core), el genoma accesorio y los genes únicos de cada linaje (Orthogroups.GeneCount.tsv).
## 5.4 La cuarta fase de filogenómica en nucleótidos
Se extraerán mediante Biopython las secuencias originales en ADN (.ffn) de 20 genes core estrictamente de copia única, los cuales serán alineados individualmente con MAFFT y concatenados en una supermatriz con SeqKit. A partir de este alineamiento se inferirá un árbol filogenético de Máxima Verosimilitud en IQ-TREE 2 bajo el modelo de sustitución nucleotídica GTR+G con 1000 réplicas de bootstrap (arbol_core_nucleotidos.treefile). 
## 5.5 la quinta fase de visualización de resultados
El árbol enraizado será editado y anotado en la plataforma web iTOL, mientras que los mapas de calor (heatmaps) de identidad ANI y los gráficos de composición del pangenoma se generarán en Python mediante las librerías Pandas, Seaborn y Matplotlib.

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


