<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Suzzie Ukpong | Project Portfolio</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Project portfolio of Suzzie Ukpong – Business Analyst & Business Support Analyst delivering MVPs, digital solutions and UX optimisation projects." />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.6;
      color: #111827;
      background: #f3f4f6;
    }
    header {
      background: linear-gradient(135deg, #111827, #1f2937);
      color: #f9fafb;
      padding: 2.5rem 1.5rem 3rem;
    }
    .container {
      max-width: 1000px;
      margin: 0 auto;
    }
    nav {
      display: flex;
      justify-content: flex-end;
      gap: 1.5rem;
      margin-bottom: 2rem;
      font-size: 0.95rem;
    }
    nav a {
      color: #e5e7eb;
      text-decoration: none;
    }
    nav a:hover {
      text-decoration: underline;
    }
    .hero {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }
    .hero-title {
      font-size: 2.2rem;
      font-weight: 700;
    }
    .hero-subtitle {
      font-size: 1.05rem;
      color: #d1d5db;
      max-width: 650px;
      margin-top: 0.3rem;
    }
    .hero-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-top: 0.8rem;
    }
    .tag {
      background: rgba(249, 250, 251, 0.08);
      padding: 0.35rem 0.75rem;
      border-radius: 999px;
      font-size: 0.8rem;
      border: 1px solid rgba(209, 213, 219, 0.3);
    }
    .hero-actions {
      margin-top: 1.2rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }
    .btn {
      display: inline-block;
      padding: 0.6rem 1.3rem;
      border-radius: 999px;
      font-size: 0.9rem;
      text-decoration: none;
      cursor: pointer;
      border: 1px solid transparent;
    }
    .btn-primary {
      background: #fbbf24;
      color: #111827;
      font-weight: 600;
    }
    .btn-outline {
      background: transparent;
      color: #e5e7eb;
      border-color: #4b5563;
    }
    main {
      padding: 2.5rem 1.5rem 3rem;
    }
    section {
      margin-bottom: 2.5rem;
    }
    h2 {
      font-size: 1.5rem;
      margin-bottom: 0.75rem;
      color: #111827;
    }
    h3 {
      font-size: 1.05rem;
      margin-bottom: 0.35rem;
      color: #111827;
    }
    p {
      margin-bottom: 0.35rem;
      font-size: 0.95rem;
    }
    .section-intro {
      color: #4b5563;
      font-size: 0.95rem;
      margin-bottom: 1.25rem;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
    }
    .card {
      background: #ffffff;
      border-radius: 0.75rem;
      padding: 1.1rem 1.2rem;
      box-shadow: 0 8px 18px rgba(15, 23, 42, 0.06);
      border: 1px solid #e5e7eb;
    }
    .card-header-line {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #6b7280;
      margin-bottom: 0.25rem;
    }
    .meta {
      font-size: 0.8rem;
      color: #6b7280;
      margin-bottom: 0.35rem;
    }
    ul {
      padding-left: 1rem;
      margin-bottom: 0.35rem;
    }
    ul li {
      font-size: 0.9rem;
      margin-bottom: 0.15rem;
    }
    .pill {
      display: inline-block;
      padding: 0.15rem 0.5rem;
      border-radius: 999px;
      font-size: 0.75rem;
      background: #eef2ff;
      color: #3730a3;
      margin-right: 0.25rem;
      margin-bottom: 0.25rem;
    }
    .note {
      font-size: 0.8rem;
      color: #6b7280;
      margin-top: 0.35rem;
      font-style: italic;
    }
    .contact-card {
      background: #111827;
      color: #f9fafb;
      border-radius: 0.75rem;
      padding: 1.5rem 1.3rem;
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }
    .contact-card a {
      color: #fbbf24;
      text-decoration: none;
    }
    .contact-card a:hover {
      text-decoration: underline;
    }
    footer {
      text-align: centre;
      font-size: 0.8rem;
      color: #6b7280;
      padding: 1rem 1.5rem 1.5rem;
    }
    @media (min-width: 768px) {
      .hero-title {
        font-size: 2.6rem;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <nav>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
      <div class="hero">
        <div>
          <div class="hero-title">Suzzie Ukpong</div>
          <div class="hero-subtitle">
            Business Analyst &amp; Business Support Analyst delivering high-impact MVPs, digital products and optimisation projects. I partner with stakeholders to turn complex requirements into clear, testable solutions that move teams closer to production.
          </div>
        </div>
        <div class="hero-tags">
          <span class="tag">Business Analysis</span>
          <span class="tag">Business Support</span>
          <span class="tag">Product Ownership</span>
          <span class="tag">AI &amp; Cybersecurity</span>
          <span class="tag">Digital Transformation</span>
        </div>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#projects">View My Projects</a>
          <a class="btn btn-outline" href="#contact">Invite Me to Interview</a>
        </div>
      </div>
    </div>
  </header>

  <main>
    <div class="container">
      <section id="about">
        <h2>About</h2>
        <p class="section-intro">
          I specialise in bridging business objectives, technology constraints and user needs to deliver Minimum Viable Products (MVPs), prototypes and optimised digital experiences. Although many of the projects below were delivered as **MVPs that did not go fully live**, they reflect the same discipline, structure and ownership I apply in production environments.
        </p>
        <p>
          My experience spans consultancy-style projects, AI innovation initiatives, MSc professional practice, and real client-facing work. I am comfortable working with product owners, engineers, designers and non-technical stakeholders, ensuring everyone has the clarity and confidence to move forward.
        </p>
      </section>

      <section id="projects">
        <h2>Featured Projects</h2>
        <p class="section-intro">
          These projects showcase how I define, support and de-risk delivery through structured analysis, MVP design and stakeholder collaboration. All projects are MVPs and prototypes that did not go live to production, with the exception of the **Brandsyard website optimisation**, which was implemented on a live site.
        </p>

        <div class="grid">
          <div class="card">
            <div class="card-header-line">AI Essentials Bootcamp • Sage x Seidea x CompTIA</div>
            <h3>SageSmart Onboarder – AI-Powered Customer Onboarding &amp; Support (MVP)</h3>
            <p class="meta">Role: Business Analyst / Product Owner</p>
            <p>
              Designed an AI-first onboarding and support MVP to streamline activation, reduce friction and improve retention for SMEs using Sage products.
            </p>
            <ul>
              <li>Led requirements elicitation through structured interviews and workshops.</li>
              <li>Produced personas, journey maps, user stories and acceptance criteria.</li>
              <li>Defined AI co-pilot behaviour for contextual knowledge retrieval.</li>
              <li>Mapped Responsible AI considerations, including fairness and transparency.</li>
              <li>Co-created and delivered the final pitch to Sage judges.</li>
            </ul>
            <p class="note">MVP / concept project – designed to de-risk a future production build.</p>
            <p><span class="pill">AI &amp; Automation</span><span class="pill">Onboarding</span><span class="pill">Responsible AI</span></p>
          </div>

          <div class="card">
            <div class="card-header-line">Project Elite • Mfleet</div>
            <h3>Digital Car Delivery Platform (MVP)</h3>
            <p class="meta">Role: Business Support Analyst • Budget: £40,000 • Timeline: 7 weeks</p>
            <p>
              Supported the design of a user-centric car delivery platform, giving customers a seamless journey from vehicle selection through to delivery tracking.
            </p>
            <ul>
              <li>Contributed to requirements specification for browsing, customisation and secure payments.</li>
              <li>Supported AS-IS and TO-BE process mapping for end-to-end delivery flows.</li>
              <li>Helped define epics, user stories and success criteria for tracking features.</li>
              <li>Collaborated closely with product and technical teams to shape an achievable MVP scope.</li>
            </ul>
            <p class="note">MVP / prototype – used to validate concept, journey design and feasibility.</p>
            <p><span class="pill">Automation</span><span class="pill">Customer Experience</span></p>
          </div>

          <div class="card">
            <div class="card-header-line">Project Apollo • MM Boutique</div>
            <h3>E-Shop &amp; Real-Time Order Management (MVP)</h3>
            <p class="meta">Role: Business Support Analyst • Budget: £40,000 • Timeline: 7 weeks</p>
            <p>
              Contributed to a responsive e-commerce MVP enabling customers to browse products, purchase online and track their orders in real time.
            </p>
            <ul>
              <li>Assisted with AS-IS and TO-BE process mapping for online ordering and fulfilment.</li>
              <li>Supported the design of checkout flows, payment touchpoints and order tracking stages.</li>
              <li>Helped capture user stories and acceptance criteria for catalogue, basket and payment features.</li>
              <li>Ensured the MVP aligned with current market expectations for frictionless shopping.</li>
            </ul>
            <p class="note">MVP / prototype – created to test e-commerce and order-tracking journeys.</p>
            <p><span class="pill">E-Commerce</span><span class="pill">Order Tracking</span></p>
          </div>

          <div class="card">
            <div class="card-header-line">Project Viva • Pinnacle Machinery</div>
            <h3>Mobile App for Machinery Sales (MVP)</h3>
            <p class="meta">Role: Business Support Analyst • Budget: £40,000 • Timeline: 7 weeks</p>
            <p>
              Supported a mobile app MVP allowing users to browse, compare and purchase tractors and machinery directly from their devices.
            </p>
            <ul>
              <li>Helped define app navigation flows and core user journeys.</li>
              <li>Contributed to requirements for product search, filtering and comparison.</li>
              <li>Assisted in documenting inventory synchronisation and secure payment needs.</li>
              <li>Supported the design of notification and promotional journeys to drive engagement.</li>
            </ul>
            <p class="note">MVP / prototype – structured to inform a future production-grade mobile solution.</p>
            <p><span class="pill">Mobile</span><span class="pill">B2B/B2C</span></p>
          </div>

          <div class="card">
            <div class="card-header-line">Project Aptily</div>
            <h3>Client Booking Portal &amp; Admin Dashboard (MVP)</h3>
            <p class="meta">Role: Business Support Analyst • Budget: £9,000 • Timeline: 12 weeks</p>
            <p>
              Contributed to a full-featured booking platform MVP built with React (front end) and Node/Express (back end), designed to enable self-service bookings and admin oversight.
            </p>
            <ul>
              <li>Assisted in documenting functional and non-functional requirements for bookings and scheduling.</li>
              <li>Helped outline UX flows for clients and administrators, including authentication journeys.</li>
              <li>Supported the definition of calendar integration and slot availability rules.</li>
              <li>Contributed to requirements for admin analytics and booking visibility.</li>
            </ul>
            <p class="note">MVP / prototype – created to validate business rules before a full-scale build.</p>
            <p><span class="pill">Bookings</span><span class="pill">Full Stack</span></p>
          </div>

          <div class="card">
            <div class="card-header-line">Project Intuit</div>
            <h3>Centralised Project Management Tool for PMO (MVP)</h3>
            <p class="meta">Role: Business Support Analyst • Budget: £5,000 • Timeline: 7+1 weeks</p>
            <p>
              Supported the implementation of a centralised PMO tool MVP to improve visibility of projects, tasks and workstreams across the programme office.
            </p>
            <ul>
              <li>Captured requirements for adding/removing team members, workflow customisation and task assignment.</li>
              <li>Assisted with workflow diagrams for scheduling, progress tracking and reporting.</li>
              <li>Helped define portfolio and programme-level dashboards and KPIs.</li>
              <li>Ensured the MVP offered a clear visual representation of project status at multiple levels.</li>
            </ul>
            <p class="note">MVP / prototype – enabled the PMO to trial centralised tracking before committing to a full roll-out.</p>
            <p><span class="pill">PMO</span><span class="pill">Portfolio Management</span></p>
          </div>

          <div class="card">
            <div class="card-header-line">Donation &amp; Fundraising Platform • WordPress</div>
            <h3>Multi-Currency Donation &amp; Campaign Site (MVP – Upcoming)</h3>
            <p class="meta">Role: Business Support Analyst (Upcoming) • Budget: $8,500 • Timeline: 10 weeks</p>
            <p>
              Upcoming MVP project to deliver a WordPress-based fundraising platform for charities and NGOs, supporting multi-currency donations, recurring giving and campaign tracking.
            </p>
            <ul>
              <li>Support selection and evaluation of donation plugins (GiveWP, Charitable, WooCommerce Donations).</li>
              <li>Assist in defining donor journeys, campaign structures and progress visualisation.</li>
              <li>Contribute to requirements for donor management, reporting and compliance.</li>
            </ul>
            <p class="note">Planned MVP – focused on delivering a lean, testable version before scaling.</p>
            <p><span class="pill">Donations</span><span class="pill">WordPress</span></p>
          </div>

          <div class="card">
            <div class="card-header-line">Brandsyard Communications • MSc Professional Practice</div>
            <h3>Website Optimisation – brandsyardltd.com (Live)</h3>
            <p class="meta">Role: Business Analyst</p>
            <p>
              Led UX and SEO-aware optimisation of the Brandsyard Communications website, with changes implemented on the live environment.
            </p>
            <ul>
              <li>Performed a structured UX review of site structure, menus and content hierarchy.</li>
              <li>Recommended improvements to page layout, calls to action and mobile responsiveness.</li>
              <li>Supported enhancements that improved load performance and user flow.</li>
              <li>Demonstrated ability to translate analysis into live, user-facing improvements.</li>
            </ul>
            <p class="note">Live project – changes were deployed on the production website.</p>
            <p><span class="pill">UX Optimisation</span><span class="pill">Live Site</span></p>
          </div>
        </div>
      </section>

      <section id="contact">
        <h2>Contact</h2>
        <div class="contact-card">
          <p>
            If you are reviewing this portfolio as a recruiter or hiring manager, thank you for taking the time. These projects demonstrate how I work: structured, collaborative and outcome-focused, even when the scope is limited to MVP or prototype delivery.
          </p>
          <p>
            I would welcome the opportunity to discuss how I can bring the same clarity, ownership and delivery discipline to your team. Please feel free to contact me directly:
          </p>
          <p><strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/suzzie-ukpong-10a97517" target="_blank">linkedin.com/in/suzzie-ukpong-10a97517</a></p>
          <p><strong>Email:</strong> <a href="mailto:suzidina1@yahoo.com">suzidina1@yahoo.com</a></p>
        </div>
      </section>
    </div>
  </main>

  <footer>
    &copy; 2025 Suzzie Ukpong. Project portfolio – MVPs, prototypes and one live optimisation project.
  </footer>
</body>
</html>
