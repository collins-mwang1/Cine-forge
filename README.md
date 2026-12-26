# CineForge AI

**From script to screen, intelligently.**

CineForge AI is a pre-production assistant for filmmakers, students and independent creators. It turns scripts and raw ideas into scene breakdowns, storyboards, mood suggestions and production guidance.

## Why CineForge

Film pre-production usually demands time, specialist skills and expensive software. Independent creators often struggle to turn a written concept into a visual plan. CineForge brings scripting, storyboarding, creative guidance and collaboration into one place.

## Features

**Script Intelligence Engine**
- Turns raw ideas into structured scripts
- Breaks down and analyses scripts scene by scene
- Extracts characters and dialogue
- Analyses narrative tone, flow and pacing

**Visual Storyboard Generator**
- Generates scene visuals from descriptions
- Keeps a consistent style across scenes
- Supports custom prompts and styles
- Exports storyboards

**Creative Guidance**
- Mood and atmosphere suggestions
- Lighting and cinematography recommendations
- Location suggestions
- Production checklists

**C-Space Collaboration**
- Real-time messaging and collaboration
- Project sharing and permissions
- Feedback and annotations
- Version history for scripts and storyboards
- Creative community engagement

**Platform**
- User authentication and private projects
- Online and offline use
- Responsive design

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Three.js, Tailwind CSS |
| Backend | Python 3.12, Flask |
| Database | MySQL 8.0 |
| AI services | Gemini, Grok |
| Real-time | Socket.IO, Firebase Firestore |

## Getting Started

### Prerequisites

- Python 3.12 or higher
- Node.js 16 or higher
- MySQL 8.0 (XAMPP can be used for local development)

### 1. Clone the repository

```bash
git clone https://github.com/collinsndege/cineforge-ai.git
cd cineforge-ai
```

### 2. Set up the backend

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Add your API keys and database settings to `.env`.

### 3. Set up the database

1. Start MySQL (for example, from the XAMPP control panel).
2. Create a database named `cineforge_ai`.
3. Run the database migrations.

### 4. Run the app

Start the backend:

```bash
python app.py
```

In a second terminal, start the frontend:

```bash
cd frontend
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Usage

1. Sign up with your email and password.
2. Click **Create Project** on the dashboard.
3. Paste your script or raw idea.
4. Let CineForge analyse and structure it.
5. Generate storyboards and review the suggestions.
6. Invite your team to C-Space.
7. Export your production assets.

## Database

MySQL stores:

- User accounts and authentication
- Projects and metadata
- Script versions and scene breakdowns
- Storyboard panels and generated images
- Collaboration messages and user roles
- Production checklists and tasks

## Testing

The test strategy covers unit, API integration, end-to-end and AI service validation tests. Continuous integration uses GitHub Actions.

```bash
pytest --cov                    # Backend
cd frontend && npm test         # Frontend (React Testing Library)
```

## Deployment

| Component | Target |
|---|---|
| Backend | Heroku or Render |
| Frontend | Vercel or Netlify |
| Database | Managed MySQL (e.g. AWS RDS) |
| Generated images | Cloud storage |

**Desktop version:** packaged with Electron for Windows, macOS and Linux, with a local database and file caching for offline use.

## Contributing

Contributions are welcome, especially in UI/UX, AI models and prompts, performance, documentation, bug fixes and testing.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes and test them.
4. Submit a pull request with a clear description.

Please follow PEP 8 for Python and the Airbnb React Style Guide for the frontend, and keep documentation up to date.

## License

**COLLINS LICENSE**
Copyright (c) 2026 Collins Ndege Mwangi. All rights reserved.

1. **Grant of rights:** Permission is granted to use, copy, modify, merge, publish, and distribute the software, subject to the following conditions.
2. **Attribution:** The copyright notice and permission notice must be included in all copies.
3. **Academic use:** Students, researchers, and educational institutions may use this software for academic purposes without restriction with proper attribution.
4. **Commercial use:** Commercial use requires written permission from the copyright holder.
5. **No warranty:** The software is provided "as is" without warranty of any kind.
6. **Liability:** In no event shall the authors be liable for any claims or damages.

For commercial licensing, contact [collins@malkaf.co.ke](mailto:collins@malkaf.co.ke).

## Support

- **Bugs:** GitHub Issues
- **Questions:** GitHub Discussions
- **Direct enquiries:** [collins@malkaf.co.ke](mailto:collins@malkaf.co.ke)

**Maintainer:** Collins Mwangi

## Acknowledgments

Thanks to the open source AI community and to contributors from the film and creative industries.
