# Talha Saleem — Personal Portfolio

A responsive personal portfolio built with **HTML, CSS and vanilla JavaScript**, using the Obsidian + Gold theme.

## Project structure

```text
obsidian_gold_portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── profile-placeholder.svg
│   ├── project-travel.svg
│   ├── project-ucrs.svg
│   ├── project-pharmacy.svg
│   └── travel-*.*
├── projects/
│   ├── travel-tourism.html
│   ├── course-registration.html
│   └── e-pharmacy.html
└── README.md
```

## Project detail pages and GitHub links

Each card in `index.html` opens a separate page inside `projects/`. The detail pages describe the uploaded project archives and reserve a place for the GitHub repository link.

After creating each repository on GitHub, send me the three repository URLs and they can be inserted into the pages as working buttons. Do not leave placeholder GitHub URLs in the final submitted portfolio.

## Run locally

1. Extract the ZIP.
2. Open the folder in VS Code.
3. Open `index.html` in a browser or use Live Server.
4. Click each project card to test its detail page.

## Personalize before submission

1. Replace `images/profile-placeholder.svg` with your own profile picture and update the image path in `index.html`.
2. Add real screenshots captured from each project. The Travel & Tourism page currently uses image assets found in the supplied project archive; they are not screenshots of a running application.
3. Check every project description and ensure it reflects your own contribution.
4. Add the real GitHub repository links after pushing the project files.
5. Replace the email and social links in the contact section with your real links.

## Upload the portfolio to GitHub

Create an empty repository for the portfolio. In a terminal opened inside this folder, run:

```bash
git init
git add .
git commit -m "Add personal portfolio with project detail pages"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-PORTFOLIO-REPOSITORY.git
git push -u origin main
```

## Important before publishing project source

- Review all files for passwords, database credentials, personal data and private connection strings.
- Upload source code and necessary resources, not IDE metadata or compiled output by default.
- Add a README to each project repository explaining setup and required dependencies.
- For the E-Pharmacy archive supplied here, the source currently contains only a JavaFX starter window. Update its page after implementing the actual project functionality.

## Technologies

HTML5 · CSS3 · Vanilla JavaScript · Git · GitHub


## Project detail pages

Each project card opens a separate page in `projects/`. The Online Sports Shop page includes the screenshot supplied for the portfolio. Replace the repository placeholders after publishing each project to GitHub. Screenshots are stored in `images/` and referenced using relative paths.
