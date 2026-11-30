# ⚛ Laboratorio Virtual de Física

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white) ![Versión](https://img.shields.io/badge/versi%C3%B3n-1.0.0-blue) ![Licencia](https://img.shields.io/badge/licencia-MIT-green)

Aplicación educativa construida con Flutter que integra simulaciones interactivas para explorar fenómenos de **acústica y ondas, óptica y fluidos**. Los módulos incluyen visualización, manipulación de parámetros, material teórico y cuestionarios.

🌐 **Página del proyecto:** [Laboratorio Virtual de Física](https://isaiortiz.github.io/lab_virtual_fisica/)

## ✨ Características
- Simulaciones interactivas con parámetros ajustables.
- Visualización de fenómenos físicos.
- Teoría por módulo, incluyendo ecuaciones.
- Cuestionarios y generación de reportes PDF.
- Capturas de simulación acompañadas de notas de interpretación.

## 🧪 Módulos
| Área | Temas |
|---|---|
| **Acústica y ondas** | Ondas viajeras, interferencia, ondas estacionarias, ondas longitudinales, modos normales y condiciones de frontera. |
| **Óptica** | Reflexión, refracción, espejos curvos y lentes delgadas. |
| **Fluidos** | Principio de Bernoulli y temas de flujo de fluidos (módulos en desarrollo/planificados). |

## 📥 Descargar
Descarga la última versión desde [GitHub Releases](https://github.com/IsaiOrtiz/lab_virtual_fisica/releases/latest).

## 🛠 Ejecutar el proyecto
Requisitos: Flutter y Dart compatibles con el proyecto.

```bash
git clone https://github.com/IsaiOrtiz/lab_virtual_fisica.git
cd lab_virtual_fisica
flutter pub get
flutter run
```

Crear APK de Android:

```bash
flutter build apk --release
```

## 📂 Estructura
```text
lib/
├── main.dart
├── simulaciones/
├── cuestionarios/
└── widgets/
assets/
├── teoria/
├── fonts/
└── modelos/
docs/                 # Sitio de GitHub Pages
```

## 🗺️ GitHub Pages
El sitio informativo está en `docs/index.html`. Para publicarlo:
1. En el repositorio, entra a **Settings → Pages**.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama `main` (o la rama principal del proyecto) y la carpeta `/docs`.
4. Guarda. GitHub publicará el sitio en la URL del proyecto.

## 🤝 Contribuciones
Reporta errores o propone mejoras mediante [Issues](https://github.com/IsaiOrtiz/lab_virtual_fisica/issues).

## 📄 Licencia
Licencia [MIT](LICENSE).

---
Desarrollado por [Isai Ortiz](https://github.com/IsaiOrtiz).
