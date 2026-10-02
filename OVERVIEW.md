
Project Description
The Time Sheet System (TSS) is a Jakarta EE web application designed to support employees in recording and managing their working hours and time sheets under one or more employment contracts.
The system supports the time sheet process from contract management and recording working hours through signing and archiving. It is intended to support the time sheet process and reduce the effort and errors associated with paper- and spreadsheet-based solutions. The system keeps track of hours due and completed, provides statistics, and supports reminders for missing entries, reports, and signatures.
The TSS also provides functionality for managing contracts, viewing and managing time sheets, signing and archiving time sheets, and controlling access to personal data. Since the system processes sensitive personal information, it is designed to ensure that only authorized users can access the relevant data and to support privacy and confidentiality.
About This Wiki
This GitLab Wiki serves as the central documentation for the TSS developed by Group Bravo for the Jakarta EE Web Applications 2026 course.
It provides an overview of the project, its requirements, architecture, development process, and team organization. The wiki also contains the documentation required by the examination task, including the project manual, requirement status, implementation decisions, and project-related documentation.
The information is organized into separate pages to make the project structure and the development process easy to understand and navigate.
Wiki Contents


Architecture

1 Overview
The BRAVO-TSS application is a Jakarta EE web application for managing timesheets, contracts, employees, holidays, and related user information. The application follows a layered architecture and is divided into two main Java modules: BRAVO-TSS-war and BRAVO-TSS-ejb.
The WAR module provides the web-based presentation layer and handles user interaction through Jakarta Faces and PrimeFaces. It also contains the web-related components of the application, including the RESTful web services and web beans.
The EJB module contains the main business functionality and the components responsible for accessing and managing persistent data. It contains the application's business logic, data access objects (DAOs), data transfer objects (DTOs), entities, implementations, utility classes, and EJB components.
The BRAVO-TSS application is deployed on GlassFish Server 7.0.21. The application uses Jakarta Faces and PrimeFaces for the web interface, Enterprise JavaBeans (EJB) for the business layer, JPA for persistence, and MariaDB as the database system.
The following diagram illustrates the general layered architecture used as the basis for the application's structure.


<img width="915" height="622" alt="image" src="https://github.com/user-attachments/assets/291ebd2c-43b0-47d8-887e-4bc821010aa3" />



Figure 1: General layered architecture
The diagram separates the application into four conceptual layers:

Presentation: Provides the user interface, displays information, and receives user input.
Application Logic: Controls the sequence of actions, navigation, validation, access control, and the processing of user input.
Business Logic: Implements the actual application functions and coordinates operations between the application and the persistent data.
Database: Provides persistent storage for the application's data.

In the BRAVO-TSS implementation, these responsibilities are distributed primarily between the WAR and EJB modules. The WAR module is responsible mainly for presentation and web-related application logic, while the EJB module contains the business logic and data access functionality. The persistence layer connects the application to the MariaDB database.

2 Layered Architecture
The BRAVO-TSS application is implemented according to a layered architecture that separates presentation, application logic, business logic, and data persistence. The architecture defines distinct responsibilities for each layer and provides a structured separation between user interaction, application control, business functionality, and persistent data management.
2.1 Architectural Model
The layered architecture introduced in the Overview is realized in BRAVO-TSS using the Jakarta EE application model. The implementation is distributed across the Client, Web, EJB, and Database tiers, with the corresponding components responsible for processing requests and transferring data between the user interface, business functionality, and persistent storage.

<img width="812" height="728" alt="image" src="https://github.com/user-attachments/assets/677bf8ba-5eaa-4c08-b7b4-79de28143e48" />


