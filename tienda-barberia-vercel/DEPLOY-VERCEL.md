# Cómo subir ELEMENTZ a Vercel

## ¿Qué subo a GitHub?

**Solo esta carpeta:** `tienda-barberia-vercel` (y todo lo que hay dentro).

Dentro debe ir:
- `index.html` — la página
- `assets/logo-elementz.png` — el logo
- `vercel.json` — configuración de Vercel
- `DEPLOY-VERCEL.md` — esta guía
- `.gitignore` — para no subir archivos innecesarios

**No subas** la carpeta padre "scraper" ni otros proyectos (scraper-villa-rica, etc.). Solo el contenido de `tienda-barberia-vercel`.

---

## Cómo subir a Vercel

Puedes hacerlo **directo desde tu computadora** (sin GitHub) o **conectando GitHub** para que cada cambio se publique solo.

---

## Opción A: Subir directo desde tu PC (sin GitHub)

**Ventaja:** Rápido, no necesitas cuenta de GitHub.

### Paso 1: Crear cuenta en Vercel (si no tienes)
1. Entra a **[vercel.com](https://vercel.com)** y haz clic en **Sign Up**.
2. Regístrate con tu email o con Google/GitHub (aunque no vayas a usar GitHub para el código).

### Paso 2: Instalar Vercel CLI (opcional pero útil)
Abre la **Terminal** y ejecuta:

```bash
npm install -g vercel
```

(Si no quieres instalar nada, usa el **Paso 3 alternativo** más abajo.)

### Paso 3: Desplegar desde la Terminal
1. Abre la Terminal.
2. Ve a la carpeta del proyecto:

```bash
cd /Users/deynerlemus/Desktop/scraper/tienda-barberia-vercel
```

3. Ejecuta:

```bash
vercel
```

4. La primera vez te preguntará:
   - **Set up and deploy?** → **Y** (sí).
   - **Which scope?** → tu usuario (Enter).
   - **Link to existing project?** → **N** (no).
   - **Project name?** → Enter (usa el nombre que sugiere, ej. `tienda-barberia-vercel`) o escribe uno, ej. `elementz-distribuciones`.
   - **In which directory is your code?** → **./** (Enter).

5. Cuando termine, verás una URL tipo:  
   **https://tienda-barberia-vercel-xxx.vercel.app**  
   Esa es tu página publicada.

### Paso 3 alternativo: Subir sin Terminal (drag & drop)
1. Entra a **[vercel.com/new](https://vercel.com/new)**.
2. Arrastra la carpeta **`tienda-barberia-vercel`** (desde el Finder) a la zona donde dice “Import Project” / “Drop your project here”.
3. O haz clic en **“Browse”** y selecciona la carpeta `tienda-barberia-vercel`.
4. Vercel detectará que es un proyecto estático. Haz clic en **Deploy**.
5. En unos segundos tendrás la URL de tu sitio.

---

## Opción B: Subir primero a GitHub y luego conectar Vercel

**Ventaja:** Cada vez que hagas `git push`, Vercel volverá a publicar solo. Ideal si vas a cambiar la página seguido.

### Paso 1: Crear un repositorio en GitHub
1. Entra a **[github.com](https://github.com)** e inicia sesión.
2. Clic en **“+”** → **New repository**.
3. Nombre del repo, por ejemplo: **`elementz-distribuciones`**.
4. Elige **Public** y no marques “Add a README”.
5. Clic en **Create repository**.

### Paso 2: Subir la carpeta del proyecto a GitHub desde la Terminal
1. Abre la Terminal.
2. Ve a la carpeta del proyecto:

```bash
cd /Users/deynerlemus/Desktop/scraper/tienda-barberia-vercel
```

3. Inicializa Git (si esa carpeta aún no es un repositorio):

```bash
git init
```

4. Añade todos los archivos:

```bash
git add .
```

5. Primer commit:

```bash
git commit -m "Sitio ELEMENTZ listo para Vercel"
```

6. Conecta con tu repo de GitHub (cambia `TU_USUARIO` y `elementz-distribuciones` si usaste otro nombre):

```bash
git branch -M main
git remote add origin https://github.com/TU_USUARIO/elementz-distribuciones.git
git push -u origin main
```

7. Te pedirá usuario y contraseña de GitHub. Si usas **token** en lugar de contraseña, úsalo cuando pida la contraseña.

### Paso 3: Conectar el repo con Vercel
1. Entra a **[vercel.com/new](https://vercel.com/new)**.
2. Elige **“Import Git Repository”**.
3. Conecta GitHub si no lo has hecho (Authorize Vercel).
4. Selecciona el repositorio **elementz-distribuciones** (o el nombre que hayas usado).
5. En **Root Directory** deja **./** o asegúrate de que apunte a la raíz del repo.
6. Clic en **Deploy**.
7. Cuando termine, tendrás la URL de tu sitio. Cada vez que hagas `git push` a `main`, Vercel volverá a desplegar.

---

## Resumen rápido

| Si quieres…                         | Haz esto                                      |
|-------------------------------------|-----------------------------------------------|
| Publicar ya, sin tocar GitHub      | **Opción A**: Terminal `vercel` o arrastrar carpeta en vercel.com/new |
| Que se actualice al hacer push      | **Opción B**: Subir a GitHub y conectar ese repo en Vercel |

---

## Después del primer deploy

- **URL:** La verás en el panel del proyecto en Vercel (ej. `https://tu-proyecto.vercel.app`).
- **Dominio propio:** En Vercel → tu proyecto → **Settings** → **Domains** puedes añadir tu propio dominio.
- **Cambios (Opción A):** Vuelve a ejecutar `vercel` en la carpeta `tienda-barberia-vercel` o a subir la carpeta de nuevo.
- **Cambios (Opción B):** Haz cambios, luego `git add .`, `git commit -m "mensaje"`, `git push`; Vercel desplegará solo.
