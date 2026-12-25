# Online Crime Reporting & Case Tracking System

A web app where citizens can file crime complaints, upload supporting evidence and track progress online. Administrators get their own interface to review cases, update status and priority, and keep an eye on complaint records.

> **Project type:** Academic web application  
> **Session:** 2025–2026  
> **Institution:** Lovely Professional University, School of Computer Applications  

## Overview

The goal is to replace paper-based reporting and manual follow-ups with something simpler. Citizens submit a complaint on the website, get a unique ID, and use it to check what's happening. Admins handle the other side: reviewing what comes in and keeping each case up to date. Complaint, user, department and evidence data is stored in a central MySQL database.

## Features

**For citizens**
- Register, log in and log out
- File a complaint with a title, description, category and department
- Upload evidence (JPG, PNG or PDF, up to 5 MB)
- Track a complaint by its ID, including status, priority, department, date and evidence

**For admins**
- View all complaints and dashboard summaries
- Search records and review details and evidence
- Set status (Pending, In Progress, Resolved)
- Set priority (Low, Medium, High)

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java |
| Backend | Spring Boot |
| Templating | Thymeleaf |
| Styling | HTML, CSS, Bootstrap |
| Database | MySQL |
| Persistence | Spring Data JPA / Hibernate |
| Build tool | Maven |
| Authentication | Session-based login (Google OAuth 2.0 is described in the project report) |
| Tools | Spring Tool Suite, Postman |

## Screenshots

These show the main user flows and the admin interface. Add the images to a `screenshots/` folder with the filenames below, or update the paths to match your repository.

### Home page
<p align="center">
  <img src="screenshots/1%20homepage.jpg" alt="Home page" width="800">
</p>

### Register a complaint
<p align="center">
  <img src="screenshots/1%20Register%20complaint.jpg" alt="Complaint form" width="500">
</p>

### Track a complaint
<p align="center">
  <img src="screenshots/3%20Track%20Complaint.jpg" alt="Tracking page" width="800">
</p>

### Admin complaint records
<p align="center">
  <img src="screenshots/4%20Complaint%20record.jpg" alt="Admin complaints table" width="800">
</p>

## Main Modules

1. **User authentication:** registration, login, logout and role-based access
2. **Crime reporting:** captures complaint details, category, department and incident description
3. **Case tracking:** lets citizens follow progress using a complaint ID
4. **Admin management:** lets authorized admins review complaints and update status and priority
5. **Evidence management:** handles evidence uploads and retrieval
6. **Dashboard and reporting:** shows complaint records and summaries
7. **Database management:** stores users, departments, complaints and related records
8. **Notifications:** described in the project report for new complaints and status updates

## How It Works

1. A citizen creates an account and logs in.
2. They fill in the complaint form, attach evidence and submit it.
3. The app saves the complaint and returns a complaint ID.
4. An admin reviews it and updates the status or priority.
5. The citizen enters the ID on the tracking page to see the latest details.

## Database

- **Users:** account and contact information
- **Departments:** names and descriptions
- **Complaints:** ID, title, description, category, status, priority, evidence path, creation time, user and department
- **Evidence files:** uploads referenced by each complaint

## Getting Started

You'll need a JDK (check `pom.xml` for the version), Maven, MySQL and an IDE such as Spring Tool Suite or IntelliJ IDEA.

**1. Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

**2. Create the database**

```sql
CREATE DATABASE crime_db;
```

**3. Configure `src/main/resources/application.properties`**

```properties
spring.application.name=ocr_cts
server.port=8765

spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
spring.thymeleaf.cache=false

spring.datasource.url=jdbc:mysql://localhost:3306/crime_db
spring.datasource.username=<YOUR_MYSQL_USERNAME>
spring.datasource.password=<YOUR_MYSQL_PASSWORD>
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB
```

Use your own credentials, and never commit passwords or OAuth secrets to GitHub.

**4. Run the app**

```bash
./mvnw spring-boot:run       # Linux / macOS
.\mvnw.cmd spring-boot:run   # Windows
mvn spring-boot:run          # installed Maven
```

Then open http://localhost:8765.

## Project Structure

A typical layout (yours may differ slightly):

```text
online-crime-reporting/
├── src/main/
│   ├── java/com/project/
│   │   ├── controller/
│   │   ├── models/
│   │   ├── repo/
│   │   └── services/
│   └── resources/
│       ├── static/
│       ├── templates/
│       └── application.properties
├── uploads/
├── screenshots/
├── pom.xml
└── README.md
```

## Testing

The project report covers:

- **Unit testing** of registration, login, submission and status updates
- **Integration testing** across submission, storage, admin updates and tracking
- **System testing** of the whole app, including evidence upload and role-based access
- **User acceptance testing** for usability and accessibility

Performance testing is listed as future work, with Apache JMeter suggested for measuring load and response times.

## Security Notes

This is a student project, not a production-ready law-enforcement service. Before any real-world use:

- Hash passwords properly and never store them in plain text
- Check authorization on every admin and evidence endpoint
- Validate uploads by content, rename files safely and keep them out of public folders
- Add CSRF protection, secure session cookies, HTTPS and audit logging
- Set up backups, retention rules and access controls
- Get security, privacy and legal reviews

## Future Enhancements

- Mobile app
- Cloud deployment and backups
- AI-assisted crime trend analysis
- GPS-based location capture
- Department performance analytics
- Multi-language support
- Integration with authorized government and emergency systems

## Contributors

- Anant Maurya
- Niyamatulla Ansari
- Simranjeet Kaur
- Sourish Kumar Biswas

## License

Add a license before making the repository public. Without one, the project isn't automatically open source and others have limited rights to reuse it.
