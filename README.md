# German History Learning

A web app for learning German history through interactive lessons and
quizzes, with user profiles and progress tracking.

## Features

- Interactive lessons covering various topics in German history
- Quizzes to test knowledge and reinforce learning
- User profiles with progress and achievements
- Progress bar visualising learning progress
- Authentication and progress storage via Firebase

## Tech stack

- React 18 and TypeScript (Create React App / `react-scripts`)
- React Router, Framer Motion, Playfair Display (Fontsource)
- Firebase (Auth) and dotenv for configuration

## Getting started

```bash
git clone https://github.com/Sharkofwitch/german-history-learning.git
cd german-history-learning
npm install
npm start
```

Other scripts: `npm run build`, `npm test`, and
`npm run generate-content` for content generation. Firebase configuration
is expected via environment variables (see `src/config/`).

## Project structure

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
