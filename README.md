<a name="top"></a>

<img src="./banner.svg" width="100%" alt="Ashish Wankhade — Backend and Full Stack Developer. Open to opportunities."/>

<p align="center">
  <a href="https://www.linkedin.com/in/ashishwankhade01">LinkedIn</a> ·
  <a href="mailto:wankhadeashish1951@gmail.com">Email</a> ·
  <a href="#retailflow">RetailFlow</a> ·
  <a href="#lokarya">Lokarya</a> ·
  <a href="#experience">Experience</a> ·
  <a href="#toolkit">Toolkit</a>
</p>

I build APIs in **Java and Node.js**. I like working on questions like “Which store can this cashier access?” and “Did two people just report the same pothole?”

I'm a 2026 computer science graduate based in Maharashtra, India. I'm looking for backend and full-stack roles.

## <img src="./assets/builds.svg" width="36" align="absmiddle" alt=""/> Featured builds

### RetailFlow

**Multi-tenant point of sale** &nbsp; · &nbsp; [Source](https://github.com/ashishwankhade/retailflow-saas-pos) · [Demo](https://retailflow.vercel.app)

I built **14+ API modules** for orders, refunds, inventory and reporting. Four roles control what users can do. Store and branch checks limit which records they can access.

<img src="./assets/request.svg" width="100%" alt="A cashier submits an order. Spring Security checks the token and role, the service applies store and branch limits, and MySQL saves the order."/>

<details>
<summary>How subscription limits work</summary>

Each store has a subscription plan that caps its branches, users and products. I integrated Stripe for payments and built the admin dashboards in React and Redux Toolkit.

</details>

### Lokarya

**Civic reporting and community missions** &nbsp; · &nbsp; [Source](https://github.com/ashishwankhade/Lokarya-A-Gamified-Civic-Engagement-Platform) · [Demo](https://lokarya.vercel.app)

I built **45+ API endpoints** for a platform that tracks complaints through nine stages. It flags potential duplicates within 50 metres and lets field workers upload photo proof through a single-use WhatsApp link.

<img src="./assets/radar.svg" width="100%" alt="Lokarya checks for nearby reports within a 50 metre radius using Haversine distance."/>

<details>
<summary>How mission check-ins and the AI assistant work</summary>

Mission check-ins require a valid QR token, nearby GPS coordinates and an existing registration. A separate FastAPI service runs the Gemini assistant through LangChain and keeps credentials on the server.

</details>

<a name="experience"></a>

## <img src="./assets/work.svg" width="36" align="absmiddle" alt=""/> Experience

**Full Stack Developer Intern · Anorg Technology Pvt. Ltd.**<br>
June–December 2025 · Gondia, Maharashtra

For MediSpecialist Hub, I built appointment and doctor management APIs, separated access for patients, doctors and admins, and wrote MongoDB aggregation pipelines for appointment tracking.

<a name="toolkit"></a>

## <img src="./assets/tools.svg" width="36" align="absmiddle" alt=""/> Toolkit

| Area | Technologies |
| --- | --- |
| <img src="./assets/backend.svg" width="30" align="absmiddle" alt=""/> **Backend** | Java · Spring Boot · Spring Security · Node.js · Express · Python · FastAPI |
| <img src="./assets/data.svg" width="30" align="absmiddle" alt=""/> **Data** | MySQL · PostgreSQL · MongoDB · Redis · JPA/Hibernate |
| <img src="./assets/frontend.svg" width="30" align="absmiddle" alt=""/> **Frontend** | JavaScript · React · Redux Toolkit · Tailwind CSS |
| <img src="./assets/deployment.svg" width="30" align="absmiddle" alt=""/> **Deployment** | AWS EC2 & RDS · Docker · Nginx · GitHub Actions · Linux |

I've also solved **80+ algorithm problems** across arrays, trees, graphs and dynamic programming.

<details>
<summary>🧩 Try a backend challenge from Lokarya</summary>

Two people report a problem on the same street, 30 metres apart. Would you merge their reports automatically?

<details>
<summary>Reveal my approach</summary>

I'd flag the pair for review. A blocked drain and a pothole can be neighbours. I'd compare the category, timing and photos before merging anything.

</details>
</details>

<img src="./assets/bot.svg" width="100%" alt=""/>

**Hiring for a backend or full-stack role?** [Get in touch](mailto:wankhadeashish1951@gmail.com) · [Connect on LinkedIn](https://www.linkedin.com/in/ashishwankhade01)

<p align="center"><a href="#top">↑ Back to top</a></p>
