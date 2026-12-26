<p align="center">
  <a href="https://modern-portfolio-eight-tawny.vercel.app/"><img src="./assets/stack.svg" width="100%" alt="Arjun Khade · Full Stack Developer · Angular, Java and Spring Boot"></a>
</p>

<p align="center">
  <strong>Pune, India</strong> &nbsp; · &nbsp; 4 years of experience &nbsp; · &nbsp; Open to full-stack and frontend roles
</p>
<p align="center">
  <a href="https://modern-portfolio-eight-tawny.vercel.app/"><strong>View portfolio ↗</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/arjun-khade-ba825017b/">LinkedIn</a> &nbsp; / &nbsp;
  <a href="mailto:khadearjun@gmail.com">Email me</a> &nbsp; / &nbsp;
  <a href="https://github.com/ArjunKhade?tab=repositories">Repositories</a>
</p>

## Hi, I’m Arjun 👋

I build healthcare software for people who need to get work done on a busy clinic screen or a phone with no signal. At **Aloha Technology**, I’ve worked across the stack, from Angular forms and offline sync to Spring Boot APIs and SQL queries.

One problem I love solving is figuring out why a screen feels slow. Sometimes the fix is a smaller JavaScript bundle. Sometimes it’s a request the browser never needed to send.

## What changed in production

| Result | How I got there |
| --- | --- |
| **35–45% smaller initial bundles** | Split code by route, lazy-loaded features and optimized SVG and WebP assets. |
| **40% fewer redundant API calls** | Cached shared responses with RxJS and debounced repeated input. |
| **50+ reusable UI components** | Built shared form controls and validators that helped the team deliver features 25% faster. |

## Selected work

### 01 &nbsp; Healthcare records &nbsp; · &nbsp; Angular + Spring Boot

Clinical teams use the same patient data across assessments, medication records and attendance reports. I built reusable forms for these workflows and tuned the queries behind them. I also led the upgrade from **Angular 13 to 21**, moving to standalone components, Signals and built-in control flow.

### 02 &nbsp; Offline visit verification &nbsp; · &nbsp; Angular PWA

Field staff need to record visits even when mobile coverage drops. I built an installable app that captures visit times and location offline, then syncs pending records when the connection returns.

**Under the hood** &nbsp; Angular Service Worker · Workbox · IndexedDB · Background Sync

### 03 &nbsp; AI fitness coach &nbsp; · &nbsp; Java microservices

I built a fitness platform that saves a workout without waiting for AI feedback. The activity service publishes an event to Kafka, and a separate service asks Gemini for a recommendation.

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

I used **Keycloak** for OAuth 2.0 with PKCE, **Eureka** for service discovery and **Spring Cloud Config** for configuration.

### 04 &nbsp; Open source &nbsp; · &nbsp; [ngx-swipe-action ↗](https://www.npmjs.com/package/ngx-swipe-action)

I published an Angular package for adding swipe actions to touch interfaces. It’s a small example of how I turn a recurring UI interaction into a reusable component.

## Toolkit

**Most days** &nbsp; Angular · TypeScript · RxJS · Java · Spring Boot · SQL

<details>
<summary><strong>More tools I work with</strong></summary>

| Area | Technologies |
| --- | --- |
| Interfaces | Angular Material, Signals, NgRx, React, Redux Toolkit, Tailwind CSS, SCSS |
| Services | Spring Cloud, Spring Security, Spring Data JPA, Hibernate, Kafka, Node.js |
| Storage | PostgreSQL, MySQL, MongoDB, IndexedDB |
| Testing and delivery | Playwright, Jest, Postman, Docker, Kubernetes, Jenkins, Git |
| Cloud | AWS, Google Cloud, Vercel |

</details>

<details>
<summary><strong>Education and certifications</strong></summary>

- **PG-DAC in Advanced Computing** · CDAC ACTS, Pune · 2022
- **B.E. in Mechanical Engineering** · Savitribai Phule Pune University · 2019

| Course or certification | Provider |
| --- | --- |
| Spring Boot Microservices | Udemy |
| Java Full Stack Development | HackerBeen |
| Angular (Intermediate) | HackerRank |
| Namaste React and Namaste JavaScript | NamasteDev |

</details>

---

### Let’s connect

Working on a complex Angular app, an offline workflow or a Java service? I’d love to hear about it.

**[khadearjun@gmail.com](mailto:khadearjun@gmail.com)** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/arjun-khade-ba825017b/) &nbsp; · &nbsp; [Portfolio](https://modern-portfolio-eight-tawny.vercel.app/)
