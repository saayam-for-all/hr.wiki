This page identifies various roles and their responsibilities in our Saayam For All organization. 

Basically we have two major types of roles in our organization - Programming/Technical and Non-programming/Non-technical. This is totally a personal choice of the individual to do some serious programming in any of their preferred languages e.g. Java, Python, Javascript etc. or to pick up some non programming roles like business analysts, product managers, project managers, finance, marketing etc.

## Programming/Technical Roles

Technical teams are responsible for designing, developing, testing, deploying, securing, and maintaining the Saayam For All platform. Members can contribute to multiple teams based on their skills, interests, and organizational needs. Teams collaborate with Product Managers, Business Analysts, Project Managers, and other technical teams to deliver features and improvements.

### Full Stack Developer

* Full Stack Developers are responsible for developing and maintaining features across the frontend and backend of Saayam's applications.  
* They can contribute to one or more of the following teams, depending on their technical expertise and interests. They are not expected to work in every team.  
* They collaborate with other developers, designers, and testers to ensure that features are functional, reliable, maintainable, and meet user requirements.

#### Frontend

* **Web Application**  
  * Develop and maintain the user-facing web application using technologies such as React, JavaScript, and related frameworks.  
  * Implement new features, integrate backend APIs, fix bugs, and ensure that the application is responsive, accessible, and compatible with different browsers across different devices.  
* **Mobile Application**  
  * Develop and maintain mobile applications for Android and iOS using technologies such as React Native.  
  * Implement mobile-specific features, integrate backend services, and ensure a consistent user experience across supported devices.  
* **User Experience (UX)**  
  * Design intuitive and accessible user interfaces for Saayam's web and mobile applications.  
  * Create wireframes, prototypes, and user flows, and collaborate with developers and Product Managers to translate user requirements into effective designs.  
  * Identify opportunities to improve usability, accessibility, and the overall user experience.

#### Backend

Backend developers are responsible for implementing the business logic, APIs, and services that support Saayam's applications. They work with frontend, database, and infrastructure teams to ensure reliable and secure integration between system components.

* **Python**  
  * **Communications**  
    * Develop and maintain services that enable communication between beneficiaries, volunteers, administrators, and other platform users.  
    * Support communication features such as email, notifications, messaging, and audio/video communication, as required by the platform.  
  * **Geospatial**  
    * Develop location-based services and geospatial functionality to support help requests and volunteer coordination.  
    * Implement features such as location search, distance calculations, and proximity-based matching to help connect beneficiaries with appropriate volunteers.  
  * **Data Engineering/Analytics**  
    * Develop and maintain Python-based data pipelines, services, and integrations that support Saayam's operational and analytical needs.  
    * Work on data ingestion, processing, transformation, and analysis in collaboration with other team members.  
    * Contribute to backend functionality and APIs that enable data-driven features and insights across the platform.  
  * **Generative AI/ML**  
    * Develop and integrate AI/ML capabilities to improve the functionality and effectiveness of Saayam's applications.  
    * Explore and implement solutions involving machine learning models, large language models, and other AI technologies for use cases such as intelligent assistance, information retrieval, and automation.  
    * Evaluate model performance, reliability, and suitability before integrating AI-driven features into the platform.  
* **Java**  
  * **Volunteer Microservice**  
    * Develop and maintain backend services responsible for managing volunteer/user-related functionality, including volunteer profiles, registration, and other related operations.  
    * Implement APIs and business logic that support volunteer/user management and coordination with other platform services.  
  * **Request Microservice**  
    * Develop and maintain backend services responsible for managing help requests submitted by beneficiaries.  
    * Implement functionality for creating, updating, tracking, and managing requests, including integration with other microservices involved in the help-request lifecycle.

### Data Engineer

* Data Engineers contribute to the Data Engineering/Analytics team by designing, developing, and maintaining data pipelines and infrastructure.  
* They work on data ingestion, cleaning, transformation, storage, and processing to ensure data is accurate, reliable, and accessible.  
* They collaborate with Backend Developers, Data Analysts, and AI/ML teams to support reporting, analytics, and machine learning applications.

### DevSecOps Engineer

* The DevSecOps team is responsible for managing the infrastructure, deployment processes, and operational reliability of Saayam's applications.  
* They develop and maintain CI/CD pipelines, automate infrastructure provisioning, and manage cloud resources and application environments.  
* They integrate security best practices into the software development and deployment lifecycle, including access management, vulnerability scanning, and secure configuration.  
* They collaborate with development and security teams to monitor application health, troubleshoot deployment issues, and improve system reliability and scalability.

### Software Development Engineer in Test (SDET)

* SDETs are responsible for ensuring the quality and reliability of Saayam's applications through automated and manual testing.  
* They design, develop, and maintain test frameworks and automated test cases covering frontend applications, backend APIs, and system integrations.  
* They perform functional, integration, regression, and other relevant testing to identify defects and prevent regressions.  
* They are NOT responsible for unit testing. Individual developers create and maintain unit test cases while developing features.  
* They collaborate with developers and DevSecOps teams to integrate automated tests into CI/CD pipelines and improve the overall quality of software releases.

