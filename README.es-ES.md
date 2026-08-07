

# ScreenGPT-Vision – Un compañero amigable para tu escritorio

## ¡Hola, exploradores de GPT! 🚀

He reunido un pequeño proyecto secundario llamado **ScreenGPT-Vision**. Piensa en él como una conversación casual con GPT-4, pero desde la comodidad de tu escritorio y con un toque especial: la capacidad de incluir imágenes. ¡Sí, ahora hacer preguntas sobre esas fastidiosas capturas de pantalla o cualquier rompecabezas visual está a solo un clic o un acceso rápido de distancia!

## ¿De qué se trata todo esto? 🤔

¿Alguna vez has estado inmerso en el trabajo y te has encontrado con un mensaje de error tan críptico como un manuscrito antiguo? O quizás has tenido una ecuación matemática mirándote desde una foto, pidiendo ser resuelta. En lugar de cambiar de pestañas y navegar por sitios web, ¿por qué no simplemente presionar una tecla, tomar una captura de pantalla y empezar a preguntar? ¡Esa es la conveniencia que ScreenGPT-Vision lleva a tu escritorio!

## Características (Lo más destacado) 🎉

- **Chatea con GPT-4**: Simplemente escribe tu pregunta y voilà – sabiduría de GPT-4.
- **Magia de capturas de pantalla**: Captura el contenido de tu pantalla y deja que GPT-4 haga el trabajo pesado.
- **Cola de solicitudes**: Encola esas capturas de pantalla y envía todas tus consultas de una vez.
- **Simplicidad de atajos**: Presiona Ctrl+Shift + P y tu captura de pantalla estará lista para ser analizada. Ctrl + W para enviar tus mensajes rápidamente.
- **Extremadamente ligero**: Una aplicación minimalista que no carga tu máquina.

## La historia detrás 📚

Juntada en solo 3 días, esta aplicación es mi humilde incursión en el desarrollo de escritorio: sin experiencia previa, solo mucha búsqueda en Google y algo de ayuda de mi mentor de código, [Code Mentor GPT](https://chat.openai.com/g/g-zdGAIuWTl-code-mentor) (incluso ayudó a editar este README). El código puede ser tosco en los bordes y la interfaz no ganará concursos de belleza, pero hace su trabajo. Si esta pequeña herramienta despierta tu interés, estoy completamente a favor de una segunda ronda de desarrollo. Piensa en localización de objetos, acciones automatizadas... ¡el cielo es el límite!

## ¡Únete a la diversión! 🎈

¿Encontraste este repositorio y te parece interesante? Dale una estrella, haz un fork, envía solicitudes de extracción o simplemente difunde la buena palabra: cada poco de apoyo cuenta. Tu interés es el combustible para el crecimiento de este proyecto. ¡Hagamos que el chat de IA en el escritorio sea una realidad!

## Nota de compatibilidad 🍏

No es compatible con macOS


## ¡Míralo en acción! 📹

## ¡Míralo en acción! 📹

¿Curioso por ver ScreenGPT-Vision en acción? He reunido algunas capturas de pantalla para mostrarte lo fácil y divertido que es usarlo:

### Demostración de localización de objetos en pantalla
<img src="images/locate_folder.png" width="400px" alt="Locate Object on Screen Demo">

### Hacer preguntas sobre gráficos
<img src="images/vit_paper.png" width="400px" alt="Ask Question About Graphs">

### Obtener LaTeX de ecuaciones matemáticas
<img src="images/LaTeX.png" width="400px" alt="Get LaTeX of Math Equations">

### Obtén guía para crear tu página de aterrizaje
<img src="images/landing_page.png" width="400px" alt="Get Guided to Build Your Landing Page">

Cada imagen es una instantánea de la aplicación en uso, mostrando las diversas características en acción.



## Cómo ponerlo en marcha 🛠️

### Requisitos previos

- Python 3.8+
- Clave API de OpenAI (¿No tienes una? ¡No te preocupes! Ve a la [página de claves API de OpenAI](https://platform.openai.com/api-keys) para obtener la tuya.)
- Docker (opcional, para la configuración con Docker)

### Instalación

#### Clonar el repositorio
   ```bash
   git clone https://github.com/AmT42/ScreenGPT-Vision.git
   cd ScreenGPT-Vision
   ```
#### Crear un archivo .env
Dentro del directorio ScreenGPT-Vision, crea un archivo llamado .env. 
**Sistemas basados en Unix (Linux, macOS, etc.)**
   ```bash
   touch .env
   ```
**Windows**
  ```bash
   type nul > .env
   ```
#### Agregar tu clave API al archivo .env
Abre tu nuevo archivo .env con tu editor de texto favorito y agrega la siguiente línea:
OPEN_API_KEY=your-openai-key

#### Con Docker  
1. **Ejecutar docker compose**
   ```bash
   docker-compose up --build
   ```
#### Ejecutar el Frontend
1. Instalar PyQT5 para ejecutar el frontend
    ```bash
    pip install -r requirements_GUI.txt
    ```
2. En una terminal separada, ejecuta el siguiente comando:
    ```bash
    python GUI/app.py
    ```


#### Sin Docker  
1. **Instalar dependencias**
   ```bash
   pip install -r requirements.txt
   ```
2. **Iniciar el Backend**
   ```bash
   uvicorn app.main:app --reload
   ```

#### Ejecutar el Frontend
En una terminal separada, ejecuta el siguiente comando:
```bash
 python GUI/app.py
 ```
## Uso

[Incluye instrucciones sobre cómo usar la aplicación, junto con cualquier captura de pantalla o video si están disponibles.]

## ¿Quieres contribuir? 🤝

¡Si tienes ideas o código para mejorar esta aplicación, estoy atento! Contribuir es simple:

1. Haz un fork de este repositorio.
2. Crea una rama para tu nueva característica increíble (`git checkout -b amazing-feature`).
3. Realiza un commit de tus cambios (`git commit -m 'Add some awesomeness'`).
4. Envía los cambios a la rama (`git push origin amazing-feature`).
5. Crea una nueva Pull Request.

## Licencia

Este proyecto está licenciado bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

## Citación 📄

Si terminas usando ScreenGPT-Vision en tu trabajo, una mención sería súper genial:

```bibtex
  @misc{ScreenGPT-Vision,
    author = "AmT42",
    title = "ScreenGPT-Vision for Desktop",
    year = "2023",
    url = "https://github.com/AmT42/ScreenGPT-Vision"
  }
  ```

## Contacto

AmT42 - ahmet_celebi@hotmail.fr / https://www.linkedin.com/in/ahmet-celebi-973b63197/


Enlace del proyecto: https://github.com/AmT42/ScreenGPT-Vision

    
=======
