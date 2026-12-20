# EduFlow — Open-Source Smart Learning Platform

EduFlow is a responsive, browser-based learning workspace for teachers and students. It brings lesson planning, quiz creation, flashcards, student records, and classroom analytics into one clean interface.

> **Version:** 1.0.0 · **License:** MIT · **Status:** MVP

## Features

- **Dashboard:** At-a-glance lesson, quiz, student, and performance summaries.
- **Lesson planner:** Create, edit, search, and delete lessons; record subject, grade, date, duration, objective, and status.
- **Quiz builder:** Build multiple-choice quizzes with configurable answer options and correct answers. Preview and attempt quizzes with an instant score.
- **Flashcards:** Create, browse, flip, and delete revision cards.
- **Student directory:** Add learners and record grade, email, and a current score.
- **Analytics:** View class average and score-band distribution.
- **Workspace settings:** Update the profile, export a JSON backup, or restore sample data.
- **Local-first storage:** Data persists in the current browser using `localStorage`; no account or API key is required.
- **Responsive UI:** Desktop, tablet, and mobile layouts.

## Screenshots

Add screenshots or a short demo GIF here after running the app. Suggested files: `docs/dashboard.png`, `docs/lesson-planner.png`, and `docs/quiz-builder.png`.

## Requirements

- Node.js 18.18+ (Node.js 20 LTS recommended)
- npm 9+

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/eduflow.git
   cd eduflow
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL printed by Vite (normally `http://localhost:5173`).

## Production build

```bash
npm run build
npm run preview
```

The production-ready static site is generated in the `dist/` directory.

## Project structure

```text
eduflow/
├── index.html
├── package.json
├── README.md
├── LICENSE
├── .gitignore
└── src/
    ├── main.js
    └── styles.css
```

## Data and privacy

EduFlow v1 stores workspace data in the browser's `localStorage`. This means:

- Data is specific to the browser profile and device being used.
- Clearing browser site data can remove the saved workspace.
- There is no server-side account, cloud sync, access control, or multi-user collaboration in this MVP.
- Do not use this version to store sensitive student information or confidential records.
- Use **Settings → Export JSON** to create a backup.

## Accessibility and browser support

The interface uses semantic HTML, labelled form controls, keyboard-operable buttons, and responsive layouts. The app is intended for current versions of Chrome, Edge, Firefox, and Safari. A network connection is needed to load the optional Google Fonts stylesheet; the app itself does not depend on a remote API.

## Roadmap

- [ ] Backend API and database persistence
- [ ] Secure authentication and teacher/student roles
- [ ] Class groups and assignment sharing
- [ ] Import/export for lesson and quiz formats
- [ ] Rich-text lesson editor and printable worksheets
- [ ] Question banks, quiz timers, and detailed attempt history
- [ ] Accessibility audit and automated test suite
- [ ] Internationalisation and additional language support

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push the branch: `git push origin feature/your-feature`.
5. Open a pull request with a clear description and testing notes.

For bug reports, include steps to reproduce, expected behaviour, actual behaviour, and browser/Node versions where relevant.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

Built as an open-source starting point for better learning experiences.
