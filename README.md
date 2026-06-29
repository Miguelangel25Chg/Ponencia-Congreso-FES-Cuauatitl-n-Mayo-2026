# Ponencia Congreso FES Cuauatitlán Mayo 2026
Video de la ponencia del Congreso de Matemáticas, 7 y 8 de mayo 
https://drive.google.com/file/d/1_ERAPn4b7Dbf9xMzwuGLObYvqD3uL291/view?usp=sharing
# Geometría dinámica: Parametrización y proyección estereográfica de dimensión dos

Este repositorio contiene las memorias oficiales, el aparato analítico y los recursos didácticos de la ponencia presentada en el **XVIII Congreso Internacional sobre la Enseñanza y Aplicación de las Matemáticas (CISEMAT 2026)**, organizado por la Universidad Nacional Autónoma de México (UNAM), Facultad de Estudios Superiores Cuautitlán, los días 7 y 8 de mayo de 2026.

**Registro Oficial:** ISSN 2448-7945  
**Institución:** FES Acatlán, UNAM

---

## 📌 Enfoque del Trabajo
A diferencia del tratamiento tradicional basado en Variable Compleja y Transformaciones de Möbius, este trabajo desarrolla la **parametrización** y la **proyección estereográfica** utilizando exclusivamente herramientas de **Cálculo Multivariable y Geometría Analítica**. 

El objetivo es permitir al estudiante visualizar dinámicamente la correspondencia biunívoca entre dos espacios con propiedades geométricas radicalmente distintas, transitando de una región del plano (curvatura gaussiana cero) a la esfera unitaria menos un punto (curvatura gaussiana positiva).

---

## 📐 Aparato Analítico Central

### 1. Parametrización Estereográfica ($L_E$)
Mapeo que asigna cada punto del plano $z=0$ (isomorfo a $\mathbb{R}^2$) a un punto en la esfera $\mathbb{S}_r^2 \backslash \{N\}$:

$$L_E(a,b) = \left( \frac{4r^2a}{a^2+b^2+4r^2}, \frac{4r^2b}{a^2+b^2+4r^2}, \frac{2r(a^2+b^2)}{a^2+b^2+4r^2} \right)$$

### 2. Proyección Estereográfica ($P_E$)
Mapeo inverso que proyecta un punto de la esfera $\mathbb{S}_r^2 \backslash \{N\}$ de vuelta al plano cartesiano real:

$$P_E(x,y,z) = \left( \frac{2rx}{2r-z}, \frac{2ry}{2r-z} \right)$$

---

## 💻 Aplicaciones e Interactivos Dinámicos
Para la implementación en el aula y la formulación de conjeturas geométricas por parte de los alumnos, se desarrollaron los siguientes interactivos dinámicos en GeoGebra:

* 🌐 **Visualización de la Parametrización Estereográfica:** [geogebra.org/m/r2k9fmrf](https://www.geogebra.org/m/r2k9fmrf)
* 🌐 **Visualización de la Proyección Estereográfica:** [geogebra.org/m/hdckwkcv](https://www.geogebra.org/m/hdckwkcv)

---

## 📂 Contenido del Repositorio
* `Memoria_CISEMAT_2026-436-447.pdf`: [https://matematicasfesc.cuautitlan.unam.mx/Memorias/Congreso18/imagenes/Memoria_CISEMAT_2026.pdf]
* Video del Congreso 7 y 8 de mayo de 2026:(https://drive.google.com/file/d/1_ERAPn4b7Dbf9xMzwuGLObYvqD3uL291/view?usp=sharing)

## 👥 Autores y Créditos
* **Mtro. Miguel Ángel Chávez García** (Diseño Analítico, Programación de Interactivos y Redacción de Contenidos)
* **Mat. Alejandro Martínez Ireneo** (Coautoría Institucional)
