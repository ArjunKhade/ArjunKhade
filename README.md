<p align="center">
  <a href="https://www.cdacengineer.in/"><img src="./assets/stack.svg" width="100%" alt="Arjun Khade · Full Stack Developer · Angular, Java, Spring Boot and Microservices"></a>
</p>

<p align="center">
  <strong>Pune, India</strong> &nbsp; · &nbsp; 4 years of experience &nbsp; · &nbsp; Open to Angular and Java full-stack roles
</p>
<p align="center">
  <a href="https://www.cdacengineer.in/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.cdacengineer.in/upskill">Learning hub</a> &nbsp; · &nbsp;
  <a href="https://www.cdacengineer.in/resume-builder">Résumé builder</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/arjun-khade-ba825017b/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:khadearjun@gmail.com">Email</a>
</p>

### Hi, I'm Arjun Khade 👋
Full Stack Developer from Pune with nearly 4 years of experience building enterprise healthcare applications.  
💻 I work with Angular, TypeScript, RxJS and NgRx on the frontend, and Java, Spring Boot and Microservices on the backend.  
🚀 Recently built an AI-powered fitness platform using Spring Cloud, Kafka, Keycloak, Gemini API and React.  
⚙️ I enjoy creating reusable components, designing REST APIs and improving application performance.  
📫 Reach me at khadearjun@gmail.com | [Portfolio](https://www.cdacengineer.in) | [LinkedIn](https://linkedin.com/in/arjun-khade-ba825017b)

## Open source · ngx-swipe-action

[**Try the interactive demo**](https://ngx-swipe-action.vercel.app/) · [View on npm](https://www.npmjs.com/package/ngx-swipe-action)

I built this library so Angular developers can add swipe-to-reveal and swipe-to-delete actions without writing separate touch and mouse handlers. Use `<ngx-swipe-card>` for a ready-made card or `[ngxSwipe]` on an existing element. It supports both swipe directions, configurable thresholds and undo.

```sh
npm install ngx-swipe-action
```

## Skills & tools

<div align="center">

**Frontend**

<img src="https://skillicons.dev/icons?i=angular,ts,js,react,redux,rxjs,tailwind,sass,html,css,materialui&perline=12&theme=dark" alt="Angular, TypeScript, JavaScript, React, Redux, RxJS, Tailwind CSS, Sass, HTML, CSS and Material UI">

**Backend & messaging**

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,kafka,rabbitmq,nodejs,express&perline=12&theme=dark" alt="Java, Spring, Hibernate, Kafka, RabbitMQ, Node.js and Express">

**Databases**

<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb&perline=12&theme=dark" alt="PostgreSQL, MySQL and MongoDB">

**Cloud, DevOps & tools**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,gcp,jenkins,git,github,bitbucket,postman,jest,vite,vercel,vscode,linux&perline=14&theme=dark" alt="Docker, Kubernetes, AWS, Google Cloud, Jenkins, Git, GitHub, Bitbucket, Postman, Jest, Vite, Vercel, VS Code and Linux">

</div>

## Professional experience

**Aloha Technology Pvt. Ltd. · Pune**  
Junior Software Developer (2023–2024) → Software Developer (2024–present)

**Electronic health records** · I built clinical forms, assessments and reporting workflows with Angular Reactive Forms, Spring Boot REST APIs and Spring Data JPA. I helped migrate the application from **Angular 13 to 21**, introducing standalone components, Signals, built-in control flow and zoneless change detection.

**Electronic visit verification** · I built an offline-first PWA that records staff details, timestamps and location during field visits. Service workers cache the app, IndexedDB keeps pending visits on the device, and background sync sends them when connectivity returns.

| Production result | What I changed |
| --- | --- |
| **35–45% smaller initial bundles** and **40% shorter page loads** | Split code by route, deferred feature loading, optimized images and reduced unnecessary rendering. |
| **40% fewer redundant API calls** and **30% fewer response-handling errors** | Shared cached responses, debounced repeated inputs and centralized HTTP handling. |
| **35% fewer production issues** | Traced defects across browser, API and database layers using profiling and root-cause analysis. |
| **25% improvement in development efficiency** | Built 50+ reusable UI components and shared validation logic across forms. |

## Projects

### [FinEase](https://github.com/ArjunKhade/finease-banking-made-easy) · Digital banking

I built an Angular 22 dashboard that brings accounts, cards and loans together through Spring Cloud Gateway. Keycloak handles sign-in and role-based access. Redis limits requests, and RabbitMQ queues email and SMS notifications.

### [AI fitness coach](https://github.com/ArjunKhade/fitness-microservice) · Event-driven recommendations

A workout can be saved without waiting for a recommendation. The activity service stores the workout in MongoDB and publishes a Kafka event. A separate Spring Boot service uses Gemini to generate training and nutrition suggestions.

<details>
<summary>See how a workout moves through the system</summary>

```mermaid
flowchart TD
    A["React app"] --> B["Spring Cloud Gateway"]
    B --> C["User service"]
    B --> D["Activity service"]
    C --> E[("PostgreSQL")]
    D --> F[("MongoDB")]
    D -->|Workout logged| G["Kafka"]
    G --> H["Recommendation service"]
    H --> I["Gemini API"]
```

</details>

### [EMS Portal](https://github.com/ArjunKhade/ems-portal) · Employee management

I built employee search, sorting and server-side pagination with Angular Material, Signals and Spring Boot. Spring Security enforces role-based access. Jenkins builds and deploys the Docker containers, then runs Playwright tests.

### [CDAC Engineer](https://www.cdacengineer.in/) · Portfolio, learning hub and résumé builder

I built my portfolio as an Angular 22 PWA. Its [résumé builder](https://www.cdacengineer.in/resume-builder) reads PDF and DOCX files in the browser, previews edits and exports a single-column PDF. The [learning hub](https://www.cdacengineer.in/upskill) covers Angular, JavaScript and data structures. [View source ↗](https://github.com/ArjunKhade/modern-portfolio)

### More projects

| Project | What I built | Explore |
| --- | --- | --- |
| **TargetTrack** | An Angular 22 dashboard using mock data to demonstrate route playback, geofences, Leaflet maps and ECharts visualizations. | [Demo](https://target-track-umber.vercel.app/) · [Code](https://github.com/ArjunKhade/target-track) |
| **FreshCart** | A multi-vendor grocery store with Spring Boot APIs, MySQL persistence and role-based access. | [Code](https://github.com/ArjunKhade/CDAC-Project) |
| **Online Food Ordering** | A React app for finding restaurants, filtering by rating and browsing menus, with a lazy-loaded grocery route. | [Demo](https://namaste-react-woad.vercel.app/) · [Code](https://github.com/ArjunKhade/Namaste-React) |
| **Netflix GPT** | A React movie discovery app with AI-assisted search, Redux Toolkit and Firebase authentication. | [Demo](https://arjunkhade.github.io/netflix-gpt/) |
| **Task Tracker** | An Angular 21 task manager with Signals, live filtering, priorities and form validation. | [Demo](https://arjunkhade.github.io/my-task/) |

## Background

<details>
<summary><strong>Education</strong></summary>

| Year | Qualification | Institution |
| --- | --- | --- |
| 2022 | PG Diploma in Advanced Computing | CDAC ACTS, Pune |
| 2019 | B.E. in Mechanical Engineering | Sanjivani College of Engineering, Kopargaon |
| 2016 | Diploma in Mechanical Engineering | Government Polytechnic, Aurangabad |
| 2013 | Secondary School Certificate | Z.P. High School, Manoor |

</details>

<details>
<summary><strong>Courses and certifications</strong></summary>

- Spring Boot Microservices · Udemy
- Java Full Stack Development · HackerBeen
- Angular (Intermediate) · HackerRank
- Namaste React and Namaste JavaScript · NamasteDev

</details>

---

### Let’s connect

I’m looking for full-stack roles where I can build Angular applications and Java microservices with Spring Boot.

<p align="center">
  <a href="mailto:khadearjun@gmail.com" title="Email me"><img src="https://skillicons.dev/icons?i=gmail&theme=dark" width="44" height="44" alt="Email me"></a> &nbsp;
  <a href="https://www.linkedin.com/in/arjun-khade-ba825017b/" title="LinkedIn"><img src="https://skillicons.dev/icons?i=linkedin&theme=dark" width="44" height="44" alt="LinkedIn"></a> &nbsp;
  <a href="https://www.youtube.com/@cdacengineer" title="YouTube"><img src="./assets/youtube.svg" width="44" height="44" alt="YouTube"></a> &nbsp;
  <a href="https://www.instagram.com/me_arjun_khade/" title="Instagram"><img src="https://skillicons.dev/icons?i=instagram&theme=dark" width="44" height="44" alt="Instagram"></a> &nbsp;
  <a href="https://www.cdacengineer.in/" title="Portfolio"><img src="./assets/portfolio.svg" width="44" height="44" alt="Portfolio"></a>
</p>
