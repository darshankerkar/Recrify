# Recrify

**Recruitment automation with interview integrity built in.** Recrify brings job posting, applications, resume screening, live interviews, coding assessments, and recruiter review into one hiring workflow. Its focus is to reduce opportunities for cheating in remote screening rounds and give recruiters useful signals when something needs attention.

[Live platform](https://recrify.co) · [Full application setup](https://github.com/darshankerkar/Recrify-Full-Setup) · [Backend](https://github.com/darshankerkar/HireDesk-Backend)

[![Watch the Recrify demo](https://img.youtube.com/vi/nMn61d0CL9M/maxresdefault.jpg)](https://www.youtube.com/watch?v=nMn61d0CL9M)

## One platform for the hiring journey

| Stage | Recruiter experience | Candidate experience |
| --- | --- | --- |
| Attract and apply | Publish jobs and manage applicants | Discover roles, apply, and track progress |
| Screen | Review individual or bulk resume submissions with AI-assisted analysis | Upload a resume and get improvement feedback |
| Interview | Schedule and manage interviews from a dashboard | Join the interview from a browser |
| Assess | Start a timed technical round, watch the candidate's code, and review test results | Write and run code in the integrated editor |
| Review | See monitoring alerts and interview reports alongside the candidate workflow | Complete the round in a focused fullscreen view |

The product is designed to keep these steps connected, so recruiters can move from an application to a live assessment without sending candidates to a separate coding or video-call product.

## Interview integrity and monitoring

Remote assessments need more than a timer. Recrify combines a browser-based interview room with monitoring signals that help a recruiter review a session:

- **Live video interviews:** Peer-to-peer video calls with microphone and camera controls, participant views, and optional live captions and transcript download.
- **Face monitoring:** Camera-based checks can flag no face, multiple faces, and looking away. The interview interface displays alerts and a reviewable activity summary.
- **Focus and fullscreen signals:** The technical round detects when the candidate leaves fullscreen or switches away from the interview page, records an alert, and makes the coding editor read-only until fullscreen is restored.
- **Recruiter visibility:** Recruiters can view proctoring alerts and a live, read-only mirror of the candidate's code. A compact call panel keeps interview controls available during the coding round.
- **Optional screen sharing:** A candidate can choose to share their screen for recruiter review; the browser always asks the candidate to select what to share.

These signals help **reduce and review suspected cheating**; they are not proof of misconduct. Browser applications cannot block operating-system shortcuts such as Alt+Tab or guarantee detection of activity outside the browser.

## Integrated coding platform

The full application includes a timed coding round with a Monaco editor, sample test cases, code execution, submission, and live code synchronization to the recruiter view. The round supports JavaScript, Python, Java, C++, and C. The candidate enters after the recruiter starts the round; the editor is available in fullscreen and locks when fullscreen is exited.

The coding platform source is in [Recrify-Full-Setup](https://github.com/darshankerkar/Recrify-Full-Setup). This repository is a standalone frontend snapshot and does not contain the coding page, backend service, or ML service.

## Other platform capabilities

- Recruiter and candidate dashboards with role-based access.
- Job creation, applications, candidate tracking, and interview scheduling.
- Individual and bulk resume intake with AI-assisted scoring and analysis.
- Candidate-facing resume feedback and an AI chat assistant.
- Monitoring reports, plans, and payment flows where enabled.

## Repositories and deployment

| Part | Source / service |
| --- | --- |
| Standalone frontend | This repository: React, Vite, React Router, Firebase Authentication, PeerJS, and face-api.js |
| Full application | [Recrify-Full-Setup](https://github.com/darshankerkar/Recrify-Full-Setup): frontend, backend, ML service, and local setup |
| Backend API | [HireDesk-Backend](https://github.com/darshankerkar/HireDesk-Backend), deployed on [Render](https://hiredesk-backend.onrender.com) |
| ML service | [Hugging Face Space](https://huggingface.co/spaces/darshankerkar/hiredesk) |
| Production data | PostgreSQL on Neon; Firebase is used for authentication |

The public site is [recrify.co](https://recrify.co). Service configuration and credentials belong in deployment environment variables, not in the repository.

## Run this frontend locally

```bash
git clone https://github.com/darshankerkar/Recrify.git
cd Recrify
npm ci
npm run dev
```

Set `VITE_API_URL` and the `VITE_FIREBASE_*` variables for your environment before starting the frontend. This checkout needs a compatible backend for authentication, data, interviews, and AI features. To run the whole application locally, use the instructions in [Recrify-Full-Setup](https://github.com/darshankerkar/Recrify-Full-Setup).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