Figure 2: Jakarta EE architecture and interaction between the application layers
The Jakarta EE architecture maps the conceptual layers to specific application components. The Presentation Layer is represented by the browser and XHTML/JSF pages, while the Application Logic Layer includes components such as the Faces Servlet, backing beans, JSF Render Kit, and EJB references. The Business Logic Layer provides the Facades and their business functionality, while the EIS layer connects the application to persistent storage through JPA and JDBC.
The BRAVO-TSS implementation uses these Jakarta EE components to realize the layered architecture described above. The concrete implementation of the individual layers and their components is described in the following sections.
The main architectural flow can be summarized as:
Presentation → Application Logic → Business Logic → Persistence → MariaDB
2.2 Layer Implementation
The following sections describe how the individual architectural layers are implemented in the BRAVO-TSS application.
2.2.1 Presentation Layer
The presentation layer is implemented in the BRAVO-TSS-war module. It contains the web pages used by the different user roles and provides the interface through which users interact with the application.
The web interface uses Jakarta Faces together with PrimeFaces 15.0.3. The WAR module contains the different views required by the application, including views that are available to specific roles or shared between multiple roles. The module also contains the bravo.css stylesheet for the application's visual presentation.
The presentation layer does not directly access the database. Instead, user actions are passed to the application's web and business components, which perform the required processing.
2.2.2 Application Logic
The application logic is primarily located in the web module. It controls interactions between the web pages and the underlying business functionality. The source packages include:

rest
tss.web
tss.web.Bean
tss.web.i18n
tss.web.servlet

The web beans handle interactions between the JSF pages and the application's backend functionality. The application also provides three RESTful web services, which expose selected application functionality through REST endpoints.
This layer is also responsible for web-specific concerns such as navigation, processing user input, and connecting the presentation layer to the business layer.
2.2.3 Business Logic
The business logic is implemented mainly in the BRAVO-TSS-ejb module. This module contains the components responsible for implementing the application's actual business operations.
The EJB module is organized into packages for different responsibilities, including:

DAO: Provides data access functionality.
DTO: Provides data transfer objects for transferring data between application components.
Entities: Represents persistent application data.
Logic: Contains the application's business logic.
Impl: Contains implementations of the defined interfaces and functionality.
Util: Provides utility functionality shared by different components.

The EJB module also contains the application's EJB beans. These components provide the business functionality used by the web layer and coordinate operations involving the persistent data.
The separation between the web and EJB modules ensures that the web interface does not need to implement the underlying business rules or database operations itself.
2.2.4 Persistence Layer
The persistence layer is responsible for storing and retrieving application data. The application uses JPA to map Java entities to database tables and to perform persistence operations. The persistence configuration is defined in persistence.xml.
The EJB module contains the entities and DAOs used to interact with persistent data. The persistence layer ultimately communicates with the MariaDB database through JDBC.
The application server, GlassFish, provides the runtime environment for the Jakarta EE application and manages the relevant persistence and database resources.

3 BRAVO-TSS-ejb
The BRAVO-TSS-ejb module contains the business and data-related functionality of the application. It represents the main business tier of the architecture and is executed within the EJB container provided by GlassFish.
The module is organized into several packages according to their responsibilities.
3.1 DAO
The DAO (Data Access Object) package contains components responsible for accessing persistent data. DAOs provide an abstraction between the business logic and the underlying persistence mechanism.
This means that business components can request or modify data without directly implementing database access operations.
3.2 DTO
The DTO (Data Transfer Object) package contains objects used to transfer data between different application components. DTOs allow data to be passed between layers without exposing the internal persistence entities where this is not required.
All @Remote business interfaces expose only DTOs and IDs. JPA entities are used exclusively inside the business logic and DAO layers and never cross the facade boundary.
3.3 Entities
The Entities package contains the application's persistent entity classes. These classes represent data that is stored in the database and are mapped to database tables using JPA.
The entities form the connection between the application's object-oriented model and the relational MariaDB database.
3.4 Logic
The Logic package contains the application's business logic. It implements the rules and operations required by the TSS system and coordinates the required data access operations.
3.5 Impl
The Impl package contains implementations of application interfaces and related functionality. This separates interface definitions from their concrete implementations.
Business rule violations are raised in the EJB impl layer. Backing beans in the WAR module catch these exceptions and translate them into FacesMessage feedback shown to the user.
3.6 Util
The Util package contains utility functionality used by different components of the EJB module.
3.7 EJB Beans
The EJB module also contains the application's Enterprise JavaBeans. These components provide the business functionality used by the web layer and are managed by the GlassFish EJB container.
The EJB architecture can be illustrated using the following diagram:

