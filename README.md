# Kernel PCA: Análisis de Componentes Principales No Lineal

## Objetivo
Implementar Kernel PCA desde cero y demostrar su superioridad sobre 
PCA clásico en datos con estructura no lineal.

## Descripción del método
Kernel PCA generaliza PCA al espacio de Hilbert inducido por una función 
kernel k(x,x') = ⟨φ(x), φ(x')⟩, permitiendo capturar estructura no lineal 
sin calcular φ explícitamente (truco del kernel).

Referencia: Schölkopf, Smola & Müller (1998), Neural Computation 10(5).

## Contenido del repositorio
- `Kernel_PCA_Proyecto_Final.ipynb` — implementación y experimentos
- `kernel_pca_report.tex` — informe matemático completo
- `kernel_pca_beamer.tex` — presentación Beamer
- `referencias.bib` — referencias bibliográficas

## Datos
Los datasets se obtienen directamente desde scikit-learn, 
no requieren descarga manual:
- `make_circles` — círculos concéntricos
- `make_moons` — medias lunas  
- `load_breast_cancer` — Breast Cancer Wisconsin

## Instrucciones de ejecución
1. Instalar dependencias:
pip install numpy matplotlib scikit-learn scipy

2. Abrir el notebook:
jupyter notebook Kernel_PCA_Proyecto_Final.ipynb

3. Ejecutar todas las celdas en orden (Kernel → Run All).# kernel-pca
Kernel PCA - Proyecto Final Machine Learning
