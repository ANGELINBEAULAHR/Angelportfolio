# Angelin Beaulah R — Portfolio

A static site: `index.html` plus the `assets/` folder. No build step.

## 1. Make the contact form deliver to your inbox (2 minutes, one time)
Messages go through FormSubmit to **angelinbeaulahr71@gmail.com**.
1. Deploy the site (steps below).
2. Open the live site and send yourself one test message from the form.
3. FormSubmit emails you an activation link. Click it once.
After that, every message from a visitor arrives in your Gmail, with their address set as Reply-To.
It only works on the hosted site (https), not when you open index.html as a file.

## 2. Put it on GitHub
```
cd portfolio
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/ANGELINBEAULAHR/<repo-name>.git
git push -u origin main
```
(Create an empty repo on github.com first. Name it `ANGELINBEAULAHR.github.io` to get https://angelinbeaulahr.github.io.)

## 3. Deploy (pick one)
- **GitHub Pages:** repo Settings > Pages > Deploy from branch > `main` / root.
- **Vercel:** vercel.com > Add New Project > import the repo > Deploy.
- **Netlify:** app.netlify.com/drop, drag the folder in.

## 4. Share it
Add the live link to your LinkedIn profile (Contact info > Website, and Featured) and to your GitHub profile README.

## Edit later
- Project screenshots: replace `assets/project-1.jpg` (Lumora), `project-2.jpg` (Election Insights), `project-3.jpg` (Hybrid IDS).
- Email address: change `EMAIL` near the top of the main script in `index.html`.
- Font: the page asks for "Aalto Display" first and falls back to Bricolage Grotesque. Add an `@font-face` for it if you have the font file.
