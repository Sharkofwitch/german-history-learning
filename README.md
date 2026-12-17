<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-v2-dark.svg">
  <img src="assets/readme/hero-v2-light.svg" width="100%" alt="German History Learning — interactive lessons and quizzes">
</picture>

<p align="center"><sub>REACT · TYPESCRIPT · FIREBASE · MIT</sub></p>

A web app for learning German history through interactive lessons and
quizzes, with user profiles and progress tracking.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg">
  <img src="assets/readme/divider-v2-light.svg" width="100%" alt="">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-features-v2-dark.svg">
  <img src="assets/readme/header-features-v2-light.svg" width="100%" alt="01 Features">
</picture>

- **Interactive lessons** covering various topics in German history
- **Quizzes** to test knowledge and reinforce learning
- **User profiles** with progress and achievements
- **Progress bar** visualising learning progress
- **Authentication and progress storage** via Firebase

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-tech-stack-v2-dark.svg">
  <img src="assets/readme/header-tech-stack-v2-light.svg" width="100%" alt="02 Tech stack">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/chips-v2-dark.svg">
  <img src="assets/readme/chips-v2-light.svg" width="100%" alt="Tech Stack: React 18, TypeScript, React Router, Framer Motion, Playfair Display, Firebase Auth, dotenv">
</picture>

- React 18 and TypeScript (Create React App / `react-scripts`)
- React Router, Framer Motion, Playfair Display (Fontsource)
- Firebase (Auth) and dotenv for configuration

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-getting-started-v2-dark.svg">
  <img src="assets/readme/header-getting-started-v2-light.svg" width="100%" alt="03 Getting started">
</picture>

```bash
git clone https://github.com/Sharkofwitch/german-history-learning.git
cd german-history-learning
npm install
npm start
```

Other scripts: `npm run build`, `npm test`, and
`npm run generate-content` for content generation. Firebase configuration
is expected via environment variables (see `src/config/`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-project-structure-v2-dark.svg">
  <img src="assets/readme/header-project-structure-v2-light.svg" width="100%" alt="04 Project structure">
</picture>

```text
src/
├── app.tsx       # application entry component
├── index.tsx     # React root
├── components/   # lessons, quizzes, profile and progress UI
├── containers/   # container components
├── contexts/     # React contexts
├── data/         # lesson and quiz data
├── services/     # authentication and progress services
├── config/       # configuration (e.g. Firebase)
├── types/        # TypeScript types
├── utils/        # helper functions
└── styles/       # stylesheets
public/           # static assets
```

## Contributing

Issues and pull requests are welcome.

## License

MIT, as declared in `package.json`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/footer-v2-dark.svg">
  <img src="assets/readme/footer-v2-light.svg" width="100%" alt="Jakob Szarkowicz · @Sharkofwitch">
</picture>
