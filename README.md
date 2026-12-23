# 👋 Hi, I’m Saoirse Siobhan Ebert!

I’m a Full-Stack Software Engineer with a B.S. in Computer Science from Brooklyn College and previous professional experience at Smartsheet, NYC Human Resources Administration, and NYC Administration for Children’s Services.

My technical interests include full-stack application architecture, global state management, human-computer interaction (HCI), AI-assisted software engineering, and developing scalable, user-centered applications.

| Project | What it is | Status |
|---|---|---|
| [**Budget Buddy**](#budget-buddy) | AI financial assistant for iPhone | In production, in testing on TestFlight |
| [**AwardsObsession**](#awardsobsession) | Statistical predictions for film awards season | [Live site](https://awardsobsession.pages.dev), active development |
| [**Pet Care Management Platform**](#pet-care-management-platform) | Operations platform for my pet-sitting business | Active development, private |
| [**Project Workflow Starter**](#project-workflow-starter) | GitHub template for building software with AI | [Public template](https://github.com/itsgivingchaotica/project-workflow-starter) |

---

## 🚀 Currently Building

### Budget Buddy

**AI Financial Assistant** | In production, with a small group of testers on TestFlight

A mobile budgeting app that turns bank exports into a realistic plan, with an AI coach that answers questions about your spending. The design rule: **the AI suggests and explains, Rails does every calculation, and the user decides.**

* **AI features:** transaction categorization, plan drafting, and a coach that uses read-only tools. Every figure the coach gives is checked against the app’s own numbers before the user sees it.
* **Measured, not assumed:** on a hand-written set of 80 difficult transactions, 96.8% of those categorized without user review were correct. The rest, 22.5% of the set, went to the user to confirm.
* **Running in production:** Dockerized on AWS, with automatic deploys and rollback, encrypted nightly backups, and a tested restore process
* **Tested:** 700+ server tests, 160+ client tests, and automated iOS Simulator walkthroughs

**Stack:** React Native, Expo, TypeScript, Zustand, NativeWind · Ruby on Rails 7.1 API, PostgreSQL · Claude API · Kinde authentication · AWS (EC2, CloudFront, S3, CloudFormation), Docker, GitHub Actions

**Code:** [budget-buddy-server](https://github.com/itsgivingchaotica/budget-buddy-server) (start here: demo video, architecture, evaluations) · [budget-buddy-native](https://github.com/itsgivingchaotica/budget-buddy-native)

### AwardsObsession

**Film Awards Prediction Platform** | [Live site](https://awardsobsession.pages.dev) | Active development

A data-driven site that estimates Golden Globe winners and Oscar nominations, shows the evidence behind each probability, and links a season calendar to the races each event affects.

* **Data pipeline:** awards history from 2004–05 onward, with sources recorded and automated validation
* **Backtested models:** logistic regression trained on 11 seasons and tested on 10 it had never seen. Overall, its probabilities beat a baseline that follows the precursor-award favorites (Brier score, lower is better: 0.129 vs. 0.147 for Oscar nominations, 0.713 vs. 0.800 for Globe winners).
* **Accountable predictions:** built to freeze odds before each event, so they can be scored against the real results
* **Next:** a second model that adds critics’ awards, a public scorecard, and a LangGraph agent that explains predictions using only the model’s numbers

**Stack:** Python, scikit-learn, SQLAlchemy, PostgreSQL · Next.js, React, TypeScript · Docker, GitHub Actions, Cloudflare Pages

The repository is private during development; I’m happy to walk through the code and modeling decisions.

### Pet Care Management Platform

**Independent Full-Stack & AI Development Project** | Active Development

I’m designing and developing a proprietary pet care management platform for my business, Pet Sitting Services by Siobhan, with a longer-term vision of expanding into a scalable SaaS solution for independent pet care professionals.

The platform is designed to streamline client and pet management, scheduling, service bookings, reporting, and administrative workflows. Its AI roadmap focuses on reducing repetitive tasks, supporting personalized client communications, and improving operational efficiency while maintaining human oversight of consequential actions.

<details>
<summary><b>Technology stack and AI approach</b></summary>

<br>

**Application Technology Stack**

* **Frontend:** React, TypeScript, Vite, React Router, Tailwind CSS
* **Backend:** Ruby on Rails 8 (API), RESTful JSON APIs
* **Database:** PostgreSQL
* **Authentication & Security:** Rails session-based authentication, bcrypt, secure HTTP-only cookies, CSRF protection
* **Background Processing:** Solid Queue / Active Job
* **Cloud & Storage:** AWS S3 (private object storage)
* **Testing:** RSpec, Vitest, React Testing Library
* **Architecture:** Single-origin deployment, prerendered public pages with hydration, lazy-loaded administrative interface

**AI Development & Integration**

* **Development Tools:** Claude Code, Anthropic Claude, GitHub Copilot
* **AI Application Architecture:** LLM API integration, structured outputs, tool calling, and human-in-the-loop workflow design
* **Planned AI Capabilities:** Assisted service reporting, client communication workflows, and administrative automation
* **Engineering Approach:** Deterministic business logic for scheduling, pricing, and payments, with AI reserved for appropriate assistive workflows

LLM-powered product features are part of the development roadmap; model/provider selection and production integrations are still being evaluated.

</details>

🔒 The application is maintained within a private GitHub organization to protect proprietary source code and intellectual property during active development. I’m happy to discuss the system architecture, implementation decisions, AI integration strategy, and development progress.

📩 For project inquiries, technical discussions, or demo requests: [ssiobhan.ebert@gmail.com](mailto:ssiobhan.ebert@gmail.com)

---

## 🧭 How I Build with AI

### Project Workflow Starter

**GitHub Template Repository** | [Use the template](https://github.com/itsgivingchaotica/project-workflow-starter)

A reusable starting point for building software with AI: a Claude Project plans the work, Claude Code builds it, and GitHub records every idea, decision, spec, task, and pull request along the way.

**Why I developed it:** while building Budget Buddy, I settled into a process of designing first, tracking the work in GitHub issues, and holding every pull request to a standard. I wanted to start each new project that way instead of setting it up from scratch, so I turned it into a template. It keeps me in charge of the decisions: I approve each stage before it moves forward, and an understanding check on each task makes sure I can explain the code AI helped me write. AwardsObsession is built with it.

**What’s inside:** a step-by-step guide from idea to first merged PR, issue forms and a PR standard, templates for specs and decision records, GitHub setup scripts, and CI checks for docs and milestones

---

## 🛠️ Technical Skills & Experience

* **Programming Languages:** JavaScript, TypeScript, Ruby, Java, C#
* **Frontend & Mobile:** React, React Native, Expo, Redux, Zustand, HTML, CSS, Material UI, Tailwind CSS, Framer Motion, Maestro
* **Backend:** Ruby on Rails, Node.js, Express, ASP.NET Core MVC, RESTful APIs
* **Databases & ORM:** PostgreSQL, MySQL, Microsoft SQL Server, Snowflake, Sequelize, Active Record
* **Cloud, DevOps & Developer Tools:** AWS, Docker, Git, GitHub Actions, CI/CD Pipelines, Unix/Linux, Shell Scripting, Automated Testing
* **AI Integration & AI-Assisted Development:** Claude API, tool calling, structured outputs, LLM evaluation, Claude Code, GitHub Copilot, prompt engineering, AI-assisted code review and development workflows

---

## 🌱 Career Interests

I’m currently seeking Junior / Entry-Level Software Engineering opportunities, particularly in full-stack development, SaaS engineering, and AI-enabled applications.

I’m interested in contributing to production software, collaborating across engineering and product teams, and continuing to develop my skills in modern application architecture and AI integration.

📬 **Contact:** [ssiobhan.ebert@gmail.com](mailto:ssiobhan.ebert@gmail.com)
<!---
itsgivingchaotica/itsgivingchaotica is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
