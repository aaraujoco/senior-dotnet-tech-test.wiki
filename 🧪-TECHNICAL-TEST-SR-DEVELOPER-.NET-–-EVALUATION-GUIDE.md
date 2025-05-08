</br>
<h2>🛠️ Required Technologies & Tools</h2>
<table border="1" cellpadding="8" cellspacing="0">
    <thead>
        <tr style="background-color: #f2f2f2;">
            <th>Technology</th>
            <th>Purpose</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>.NET 8</td>
            <td>Backend API and business logic</td>
        </tr>
        <tr>
            <td>SQL Server</td>
            <td>Data persistence and stored procedure management</td>
        </tr>
        <tr>
            <td>C#</td>
            <td>Core programming language</td>
        </tr>
        <tr>
            <td>NUnit</td>
            <td>Unit testing framework</td>
        </tr>
        <tr>
            <td>Dapper</td>
            <td>Simple, high-performance micro-ORM (Object-Relational Mapper) for .NET. It is developed by the team at Stack Overflow and is widely used when you want direct SQL execution with better performance than full ORMs like Entity Framework, while still enjoying strong mapping capabilities.</td>
        </tr>
        <tr>
            <td>Ocelot</td>
            <td>Open-source API Gateway built specifically for the .NET platform, designed to unify and manage internal microservices or downstream APIs through a single entry point.</td>
        </tr>
        <tr>
            <td>Entity Framework (EF)</td>
            <td>Open-source Object-Relational Mapper (ORM) developed by Microsoft for .NET. It allows developers to work with a database using .NET objects, eliminating most of the data-access code you'd typically write using SQL.</td>
        </tr>
        <tr>
            <td>FluentValidation</td>
            <td>Popular .NET library used to apply strongly-typed validation rules to your objects using a fluent (readable, chainable) syntax. It's commonly used in ASP.NET Core applications to validate models in services, controllers, or API endpoints.</td>
        </tr>
        <tr>
            <td>MediatR</td>
            <td>Simple but powerful library that helps implement the Mediator pattern in .NET. It promotes clean architecture by decoupling request senders from handlers, making code more maintainable, testable, and organized.</td>
        </tr>
        <tr>
            <td>AutoMapper</td>
            <td>.NET library that automatically maps one object type to another. It's especially useful for converting between domain models, DTOs, and view models, reducing boilerplate code.</td>
        </tr>
        <tr>
            <td>Visual Studio</td>
            <td>IDE (recommended for running the solution)</td>
        </tr>
    </tbody>
</table>
</br>
<h2>🔍 Criteria for development</h2>

<h3>✅ 1. Code Quality</h3>
<ul>
  <li>Clean, readable, and consistent formatting</li>
  <li>Proper use of SOLID principles</li>
  <li>Correct use of interfaces and dependency injection</li>
  <li>Proper error handling and logging (where applicable)</li>
</ul>

<h3>✅ 2. .NET 8 Features</h3>
<ul>
  <li>Use of modern .NET 8 constructs</li>
  <li>Async/await usage</li>
  <li>Nullable reference types where appropriate</li>
</ul>

<h3>✅ 3. SQL Server Usage</h3>
<ul>
  <li>Proper table creation with constraints and relationships</li>
  <li>Use of stored procedures for data operations</li>
  <li>Efficiency of queries</li>
  <li>Secure parameter handling</li>
</ul>

<h3>✅ 4. Unit Testing with NUnit</h3>
<ul>
  <li>Test methods are descriptive and cover main logic paths</li>
  <li>Use of assertions (Assert.That, Assert.IsTrue, etc.)</li>
  <li>Mocking dependencies where needed (e.g., Moq or FakeObjects)</li>
  <li>Coverage of edge cases and error scenarios</li>
</ul>

<h3>✅ 5. Execution & Setup</h3>
<ul>
  <li>Application builds and runs successfully</li>
  <li>Database schema and test data can be created easily</li>
  <li>Tests can be run using <code>dotnet test</code> or within Visual Studio</li>
</ul>

<h2>🏗️ Architecture</h2>

<p>This project follows a layered architecture that separates concerns across different responsibilities to improve maintainability, testability, and scalability.</p>

