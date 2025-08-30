# 🍳 Gemini Recipe Finder - Sistema Distribuido de Recetas con IA

Un sistema distribuido que utiliza Google Gemini AI para generar recetas personalizadas, encontrar lugares de compra locales y crear informes en PDF. El sistema está implementado con Pyro4 para comunicación entre servidores distribuidos.

## 🚀 Características

- **Generación de Recetas con IA**: Utiliza Google Gemini 2.0 Flash para crear recetas personalizadas
- **Búsqueda de Lugares de Compra**: Encuentra los mejores lugares para comprar ingredientes en Ecuador
- **Generación de PDF**: Crea informes completos en formato PDF con receta e información de compra
- **Arquitectura Distribuida**: Sistema de 3 servidores conectados via Pyro4
- **Interfaz de Usuario Simple**: Cliente de consola fácil de usar

## 🏗️ Arquitectura del Sistema

El sistema está compuesto por 4 componentes principales:

### 1. Cliente (`cliente_gemini.py`)
- Interfaz de usuario que solicita el platillo y ubicación
- Se conecta al Servidor 1 via Pyro4
- Recibe y guarda el PDF generado

### 2. Servidor 1 (`servidor1_pyro_gemini.py`)
- **Puerto**: 9090
- **Función**: Generación de recetas con Gemini AI
- Se conecta al Servidor 2 para procesamiento adicional

### 3. Servidor 2 (`servidor2_pyro_gemini.py`)
- **Puerto**: 9091
- **Función**: Búsqueda de lugares de compra locales
- Utiliza Gemini AI para encontrar tiendas en Ecuador
- Se conecta al Servidor 3 para generar el informe final

### 4. Servidor 3 (`sevidor3_pyro_gemini.py`)
- **Puerto**: 9092
- **Función**: Generación de informes PDF
- Convierte la información en JSON estructurado
- Crea PDF con formato profesional usando FPDF

## 📋 Requisitos

### Dependencias Python
```bash
pip install Pyro4
pip install google-generativeai
pip install fpdf2
```

### API Key de Google Gemini
Necesitas una API key válida de Google Gemini AI. Configúrala en cada servidor:
```python
genai.configure(api_key="TU_API_KEY_AQUI")
```

## 🛠️ Instalación y Configuración

### 1. Clona el repositorio
```bash
git clone https://github.com/tuusuario/gemini-recipe-finder.git
cd gemini-recipe-finder
```

### 2. Instala las dependencias
```bash
pip install -r requirements.txt
```

### 3. Configura las API Keys
Edita los archivos de servidor y añade tu API key de Google Gemini:
- `servidor1_pyro_gemini.py`
- `servidor2_pyro_gemini.py` 
- `sevidor3_pyro_gemini.py`

### 4. Configura las direcciones IP
Actualiza las direcciones IP en los archivos según tu configuración de red:
- Cliente → Servidor 1: `172.17.44.128:9090`
- Servidor 1 → Servidor 2: `100.89.141.78:9091`
- Servidor 2 → Servidor 3: `100.70.161.85:9092`

## 🚀 Uso

### 1. Inicia los servidores en orden
```bash
# Terminal 1 - Servidor 3
python sevidor3_pyro_gemini.py

# Terminal 2 - Servidor 2
python servidor2_pyro_gemini.py

# Terminal 3 - Servidor 1
python servidor1_pyro_gemini.py
```

### 2. Ejecuta el cliente
```bash
# Terminal 4 - Cliente
python cliente_gemini.py
```

### 3. Interactúa con el sistema
```
🍳  SERVIDOR DE RECETAS CON IA GEMINI  🍲
Escribe el platillo: Encebollado
Escribe el sector donde vives: Guayaquil Centro
```

### 4. Recibe tu PDF
El sistema generará un archivo `respuesta.pdf` con:
- Lista completa de ingredientes
- Lugares específicos donde comprar cada ingrediente
- Instrucciones paso a paso de preparación

## 📁 Estructura del Proyecto

```
socket_gemini/
├── cliente_gemini.py          # Cliente principal
├── servidor1_pyro_gemini.py   # Servidor de recetas
├── servidor2_pyro_gemini.py   # Servidor de lugares de compra
├── sevidor3_pyro_gemini.py    # Servidor generador de PDF
├── README.md                  # Este archivo
└── respuesta.pdf             # PDF generado (después del uso)
```

## 🔧 Configuración de Red

### Puertos Utilizados
- **9090**: Servidor 1 (Recetas)
- **9091**: Servidor 2 (Lugares de compra)
- **9092**: Servidor 3 (Generación PDF)

### IPs por Defecto
- Servidor 1: `172.17.44.128`
- Servidor 2: `100.89.141.78`
- Servidor 3: `100.70.161.85`

## 🐛 Solución de Problemas

### Error de Conexión
```
Error al conectar: No se pudo contactar al servidor
```
**Solución**: Verifica que todos los servidores estén ejecutándose y las IPs sean correctas.

### Error de API Key
```
Error de autenticación con Gemini AI
```
**Solución**: Verifica que tu API key de Google Gemini sea válida y esté configurada.

### Error de PDF
```
Error al guardar el archivo
```
**Solución**: Verifica permisos de escritura en el directorio del cliente.

## 🤝 Contribuciones

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## 👥 Autores

- Tu Nombre - *Trabajo inicial* - [TuUsuario](https://github.com/tuusuario)

## 🙏 Agradecimientos

- Google Gemini AI por la API de inteligencia artificial
- Pyro4 por facilitar la comunicación distribuida
- FPDF por la generación de documentos PDF

---

⭐ Si este proyecto te fue útil, ¡no olvides darle una estrella!
