"AI-powered-Crop-Disease-Detection-Platform" 
AI-Powered Crop Disease Detection Platform

A cloud-based AI diagnostic platform designed to help smallholder farmers detect crop diseases early from smartphone leaf photos and receive actionable treatment, prevention, and expert guidance in Bengali and English.

Project Overview

Agriculture contributes roughly 11%–11.4% of Bangladesh's GDP (~10% globally) and relies heavily on smallholder farmers who often lack timely access to agricultural extension officers, particularly in remote areas. Delayed or inaccurate disease identification leads to severe crop losses, financial hardship, food insecurity, and unsafe overuse of chemical pesticides.

The AI-Powered Crop Disease Detection Platform bridges this gap by bringing expert-level plant diagnostics to any smartphone or web browser. Farmers can capture or upload a leaf image (supporting crops such as rice, potato, and tomato), receive an instant machine-learning diagnosis, review safe organic and chemical treatment options, and escalate ambiguous cases to agricultural field specialists.

Target Users & Roles

Role

Primary Responsibilities & Capabilities

Farmer

Register/log in via OTP & email, upload leaf photos with quality guidance, view instant AI diagnoses and treatment advice, request specialist reviews, search agricultural inputs, and track diagnosis history.

Agricultural Field Specialist

Review pending or ambiguous AI diagnoses, verify or correct results, provide tailored expert advice for severe cases, notify farmers, and track consultation reports.

Research & Pest Control Expert

Analyze regional disease trend reports and pathogen counts, evaluate treatment effectiveness across crop species, and publish or update treatment guidelines.

Input Supplier

Monitor regional disease demand reports and manage inventory (seeds, fertilizers, and organic/chemical treatments) so farmers can source inputs on time.

System Administrator

Manage user accounts and role-based access control (RBAC), maintain the disease/treatment knowledge base, deploy and track updated ML models, and oversee backups, security, and activity reports.

Core Modules & Features

1. User Registration, Authentication & Profile Management

Role-based access control (RBAC) across all five user roles.

Mobile OTP and email confirmation for registration and password recovery.

Profile management (contact info, location, primary crops) and Bengali / English language selection.

2. Crop Selection & Image Upload

Crop selection (Rice, Potato, Tomato) to route images to the appropriate detection model.

Camera capture or gallery upload with real-time quality guidance for blurred, dark, or unclear photos.

Automatic date tagging, optional permission-based location tagging, and optional symptom notes (e.g., spots, yellowing, wilting).

3. AI-Based Crop Disease Detection

Instant image recognition to identify crop diseases or confirm healthy leaves.

Automatic flagging of low-confidence/unclear results with prompts to retake the photo or escalate to a field specialist.

Support for continuous model retraining and version updates using expert-verified field cases.

4. Treatment & Prevention Guidance

Plain-language disease descriptions, common symptoms, and root causes.

Organic and chemical treatment recommendations paired with safe pesticide usage warnings.

Preventive practices (crop rotation, spacing, irrigation, field hygiene) presented with icons and visuals for low-literacy accessibility.

5. Diagnosis History & Reports

Personal diagnosis archive storing submitted images, detected diseases, advice, dates, and locations.

Search and filter by crop, disease, or date, plus re-check comparisons to track treatment progress.

Downloadable diagnosis reports for sharing with extension officers or input suppliers.

6. Expert Support & Disease Trend Insights

Specialist review queue for ambiguous or severe crop conditions.

Regional disease trend dashboards and pathogen counts by crop, area, and season for researchers and suppliers.

7. System Administration & Dashboard

Centralized overview of active users, submitted images, and detection statistics.

Knowledge base management, ML model deployment/accuracy tracking, and automated backup/security controls.

Development Methodology & Timeline

This project is structured using the Agile (Scrum) process model across five 2-week sprints (10 weeks total), managed with Git and Trello, and designed in Figma:

Sprint

Timeline

Key Activities & Deliverables

Sprint 1

Weeks 1–2

Requirement analysis, user stories & product backlog, Figma UI/UX design, database design

Sprint 2

Weeks 3–4

User authentication/registration, role-based access, crop selection & leaf image upload

Sprint 3

Weeks 5–6

AI model training & testing, disease detection integration

Sprint 4

Weeks 7–8

Treatment & prevention advice, diagnosis history, admin dashboard

Sprint 5

Weeks 9–10

System testing, bug fixing, final documentation, and deployment

Quality & Non-Functional Targets

Performance: Page loads within 3 seconds on mid-range devices; image upload and disease prediction within 5 seconds for 93% of requests on 4G networks.

Accuracy & Reliability: At least 90% overall model accuracy on held-out and field images (<10% failure rate), 99.5% error-free prediction availability, automatic upload retry, and 99% monthly uptime with daily automated backups (<4-hour recovery).

Security & Compliance: HTTPS/TLS 1.2+ encryption, securely hashed passwords, 30-minute inactivity session timeout, explicit user consent for image/location collection, and alignment with Bangladesh data protection regulations and GDPR principles.

Compatibility & Scalability: Supports Android 8.0+ and modern web browsers (Chrome, Edge) across mobile, tablet, and desktop; scales from 1,000 to 10,000+ registered users with at least 70% unit test coverage on core modules.

Project Team

American International University-Bangladesh (AIUB)

Faculty of Science & Technology (FST) — Department of Computer Science

Software Engineering Project Report (Group 05, Section N — Fall 26-27)

SL

Student Name

Student ID

1

Khadiza Akter Maria

24-59863-3

2

Anol Das

25-61443-1

3

Swarna Karmakar

24-57405-2

4

Anindita Dhar

24-57832-2

5

Israt Rahman Noushin

24-57560-2