<h3>🔸 Layers</h3>
<ul>
  <li><strong>Domain</strong>: Contains core business entities, value objects, interfaces, and domain-specific exceptions.</li>
  <li><strong>Application</strong>: Houses use cases, services, DTOs, commands, and queries (optionally using MediatR).</li>
  <li><strong>Infrastructure</strong>: Implements data access logic (using Dapper or Entity Framework), repository interfaces, and configuration services.</li>
  <li><strong>Presentation</strong>: If included, handles the API layer, controllers, request validation (e.g., FluentValidation), and AutoMapper profiles.</li>
  <li><strong>Tests</strong>: Contains unit and integration tests using NUnit and mocking tools like Moq.</li>
</ul>

<h3>🔧 Key Concepts</h3>
<ul>
  <li><strong>Dependency Injection</strong>: Ensures decoupling between layers by injecting abstractions instead of concrete implementations.</li>
  <li><strong>Clean Architecture Principles</strong>: Business logic is isolated from infrastructure and frameworks.</li>
  <li><strong>Asynchronous Programming</strong>: All I/O operations follow async/await patterns for performance.</li>
</ul>

<h2>📂 Project Structure</h2>

<pre>
<code>
/ProjectRoot
│
├── /Domain
│   └── Entity Models, Interfaces, Custom Exceptions
│
├── /Application
│   └── DTOs, Use Cases, Business Logic
│
├── /Infrastructure
│   └── Repositories, Data Access, Connection Providers
|
│├── /Presentation
│   └── controllers, request validation (FluentValidation), and AutoMapper profiles.
|
├── /Tests
│   └── NUnit Unit Tests
│
├── appsettings.json
├── README.md
</code>
</pre>
</br>
<h2>✅ Best Practices Applied</h2>

<p>During the development of the technical test, best practices were actively followed to ensure high-quality, maintainable, and scalable code.</p>

<ul>
  <li><strong>Code Quality</strong>:
    <ul>
      <li>Consistent naming conventions (PascalCase for types, camelCase for variables) were used across the solution.</li>
      <li>SOLID principles guided the design of services, ensuring separation of concerns and flexibility through abstraction.</li>
      <li>Clean and readable formatting was maintained using .editorconfig and IDE conventions.</li>
    </ul>
  </li>

  <li><strong>Error Handling</strong>:
    <ul>
      <li>Custom exception classes were created to handle domain-specific errors cleanly.</li>
      <li>Try/catch blocks were implemented around risky operations, and errors were logged properly for traceability.</li>
    </ul>
  </li>

  <li><strong>Architecture</strong>:
    <ul>
      <li>The project structure followed Clean Architecture principles, separating domain, application, and infrastructure concerns.</li>
      <li>Dependency Injection was used to decouple components and allow for easier testing and maintenance.</li>
    </ul>
  </li>

  <li><strong>Asynchronous Programming</strong>:
    <ul>
      <li>All service and repository methods were implemented using <code>async/await</code> to improve responsiveness and scalability.</li>
    </ul>
  </li>

  <li><strong>Secure and Efficient Data Access</strong>:
    <ul>
      <li>Parameterized queries and stored procedures were used to prevent SQL injection and optimize query performance.</li>
      <li>Dapper was used for lightweight and efficient database interactions.</li>
    </ul>
  </li>

  <li><strong>Testing</strong>:
    <ul>
      <li>NUnit was used to write unit tests covering the core business logic and edge cases.</li>
      <li>Dependencies were mocked using Moq to isolate test scenarios and assert behaviors independently.</li>
    </ul>
  </li>

  <li><strong>Version Control</strong>:
    <ul>
      <li>Meaningful commit messages were used to describe changes clearly.</li>
      <li>Each feature was developed in isolation using separate branches to maintain a clean history.</li>
    </ul>
  </li>
</ul>
</br>
<h2>🚀 Manage Performance</h2>

<p>Performance management was an essential part of the project implementation. Several techniques and optimizations were applied to ensure fast, efficient, and scalable operations across all application layers.</p>

