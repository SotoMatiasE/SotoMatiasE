# GitHub profile recommendations

This document is a manual configuration guide. It does not change repository visibility, pins, account settings or contact information.

## Recommended short profile bio

`Backend & Full Stack Developer | Real-Time Systems, IoT & Industrial Software`

## Profile settings

- **Location:** Argentina (or `Neuquén, Argentina` if you want a more precise public location).
- **Primary link:** [LinkedIn](https://www.linkedin.com/in/matias-soto-547164223/).
- **Availability:** add “Open to Backend / Full Stack opportunities” in the profile README; use GitHub’s profile fields only if you are comfortable publishing it.
- **Email:** do not add one unless it is an intentionally public, professional contact address.
- **Pronouns:** no suggestion; none were provided.
- **Photo:** use a current head-and-shoulders photo with a plain background, good lighting and enough contrast at GitHub’s small avatar size.

## Pinning strategy

GitHub allows up to six pins, but the profile should **not** fill all six with old learning repositories. At this moment, the only clearly aligned public repository identified in the audit is **M.A.R.D.O**. Keep the rest of the slots empty until a public-safe showcase is ready.

| Recommended order | Repository | Status | Suggested description | Suggested topics |
| --- | --- | --- | --- | --- |
| 1 | `M.A.R.D.O` | Public — can pin now | Kotlin mobile application for customer and service record management. | `kotlin`, `android`, `mobile-app` |
| 2 | `backend_iot` | Private — do not pin publicly as-is | Publish only a sanitized showcase or documentation-first companion repository for backend and real-time integration. | `nestjs`, `typescript`, `websocket`, `mqtt`, `iot` |
| 3 | `frontend_iot` | Private — do not pin publicly as-is | Publish only a sanitized UI or architecture showcase that contains no client, endpoint or operational information. | `react`, `typescript`, `industrial-software`, `iot` |
| 4 | `mobile-iot` | Private — do not pin publicly as-is | Publish only a safe mobile case study or demo module with no credentials or internal integrations. | `react-native`, `expo`, `mobile-app`, `iot` |
| 5 | `Backend_Orbio` | Private — do not pin publicly as-is | Publish only a safe appointment-management demo or a documentation-focused companion repository. | `fastapi`, `python`, `rest-api`, `scheduling` |
| 6 | `frontend_orbio` | Private — do not pin publicly as-is | Publish only a safe frontend demo with generated data and no payment or customer details. | `javascript`, `web-app`, `scheduling`, `frontend` |

Before making any private project public, review repository history, screenshots, environment files, API URLs, deployment configuration, customer data and commit messages. A separate sanitized showcase repository is safer than changing the original project’s visibility.

## Repositories to leave unpinned

Do not pin old course, clone, first-project or basic HTML/CSS repositories simply to fill slots. They can remain public as part of your learning history, but they should not be the first impression for recruiters.

Avoid pinning `GifApp`, `API_whit_Python_Django_MySql`, basic portfolio clones, introductory Kotlin exercises and other repositories whose descriptions state they are courses, first projects or experiments.

## Repository metadata improvements

When a repository is public and safe to update, use short factual descriptions and 3–5 relevant topics. Examples:

- `M.A.R.D.O`: “Kotlin mobile application for customer and service record management.”
- A future Sentinel showcase: “Industrial software showcase for real-time operations and IoT integration.”
- A future Orbio showcase: “Configurable appointment-management web application.”

Do not describe private repositories publicly through links, screenshots or architecture details until a dedicated privacy review is complete.

## Suggested public showcase plan

1. Create one small, sanitized technical showcase per private product—not a copy of production code.
2. Include an English README, an architecture diagram with generic names, generated/sample data and safe screenshots.
3. State the real status (`in development`, `prototype` or `completed`) rather than implying a production deployment.
4. Add only demonstrable technologies and keep cloud, Docker and AI claims calibrated to the work shown.
5. Pin the showcase only after checking repository history and all assets for sensitive information.
