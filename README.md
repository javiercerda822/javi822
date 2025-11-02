👨‍💻 Actividad Formativa: Exploración de IA con GitHub Copilot

## Objetivo
[cite_start]El objetivo fue explorar las tendencias emergentes en Inteligencia Artificial utilizando GitHub Copilot como herramienta de asistencia para la generación de código, siguiendo la guía proporcionada[cite: 7].

---

## 1. Configuración Inicial del Repositorio

Se siguieron los pasos iniciales para preparar el entorno de trabajo:

* [cite_start]**Cuenta de Estudiante:** Se solicitó y accedió a la cuenta de GitHub (alternativa gratis) para asegurar la activación de GitHub Copilot[cite: 16, 23].
* [cite_start]**Creación del Repositorio:** Se creó un repositorio privado llamado **`sistema_de_recomendaciones.py`**[cite: 52].
* **Entorno de Trabajo:** Se utilizó **GitHub Codespaces** (el entorno de la nube) para trabajar directamente en el navegador, lo que reemplaza la clonación local y permite el acceso inmediato a Copilot.

    [![alt text](<Captura de pantalla 2025-11-02 165812.png>)]

---

## 2. Generación de Código con GitHub Copilot

El objetivo principal fue generar el archivo **`recommendation_system.py`** utilizando las sugerencias de la IA.

1.  [cite_start]**Creación del Archivo:** En el Codespace, se creó el archivo `recommendation_system.py`[cite: 80].
2.  **Instrucción para Copilot:** Se guio a Copilot con un comentario descriptivo inicial para indicar la tarea a realizar:
    ```python
    # Implementar un sistema de recomendación de productos usando el algoritmo K-Nearest Neighbors (KNN)
    ```
3.  **Resultado de la IA:** Copilot generó la estructura de una clase **`KNNRecommender`**, una implementación robusta de filtrado colaborativo basada en ítems, con métodos para entrenamiento y recomendación (`fit` y `recommend`).
4.  **Verificación:** El código fue completado con un bloque de ejemplo para probar la funcionalidad de la clase.

<!-- * **Evidencia del Código Generado: ](<imagen de codigo.png>)

---

## 3. Documentación y Sincronización

1.  **Documentación (Paso 14):** Se creó y editó este archivo **`README.md`** para incluir esta explicación detallada del proceso y las capturas de pantalla, tal como lo requiere la guía.
2.  **Sincronización (Pasos 15 y 16):** Finalmente, se usó la terminal en Codespaces para subir todos los cambios al repositorio de GitHub:

    ```bash
    git add .
    git commit -m "Documentación del README finalizada con evidencias"
    git push
    ```

* **Evidencia de Sincronización:** [Captura de pantalla de la terminal de Codespaces mostrando la ejecución exitosa de los comandos 'git add', 'git commit' y 'git push']

---

## 📋 Conclusión

La actividad demostró la capacidad de GitHub Copilot para generar código complejo de Machine Learning (sistemas de recomendación) de manera rápida y eficiente, cumpliendo con el objetivo de explorar las tendencias de la IA en el desarrollo.

El enlace para la revisión es: `https://github.com/[tu_usuario]/sistema_de_recomendaciones.py`

---

Una vez que este `README.md` esté completo y subido, puedes crear tu documento de entrega final (Paso 17). ¿Estás listo para ejecutar los comandos de Git para subir esta documentación final?