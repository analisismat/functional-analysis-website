# Functional Analysis Research Network — website

First editable design for **functional-analysis.org**. All public-facing pages are in English. This is a static website: no framework, build command, database, external fonts or JavaScript is required.

## Review before publication

This package is a local working draft. No repository has been created or published by the preparation of this package.

- Confirm the network description, research directions and proposed coordination/contact point (Alfred Peris, aperis@upv.es).
- The People page lists the existing Masullo audit collaboration and its advisory board, supplied by Alfred. It does **not** assert that all of those researchers have joined the broader network. Confirm the directory, affiliations, spelling and consent before publication.
- The arXiv entry was checked against the public v2 abstract (title and author list); review the remaining bibliography and presentation in Publications. The preprint is presented as related research, not a publication formally attributed to the network.
- The initial audit is described at a high level. No private manuscript material, correspondence, review findings nor counterexamples are included. Keep internal working files outside this public repository.
- Review the dates and phrasing on News before launch.

## Local viewing

Extract the ZIP and open `index.html` in your browser. The menu, CSS, image and relative links work directly from the extracted folder. For a local server, if Python is installed:

```sh
python -m http.server 8000
```

Open http://localhost:8000.

## Structure / page editing

| File | Purpose |
| --- | --- |
| `index.html` | Homepage, mission, research themes and initial projects |
| `research.html` | Research areas and project descriptions |
| `people.html` | Directory of the initial audit collaboration and advisory board |
| `publications.html` | Publications and references |
| `news.html` | News, activities and forthcoming events |
| `contact.html` | Coordination point and collaboration information |
| `assets/style.css` | Typography, colours, layout and mobile styles |
| `assets/fourier-approximation.png` | Original Fourier approximation illustration |
| `assets/favicon.png` | Browser tab icon |
| `CNAME` | Custom GitHub Pages domain |
| `.nojekyll` | Serve static files without Jekyll processing |

You can edit these pages with a text editor. To add a researcher, duplicate one `<article class="person">…</article>` block in people.html and replace the three fields (name, institution, country). To add a paper, duplicate a `<article class="publication">…</article>` in publications.html. To add news, duplicate a `<article class="news-item">…</article>` in news.html. The styling is shared automatically. If you add a new top-level page, copy the header/footer from another page and update the navigation in the six existing HTML files.

## Puesta en marcha con GitHub Desktop (en español)

1. Crea un repositorio nuevo en GitHub Desktop (por ejemplo `functional-analysis-website`) en la carpeta local que prefieras. Copia dentro los **contenidos** del ZIP, de modo que `index.html`, `assets/`, `CNAME` y `.nojekyll` queden en la raíz del repositorio. No incluyas informes privados.
2. Abre inicialmente `index.html` en tu navegador y revisa el contenido. En GitHub Desktop haz un commit, por ejemplo «Initial website design».
3. Cuando la versión sea aprobada para difusión, pulsa **Publish repository**. Para GitHub Pages gratuito, elige un repositorio público (en GitHub Desktop, desmarca «Keep this code private»). No lo hagas si queda material reservado.
4. En GitHub, abre el repositorio y ve a **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, selecciona la rama `main` y la carpeta `/(root)` y guarda.
5. Comprueba el despliegue. Si lo deseas, primero prueba la URL de GitHub Pages sin el dominio personalizado: para ello retira temporalmente `CNAME` y configura el dominio en el paso siguiente. La URL depende de tu cuenta y del nombre del repositorio.

### Conectar functional-analysis.org (Namecheap)

Una vez adquirido el dominio y preparada la versión pública:

- Verifica la propiedad del dominio en GitHub siguiendo la documentación de dominios verificados; GitHub indicará qué registro TXT añadir en Namecheap.
- En **Settings → Pages**, establece `functional-analysis.org` como **Custom domain**. El archivo `CNAME` ya está preparado con ese nombre.
- En Namecheap, **Domain List → Manage → Advanced DNS**, si utilizas los DNS de Namecheap, añade los registros para el dominio raíz:

| Type | Host | Value |
|---|---|---|
| A Record | @ | 185.199.108.153 |
| A Record | @ | 185.199.109.153 |
| A Record | @ | 185.199.110.153 |
| A Record | @ | 185.199.111.153 |
| CNAME Record | www | TU-USUARIO.github.io |

Sustituye `TU-USUARIO` por el propietario real del repositorio (usuario u organización); no añadas el nombre del repositorio ni una ruta. Elimina registros de aparcamiento/redirección que entren en conflicto con @ o www, sin tocar registros de correo (MX) ni TXT de verificación. No uses comodines (*). Espera a que se valide el DNS y activa **Enforce HTTPS** cuando esté disponible.

Comprueba las instrucciones oficiales cuando configures el dominio:

- [Configurar GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Verificar un dominio personalizado](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
- [Configurar un dominio personalizado](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

### Actualizaciones ordinarias

Edita la página HTML correspondiente en tu ordenador; revisa el resultado en el navegador; haz **Commit to main** en GitHub Desktop y después **Push origin**. GitHub Pages desplegará los cambios de la rama configurada. No es necesario modificar Namecheap para cada actualización.

## Illustration

The homepage illustration is an original plot of Fourier orthogonal projections in L²(−π,π), with the target function
f(x) = exp(0.65 cos x) sin(2x + 0.25) + 0.23 cos(5x).
The plotted projections are the partial Fourier sums of orders 2 and 4, computed by numerical quadrature. The favicon and CSS brand mark were created for this draft. No stock images or third-party assets are used.
