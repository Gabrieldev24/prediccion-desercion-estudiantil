# 🎓 Solitarios — Predicción de Deserción Estudiantil

Aplicación web desarrollada con **Next.js**, **React** y **TensorFlow.js** para analizar el rendimiento académico (como calificaciones) y estimar el riesgo de deserción estudiantil. Incluye acceso mediante autenticación/registro de usuarios para consultar predicciones dentro del sistema.

---

## ✨ Características principales

* **Predicción basada en notas:** Evalúa calificaciones y datos académicos mediante un modelo entrenado con **TensorFlow.js** para identificar posibles casos de deserción.
* **Interfaz moderna y adaptable:** Construida con componentes en React, estilos tipo tarjeta (`Card`), soporte para modo oscuro (`dark`) y ambientación visual con degradados azul e índigo.
* **Flujo de acceso al sistema:** Pantalla de creación de cuenta (`Crear Cuenta`) y acceso al panel de predicción.
* **Ejecución ágil en el navegador:** Aprovecha **TensorFlow.js** para ejecutar inferencias del lado del cliente sin depender de un servicio externo de ML.

---

## 🛠️ Tecnologías utilizadas

* **Framework:** Next.js
* **Librería de UI:** React
* **Machine Learning:** TensorFlow.js (red neuronal para clasificación/predicción de riesgo)
* **Estilos e íconos:** CSS / Tailwind CSS y `lucide-react` (`GraduationCap`)
* **Control de versiones:** Git & GitHub

---

## 🚀 Instalación y ejecución local

```bash
# Clonar el repositorio
git clone [https://github.com/Gabrieldev24/solitarios-desercion-predictor.git](https://github.com/Gabrieldev24/solitarios-desercion-predictor.git)
cd solitarios-desercion-predictor

# Instalar dependencias
npm install

# Iniciar el servidor de desarrollo
npm run dev
