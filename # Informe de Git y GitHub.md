# Informe de Git y GitHub  
**Autor:** Manuel Carrillo  
**Archivo:** README.md  
**Fecha:** 19 de octubre de 2025  

---

## ¿Qué es Git?

**Git** es un sistema que sirve para guardar y controlar los cambios que hacemos en nuestros proyectos.  
Con Git podemos volver a versiones anteriores, trabajar en grupo y subir nuestro código a **GitHub**, una plataforma en la nube donde se guardan nuestros repositorios.

---

##  Comandos principales de Git (explicados fácil)

| Comando | Explicación |
|----------|-------------|
| `git init` | Crea un nuevo repositorio en la carpeta actual. |
| `git status` | Muestra los archivos modificados y el estado del repositorio. |
| `git add .` | Prepara todos los archivos para guardarlos. |
| `git commit -m "mensaje"` | Guarda los cambios con un mensaje que los identifique. |
| `git log` | Muestra el historial de commits realizados. |
| `git remote add origin URL` | Conecta el proyecto local con el repositorio remoto de GitHub. |
| `git push -u origin main` | Envía los archivos locales al repositorio remoto (GitHub). |
| `git pull origin main` | Descarga cambios desde GitHub a tu proyecto local. |

---

##  Cómo subir un proyecto a GitHub (paso a paso)

### 1️ Crear el repositorio local
Abre tu carpeta del proyecto en **Visual Studio Code** o la terminal.  
Ejecuta:
```bash
git init