<img width="937" height="693" alt="image" src="https://github.com/user-attachments/assets/da288fa2-2d21-4f86-a600-a535aa88ef9a" />


Figure 3: EJB and persistence architecture
The diagram shows the relationship between the business functions, data access objects, entities, JPA, JDBC, and the database. In the BRAVO-TSS implementation, the web layer communicates with the business components in the EJB module. The business components use the DAOs and entities to access persistent data. JPA provides the persistence mechanism, while JDBC provides the connection to the MariaDB database.
3.8 Configuration Files
The EJB module contains the following configuration files:

MANIFEST.MF – contains metadata for the EJB archive.
persistence.xml – defines the JPA persistence configuration used by the application.

The persistence.xml file is particularly important for the persistence layer because it defines the persistence unit used to connect the application's entities with the configured database environment.

4 BRAVO-TSS-war
The BRAVO-TSS-war module contains the web application and represents the main entry point for user interaction.
Its structure can be divided into the following areas:
4.1 Web Pages
The module contains the application's web pages and views. These pages are implemented using Jakarta Faces and PrimeFaces 15.0.3. Different views are provided for different user roles, while some views can be accessed by more than one role.
The bravo.css file contains the application's custom styling.
4.2 Web Source Packages
The WAR module contains the following main source packages:

rest – contains the RESTful web services.
tss.web – contains general web-related components.
tss.web.Bean – contains web beans used by the JSF views.
tss.web.i18n – contains functionality related to internationalization and language support.
tss.web.servlet – contains servlet-related web functionality.

The module currently provides three RESTful web services in addition to the JSF-based web interface.
4.3 Configuration Files
The WAR module contains several configuration files used by Jakarta EE and the application server:

MANIFEST.MF – contains metadata for the web archive.
beans.xml – enables and configures CDI bean discovery for the module.
faces-config.xml – contains Jakarta Faces configuration.
glassfish-web.xml – contains GlassFish-specific web application configuration.
web-fragment.xml – provides web application configuration that can be combined with the main web configuration.
web.xml – contains the web application's deployment configuration.

4.4 Libraries
The WAR module uses the required Jakarta EE and application-server libraries together with PrimeFaces 15.0.3 and JDK 21.
The module is deployed as part of the application to GlassFish Server 7.0.21.

5 Persistence
The BRAVO-TSS application uses MariaDB as its relational database and JPA 3.1 as its persistence framework, with EclipseLink as the JPA persistence provider.
The persistent data is represented in the application by JPA entity classes in the EJB module. DAOs provide the data access operations used by the business logic. JPA, implemented by EclipseLink, translates operations on the entity objects into database operations.
The general persistence flow is:
EJB Business Logic → DAO → JPA Entities → EclipseLink (JPA) → JDBC → MariaDB
The database connection is provided through the GlassFish application server. The application uses the configured JNDI resource jdbc/BRAVO-TSS to access the database.
The persistence configuration is defined in persistence.xml. GlassFish provides the application-server environment in which the persistence unit, database connection, and related resources are managed.
This separation ensures that database-specific operations remain within the persistence and data access parts of the application instead of being implemented directly in the web pages.

6 Security Architecture
The TSS uses GlassFish security mechanisms for authentication and role-based authorization. User credentials are stored in the PERSON table, while role memberships are determined through the PERSON_ROLE_VIEW database view. The application uses a GlassFish JDBC Realm to connect these database entries with the security roles defined by the application.
Authentication: Users are authenticated using their email address stored in the EMAILADDRESS column of the PERSONtable. The corresponding password information is stored in the PASSWORD column. The GlassFish JDBC Realm retrieves and validates the stored credentials using the configured database connection.
Authorization: After successful authentication, the user's assigned roles are retrieved from the PERSON_ROLE_VIEW. The ROLE column identifies the roles assigned to each user. These roles are used by the application to restrict access to functionality according to the user's permissions.
Database and Realm Integration: The JDBC Realm connects the application's database with the GlassFish security infrastructure. The PERSON_ROLE_VIEW provides the mapping between users and their assigned roles, while the jdbc/BRAVO-TSS JNDI resource is used to access the application's database.
Passwords are stored as SHA-256 digests and encoded using Base64.
