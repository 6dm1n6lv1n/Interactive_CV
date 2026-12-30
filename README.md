# Lee Jia Khang (Alvin) – Interactive CV

A static CV site with no build step: `index.html`, `Lee_Jia_Khang_CV.pdf` and the photos in `assets/img/`.

## Publish with GitHub Pages
1. Create a new **public** repository on GitHub. Name it `<your-username>.github.io` to get `https://<your-username>.github.io/`, or any other name (for example `cv`) to get `https://<your-username>.github.io/cv/`.
2. Upload everything in this folder, including the `assets` folder and the hidden `.nojekyll` file. On the website: Add file > Upload files, then drag the contents in. Or use git:
   ```
   git init -b main
   git add .
   git commit -m "Add CV site"
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```
3. In the repository go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch `main` and folder `/ (root)`, then **Save**.
4. Wait a minute or two, then open the address shown at the top of the Pages settings.

## Update the content
- All text sits in the data arrays near the bottom of `index.html`: `X` (experience), `P` (projects), `S` (skills), `PB` (publications) and `ED` (education). The awards section is plain HTML above the projects section.
- Photos live in `assets/img/`. The `M` object maps each project or publication title to its photos and captions.
- Experience durations such as "3 yrs 11 mos" are calculated in the browser from the start dates, so they stay current.
- To refresh the PDF: open the site in Chrome, choose Print > Save as PDF, paper A4, and turn on **Background graphics**. A print layout is built in.

## Check before making it public
- Your phone number and email appear in the page header area. Remove them from `index.html` and the PDF if you do not want them public.
- Several event photos show students, visitors and children, and anyone can download images from a public repository.
- Project results (for example the 93% survey and 95% training-time figures) are self-reported.