### Security Engineer

* The Security team is responsible for identifying, assessing, and mitigating security risks across Saayam's applications, infrastructure, and data.  
* They review application designs, source code, configurations, and access controls to identify potential vulnerabilities and recommend improvements.  
* They work with developers and DevSecOps teams to implement security best practices, including secure authentication, authorization, data protection, and vulnerability management.  
* They help establish security policies, monitor potential threats, and coordinate the investigation and remediation of security incidents.

### Database Engineer

* The Database team is responsible for designing, implementing, and maintaining the databases that support Saayam's applications.  
* They develop and maintain database schemas, tables, relationships, queries, and other database objects in collaboration with backend developers.  
* They focus on data integrity, query performance, availability, backup and recovery, and appropriate database access controls.  
* They coordinate with Data Engineering, Backend, and DevSecOps teams to ensure reliable data storage and efficient integration with application services.

## Non Programming/Non Technical Roles

### HR Team
* This team is responsible for onboarding new members to our organization by contacting them via email or WhatsApp, adding them to one or more teams/WhatsApp groups & Slack channels based on their interest and handing them over to the leads/managers & project managers of those teams.
* This team is also responsible for issuing offer letters, experience letters etc ONLY to the members who have contributed to our organization and also recommended by their team leads & project managers.
* HR team handles any disputes among our members and also takes care of other logistics.
* Note that the experience from HR team may NOT be relevant for many of us on our resumes but this is like a domestic chore that all of us need to share to help ourselves.
 
### Business Analyst/Technical Program Manager/Program Manager/Release Manager
 * BAs are responsible to get a specific feature implemented and released. This feature could be a very big one e.g. implementing a market place in our applications or it could be a very simple one e.g. how to support location based help category in Create Help Request page.
 * BAs work with many stakeholders, specifically leads and managers BUT NOT with individual contributors to get this feature implemented end to end. They work with Product Managers to get the requirements docs finalized, they work with UX leads and UI leads to finalize the detailed UI required for this feature, they work with the backend leads to get the required backend support i.e. at micro services level and also at the database level. BAs work with project managers also to make sure that these tasks are getting implemented properly. Finally they work with the DevSecOps teams to get this feature deployed in various environments and finally release this feature in the production environment.
 * BAs act as release managers in our org. They are responsible to come up with a detailed CPM/PERT type of diagram that lists all the necessary steps/tasks needed to complete this feature. They come up with an approximate time lines for each of those tasks. Finally come up with a tentative date to release this feature. 
 * Whenever this particular feature is reviewed, they need to provide the latest status of this implementation i.e. how many of the tasks have been completed and how many tasks are still remaining and how this would affect the release date.
 * BAs work as a liaison between the executives and the rest of the leads/managers.
 * BAs, Product Managers, Finance and Marketing teams need to talk to the external organizations, for profit and non profit, to make them as our collaborators and try to get donations for our organizations.

### Product Manager
 * PMs own a feature or a functionality that is visible to the end users. 
 * When a Business Analyst asks them to work on a specific feature, they need to step into end user's shoes and come up with a requirements document. 
 * PMs come up with a user story or use case to list of the exact steps needed and identify the additional information needed to collect from the end users.
 * PMs work with UX leads and UI leads to finalize the UI needed to support this feature.
 * Once a feature is released, they continuously monitor how end users are using this feature and work on any further modifications/enhancements to this feature.
 * BAs, Product Managers, Finance and Marketing teams need to talk to the external organizations, for profit and non profit, to make them as our collaborators and try to get donations for our organizations.

### Project Manager
 * Project Managers are instrumental in getting things implemented.
 * Project managers with many programming projects and also non programming projects to make sure all the tasks in those respective groups are getting addressed properly on time and with the great quality. 
 * Project managers work with individuals and also leads/managers. 
 * Project managers use GitHub's Project feature to track all the projects in Kanban methodology. 
 * Project managers make sure that all the issues added to the Issues tab in the GitHub are up to date and they are triaged properly.

### Finance
 * Finance team is responsible for everything that is related to money. 
 * This team works in collaboration with business analysts and product managers to help them understand the financial implications of implementing a specific feature for our organization. 
 * This team is also responsible about the revenue model of our organization. How we are getting our revenues and how we are spending this money, collecting donations and sending donation receipts etc.
 * BAs, Product Managers, Finance and Marketing teams need to talk to the external organizations, for profit and non profit, to make them as our collaborators and try to get donations for our organizations.

### Marketing
 * Marketing team is responsible for creating a buzz about our applications on social media.
 * BAs, Product Managers, Finance and Marketing teams need to talk to the external organizations, for profit and non profit, to make them as our collaborators and try to get donations for our organizations.