<ul>
  <li><strong>Asynchronous Programming</strong>:
    <ul>
      <li>All I/O-bound operations (database access, file handling) were implemented using <code>async/await</code> to avoid thread blocking and improve scalability.</li>
      <li><code>ConfigureAwait(false)</code> was used in library code where synchronization context was not required, optimizing execution flow.</li>
    </ul>
  </li>

  <li><strong>Optimized Data Queries</strong>:
    <ul>
      <li>Only required columns were retrieved in queries using projections to minimize payload and improve query speed.</li>
      <li>Stored procedures were used to encapsulate and optimize complex data logic directly in the database layer.</li>
      <li>SQL indexes were used to enhance filtering and sorting performance in frequently queried columns.</li>
    </ul>
  </li>

  <li><strong>Efficient Resource Management</strong>:
    <ul>
      <li>Database connections were properly managed and disposed using <code>using</code> statements and scoped services.</li>
      <li>Dependency injection was configured with appropriate lifetimes (<code>Scoped</code>, <code>Transient</code>, <code>Singleton</code>) to reduce memory pressure and promote reuse.</li>
    </ul>
  </li>

  <li><strong>Logging and Profiling</strong>:
    <ul>
      <li>Structured logging with Serilog was integrated to track execution time and performance bottlenecks.</li>
      <li>Critical operations and endpoints were monitored to help with diagnostics and future tuning.</li>
    </ul>
  </li>

  <li><strong>Scalability</strong>:
    <ul>
      <li>The application design followed clean and layered architecture to enable horizontal scaling and clear separation of concerns.</li>
      <li>Service boundaries were respected to allow for future microservice or distributed architecture migration if needed.</li>
    </ul>
  </li>
</ul>

</br>
<h2>🔐 Security</h2>

<p>Security was a key focus in the development of the application, and proper authentication and authorization mechanisms were implemented using ASP.NET Core Identity.</p>

<ul>
  <li><strong>Authentication</strong>:
    <ul>
      <li>ASP.NET Core Identity was configured to manage user accounts, login, password hashing, and token generation.</li>
      <li>JWT (JSON Web Token) Bearer authentication was used for stateless and scalable API access.</li>
      <li>Secure token generation and validation was handled using symmetric keys stored securely in configuration.</li>
    </ul>
  </li>

  <li><strong>Password & Account Security</strong>:
    <ul>
      <li>Strong password requirements were enforced via ASP.NET Identity configuration (length, digits, uppercase, etc.).</li>
      <li>Account lockout and email confirmation were configured to protect against brute-force attacks and impersonation.</li>
    </ul>
  </li>

  <li><strong>Secure Configuration</strong>:
    <ul>
      <li>All sensitive values such as connection strings and JWT secrets were stored in <code>appsettings.json</code> or injected via environment variables.</li>
      <li>Configuration values were accessed securely using the built-in <code>IConfiguration</code> interface.</li>
    </ul>
  </li>

  <li><strong>Data Protection</strong>:
    <ul>
      <li>User data and authentication tokens were transmitted over HTTPS only.</li>
      <li>No sensitive data was exposed in logs or error responses.</li>
    </ul>
  </li>
</ul>
</BR>
<h2>🧱 Microservices Architecture Overview</h2>

<p>This project adopts a modern, scalable <strong>microservices architecture</strong> designed for real estate management. Each service is independently deployable and responsible for a specific business domain, enabling maintainability, flexibility, and secure operations.</p>

![Architecture drawio](https://github.com/user-attachments/assets/290ec2af-ef6a-4b13-b335-58abba2246e7)


<h3>🔷 1. API Gateway</h3>
<ul>
  <li><strong>Purpose:</strong> Acts as a single entry point for all external client requests.</li>
  <li><strong>Responsibilities:</strong>
    <ul>
      <li>Routes requests to the appropriate downstream services.</li>
      <li>Handles authentication, authorization, logging, and throttling.</li>
      <li>Supports API versioning, CORS, and request aggregation.</li>
    </ul>
  </li>
  <li><strong>Technology:</strong> Ocelot for .NET</li>
</ul>

<h3>🔐 2. Security API (Identity Service)</h3>
<ul>
  <li><strong>Purpose:</strong> Manages authentication and authorization.</li>
  <li><strong>Responsibilities:</strong>
    <ul>
      <li>User and role management with ASP.NET Core Identity.</li>
      <li>JWT-based authentication and token issuance.</li>
      <li>Endpoint protection via role- or policy-based authorization.</li>
    </ul>
  </li>
  <li><strong>Technologies:</strong> ASP.NET Core Identity, JWT Authentication</li>
</ul>

<h3>🏠 3. Property Management API</h3>
<ul>
  <li><strong>Purpose:</strong> Manages the core business logic related to real estate properties.</li>
  <li><strong>Responsibilities:</strong>
    <ul>
      <li>Create, update, delete, and retrieve property records.</li>
      <li>Enforces domain rules and validations using clean architecture principles.</li>
      <li>Integrates with the Property Trace Service to enrich property data.</li>
    </ul>
  </li>
  <li><strong>Patterns:</strong> Clean Architecture, CQRS with MediatR, DDD</li>
</ul>

<h3>🧾 4. Property Trace Service</h3>
<ul>
  <li><strong>Purpose:</strong> Provides historical traceability and property transaction logs.</li>
  <li><strong>Responsibilities:</strong>
    <ul>
      <li>Stores and retrieves property trace events such as sales, tax changes, and valuation history.</li>
      <li>Exposes REST endpoints for consumption by the Property Management API.</li>
      <li>Operates through stored procedures for performance and data integrity.</li>
    </ul>
  </li>
  <li><strong>Database:</strong> SQL Server with stored procedures</li>
</ul>

<h3>🔌 Infrastructure & Communication</h3>
<ul>
  <li><strong>Database:</strong> SQL Server with referential integrity</li>
  <li><strong>Communication:</strong> RESTful HTTP between services</li>
  <li><strong>Security:</strong> JWT authentication handled by the Identity API</li>
  <li><strong>Deployment:</strong> Containerized, ready for Docker or Kubernetes</li>
</ul>

<h3>✅ Benefits</h3>
<ul>
  <li><strong>Horizontal Scalability:</strong> Each service can be scaled independently.</li>
  <li><strong>Separation of Concerns:</strong> Clear boundaries between services improve maintainability.</li>
  <li><strong>Centralized Security:</strong> Authentication and authorization are handled consistently.</li>
  <li><strong>Observability:</strong> Logs, tracing, and error handling are easier to manage.</li>
</ul>
</br>
<h2>🚀 Setup Instructions</h2>

<h3>✅ 1. Clone the repository</h3>
<pre><code>https://github.com/aaraujoco/senior-dotnet-tech-test.git</code></pre>


<h3>✅ 2. Create the database</h3>
<ol>
  <li>Execute the SQL script located in <code><a href="https://github.com/aaraujoco/senior-dotnet-tech-test/tree/main/ConfigFiles/SQLQuery.sql" target="_blank">SQLQuery.sql</a></code></li>
</ol>
<p><strong>Note:</strong> Ensure the SQL user has sufficient privileges (<code>db_owner</code>).</p>

<h3>✅ 3. Configure the connection string</h3>
<p>Open <code>appsettings.json</code> and edit:</p>
<pre>
<p>To Projects <code>PropertyManager.API</code> and <code>PropertyManager.API.Trace</code></p>
<code>Use the "ConnectionStrings": {
  "DefaultConnection": "Server=Server=YOU-SERVER;Database=RealEstateDB;Trusted_Connection=True;TrustServerCertificate=True;"
}
</code></pre>
<pre>
<p>To Projects <code>PropertyManager.API.Gateway</code> and <code>PropertyManager.API.Security</code></p>
<code>Use the "ConnectionStrings": {
  "DefaultConnection": "Server=Server=YOU-SERVER;Database=RealEstateDBSecurity;Trusted_Connection=True;TrustServerCertificate=True;"
}
</code></pre>
<h3>✅ 4. Database Update with Migrations</h3>
<pre> For PropertyManager.API.Security, you must update the database with the migration already created in the project: <code>Update-Database</code></pre>
<h3>✅ 5. Restore dependencies</h3>
<pre><code>dotnet restore</code></pre>
<h3>✅ 6. Configure the solution</h3>
<pre><code>You must instruct the solution to run multiple projects simultaneously PropertyManager.API, PropertyManager.API.Gateway, PropertyManager.API.Security, PropertyManager.API.Trace</code></pre>
<h3>✅ 7. Build the solution</h3>
<pre><code>dotnet build</code></pre>
<h3>✅ 8. Run the application</h3>
<p>The API will run on <code>https://localhost:7009/swagger/index.html</code> and <code>https://localhost:7167/swagger/index.html</code> and <code>http://localhost:5033/swagger/index.html</code> and <code>http://localhost:5033/swagger/index.html</code>.</p>
<h3>✅ 9. Postman Collection for Testing</h3>
<pre><code>You can download and import the ready-to-use Postman collection from the following link:
</p>
<p>
<a href="https://github.com/aaraujoco/senior-dotnet-tech-test/tree/main/ConfigFiles/RealEstateAPIGategay.postman_collection.json" target="_blank">
👉 Click here to download the Postman Collection (TECHNICAL_TEST_Collection.json)
</a>
</p></code></pre>

<h3>🛠 Notes</h3>
<ul>
  <li>Ensure SQL Server is running.</li>
  <li>Use Visual Studio 2022 or higher.</li> 
</ul>


