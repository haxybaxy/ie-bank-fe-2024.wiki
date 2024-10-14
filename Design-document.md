## Introduction 
The management of IE Bank Corporation has requested the IT team to enhance the bank account management system to add more functionality, enhance the developer experience and the resilience of the system. The project was built by the team in previous sprints, and now the team is has to ensure that the system is compliant with the latest banking requirements and that the system is able to handle the expected work.

The upgrade is being developed because the previous system:
* Does not handle the country of the customer.
* Has too little tests and does not test all HTTP methods.
* Does not have any code protection practices implemented.
* Does not deploy automatically.
* Does not deploy to multiple testing environments before deploying to production.

The key features that need implementing are:
* Adding a home page with links to the other pages.
* Adding a new field for bank account data, enabling users to submit the account country when creating a new account.
* Adding more functional tests to all HTTP methods in the backend, and adjusting the existing unit tests to fit the new requirements.
* Adding branch protection to all the repositories to prevent direct pushes to the main branch.
* Deploying to multiple development and user-acceptance testing environments before deploying to production.

This software project will implement all the key features mentioned above, which will add extra functionality to the system, enhance the developer experience and improve the resilience of the system. The application will be developed using Vue.js for the frontend and Flask (Python) for the backend, with a PostgreSQL database, and it will be deployed to multiple environments using Azure before being deployed to production.

## Assumptions and Constraints
### Assumptions
The development of the project depends on the key assumption that the existing infrastructure at IE Bank Corp. will remain stable and accessible, allowing for the continuation of previous work. If the existing code contained errors or was poorly written,the progress of this project would be significantly impacted and the project's outcomes would be developed slower.

The team also assumes that the packages used in the development of the project are compatible with each other, and that there will be no major issues with the dependencies, and that all third-party libraries are up to date, and still supported.

It is also assumed that there are enough developers available to work on the project, who are proficient in the technologies used in the development of the project, and that the developers are able to work for the entire duration of the project.

An important assumption is that the bank has the necessary resources to maintain the azure subscription, and that the bank is willing to pay for the resources used in the development of the project.

### Constraints
The main constraints of the account management system are:
* The front-end of the web application is built using Vue.js (a JavaScript framework), and the back-end uses Flask (a Python framework). The test database is SQLite, but the production database is PostgreSQL.
* Git has to be used as a version control system, and GitHub has to be used to store the code. Github actions need to beused to deploy the project to the development and UAT environments.
* The hardware to be used in the development and UAT environments is:     
  * Azure PostgreSQL Flexible server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max iops)
  * Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)
* The project has to be very budget friendly, and not cost the bank a lot of money.
* The provided budget may affect the amount of work that the infrastructure can handle
* The project has to be completed by the 14th of October 2024.
* The system must comply with banking industry regulations and security standards, including data privacy laws such as GDPR for the storage and handling of customer information.

## General System Description
### System Context
The IE Bank Account Management System allows users to manage their bank accounts through a web interface, using the MVC (Model-View-Controller) architecture. It consists of a frontend (IE Bank Website - Azure App Service), a backend (IE Bank API - Azure App Service), and a database for storing account information (IE Bank Database - Azure Database for PostgreSQL).

* The IE Bank Website is the user-facing part of the systemm or the view, which allows users to access and interact with the web application.
* The backend is the controller, which handles all the requests made by the front end, when the user does an action which preforms an HTTP request, the backend will respond by calling the API (Application Programming Interface) and performing the correct operation on the database.
* The database is the model, which stores the data for the system and the structure of the data, and is updated by the backend to perform the correct operations on the data.

The model, view and controller are all connected to each other, and they work together to make the web application work. When an action is done through teh view, the controller updates the model to reflect the new changes, and updates the view to reflect these new changes.

### Infrastructure Architecture Design

![New Project(1)](https://github.com/user-attachments/assets/23c401e2-e933-4b4b-83e1-0be54e83b5d2)

### Environments Design
The application will be deployed to two environments: development, and UAT (user acceptance testing). The application is deployed to the development environment everytime code is pushed on any branch, where we build the project first, and then run tests to ensure that the code is working as expected. The project is deployed to the UAT environment when a pull request is made to merge into main, where we also build the project and run tests to ensure that the code is working as expected. The UAT environment is used for end-user testing to ensure that the application meets the requirements before it's deployed to production.

The entire application is built when it is deployed to any environment, so every environment has its own deployment of the frontend, backend, and database.  The frontend is deployed to an Azure App Service, the backend is deployed to an Azure App Service, and the database is deployed to an Azure Database for PostgreSQL. These resource also deploy with a Linux plan, which is a virtual machine that runs the operating system and the application. Linux is used because it is more compatible with the technologies used in the development of the project, and is cheaper than the alternatives. These deployments run on different azure resource groups, so they are isolated from each other.

The deployment process for both the development and UAT environments is automated through GitHub Actions. These actions employ workflows, where each workflow consists of one or more jobs, and each job is composed of one or more steps that are executed sequentially. The execution of these jobs is performed by runners, which are dedicated machines designed to carry out GitHub Actions workflows. These runners are activated when a workflow is triggered, executing the defined steps rather than the application code itself.

### Release Strategy

The release strategy for the project is to deploy to the development environment first, and then to the UAT environment. The development environment is deployed everytime code is pushed to any branch, and the UAT environment is deployed everytime a pull request is made to merge into main. The UAT environment is used for end-user testing to ensure that the application meets the requirements before it's deployed to production.

## Functional Requirements

1. **Home Page**
    - The home page should have links to the other pages.

2. **Create Account**
   - Users can open the web app and click on the "Create Account" button.
   - Users must enter the following account details:
     a) Name
     b) Currency
     c) Country (newly added)

3. **Retrieve All Accounts**
   - Frontend can retrieve a list of all accounts.
   - The list should include account details such as account number, status, country, etc.

4. **Retrieve Account by ID**
   - Users can retrieve the details of a specific account using the account number.

5. **Check Currency Support**
   - Users can view which currencies each account supports (e.g., Euro, USD) on the webpage.

6. **Account Balance Inquiry**
   - Users can check the current balance of an account.

7. **Check Account Status**
   - Users can view the current status (active/inactive) of an account on the webpage.

8. **Change Account Name**
    - Users can update the name of an existing account.

9. **Delete Account**
    - Users can delete an existing account by its unique ID.

10. **Outputs for frontend**
    - Newly created accounts should immediately appear on the webpage.
    - Account edits should be reflected on the webpage in real-time.

11. **Outputs for backend**
    - When a GET method is sent to the API (e.g., via Postman), it should respond with a JSON file listing all accounts and their details.

12. **Outputs for database**
    - The database should be able to store the account details, and the details should be able to be retrieved. 

13. **Unit testing on backend**
    - The backend functions should be tested independently using pytest.

14. **Functional testing on backend**
    - The API routes should be tested to ensure that they are working as expected using pytest.

15. **Automated building and testing for backend runs before deployment**
    - The backend should be tested everytime it is built before we deploy to any environment, if the tests fail we should not deploy to the environment.

16. **Automated building for frontend runs before deployment**
    - The frontend should be tested to ensure it build properly and that there are no errors, if not built properly we should not deploy to the environment.

17. **Automated provisioning of resources in Azure**
    - The resources in Azure should be provisioned automatically when the project is deployed using the infrastructure as code (IaC) files inside the infrastructure repository.

18. **Automatic Deployment to Development Environment**
    - The development environment should be deployed automatically when code is pushed to any branch.

19. **Automatic Deployment to UAT Environment**
    - The UAT environment should be deployed automatically when a pull request is made to merge into main.

20. **Branch protection**
    - The main branch should have a branch protection rule that requires a pull request to merge into main.

## Non-functional Requirements
### Security
- Configure Azure App Service to enforce HTTPS and use SSL certificates, disabling insecure HTTP connections for all communication with the frontend and backend.
- Implement Azure Database for PostgreSQL firewall rules to restrict access to specific IP addresses, enhancing network security.
- Set up Azure Active Directory integration with Azure Database for PostgreSQL to manage user authentication and authorization, ensuring only authorized personnel can access and modify the database.
- Utilize Azure Environment Variables to securely store and manage sensitive data such as database connection strings, API keys, and other credentials used by the Azure App Service.
- Enable Azure App Service's built-in security features, including Web Application Firewall (WAF) and Azure AD authentication, to protect against common web vulnerabilities and ensure secure access to the application.
### Availability and Reliability
- Azure Application Insights should be implemented for continuous monitoring of Azure App Services (frontend and backend) and Azure Database for PostgreSQL to detect any issues with building, deployment, or runtime processes.
- Azure Monitor alerts should be configured to notify the support team if any issues occur with GitHub Actions, Azure App Services, or Azure Database for PostgreSQL.
- Azure App Services should be configured with auto-scaling rules to ensure quick response times and efficient handling of traffic spikes.
- Azure Database for PostgreSQL should be set up with read replicas to minimize failures and improve performance.
- Azure App Service deployment slots should be utilized for blue-green deployments to minimize downtime during updates.
- Regular load testing should be conducted using Azure Load Testing service to verify the system's ability to handle high loads efficiently, focusing on both Azure App Services and Azure Database for PostgreSQL performance.
- Azure Advisor recommendations should be regularly reviewed and implemented to optimize the performance and reliability of Azure App Services and Azure Database for PostgreSQL.
### Recoverability
- Azure App Services and Azure Database for PostgreSQL should be easily accessible and automatically provisioned using Azure Resource Manager (ARM) templates or Terraform files from the infrastructure repository.
- The backend (Azure App Service) should be capable of being rebuilt in a new App Service Plan if the current one becomes unavailable.
- The frontend (also hosted on Azure App Service) should be able to be redeployed to a new instance if the current one fails.
- The UAT environment's App Services and PostgreSQL database should be able to be reconstructed if the development environment is down.
- The Azure Database for PostgreSQL should have point-in-time restore enabled, allowing for database recovery in case of data corruption or accidental deletion.
- Azure App Service deployment slots should be utilized to enable quick rollbacks if a new deployment causes issues.
- All Azure resources (App Services and PostgreSQL database) must be deployable automatically using GitHub Actions, leveraging Azure CLI or Azure PowerShell commands to ensure quick recovery and minimal manual intervention.
### Business Continuity
- Data Redundancy must be implemented, as a copy of accounts' data (PostgreSQL database) should be stored in multiple datacenters across the region, mainly far away from users, for backup purposes.
- Redundant Systems must be implemented, the application should utilize redundant systems, including load balancers and failover servers, to automatically reroute traffic to functional components if any part of the system fails.
- Disaster Recovery Drills must be conducted, regular disaster recovery drills should be conducted to test the effectiveness of the recovery plan and ensure that personnel are familiar with their roles during a disaster.
- A clear communication plan must be established to inform users of the service status during a disaster, including ongoing issues, expected recovery times, and alternative methods for accessing critical services.
- Service Level Agreements (SLAs) must be established with clear uptime and recovery time objectives to manage customer expectations and reinforce trust with users.

### Cost management
For our Production and UAT environments, we'll be using the following Azure resources:

1. Azure PostgreSQL Flexible server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max iops)
   - Estimated cost: Approximately €25-30 per month per environment
   - We can leverage Azure Reserved Instances for 1-year or 3-year commitments to potentially reduce this cost further.

2. Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)
   - Estimated cost: Approximately €13-15 per month per environment
   - Consider using Azure Dev/Test pricing for non-production environments to reduce costs.

3. Azure Application Insights: 
   - Free for the first 5 GB of data ingested per month
   - Estimated cost for our usage (assuming we stay within the free tier): €0

To optimize costs:

- Implement auto-scaling for the App Service to ensure we're not over-provisioning resources during periods of lower demand.
- Use Azure's cost management features to set up cost alerts and budgeting tools, ensuring we're notified of any unexpected spending spikes.
- Regularly review and optimize data retention periods for logs and metrics to minimize storage costs.
- Consider implementing API request batching or adjusting polling intervals to reduce the number of API calls if we exceed the free tier of Application Insights.
- Explore pricing differences between Azure regions, as selecting a less expensive region could yield further savings.

Estimated Total Cost:
- Per environment (Production or UAT): €38-45 per month
- For both environments: €76-90 per month

These estimates are based on current Azure pricing and may vary. Regular cost reviews and optimizations can help maintain or reduce these costs over time.

### System maintenance and support
To ensure the bank web app operates smoothly, the following system maintenance and support requirements must be implemented:

- Regular software updates: Schedule updates to apply security patches and performance improvements without disrupting user access.
- Monitoring system: Implement a system to track performance metrics, error logs, and system health, enabling quick detection and resolution of issues.
- User support: Provide support through a dedicated help desk or support ticketing system to address customer inquiries and technical problems promptly.
- Documentation: Maintain and regularly update documentation for system architecture, APIs, and user procedures to assist developers and users.
- Disaster recovery plan: Establish a disaster recovery and incident response plan, outlining steps to restore services and maintain data integrity during unexpected outages or failures.


## Software Modelling 
### Data Flow Diagram

![CleanShot 2024-10-14 at 15 54 04@2x](https://github.com/user-attachments/assets/c2beb241-a8ef-480c-b43b-1d12ed1b663e)

### Entity Relationship Diagram
<img width="303" alt="Screen Shot 2024-10-14 at 11 15 40 PM" src="https://github.com/user-attachments/assets/0e4a55e4-ef68-477d-8ef9-50b566f0e6b6">


### Use Case and Sequential Model

![CleanShot 2024-10-14 at 19 46 20@2x](https://github.com/user-attachments/assets/6c32bf4e-4709-46ad-9dfc-f468b962e6c6)

## Software Quality Assurance (SQA) Requirements 
### Test plan

#### Testing Approach

Our testing approach for the IE Bank Account Management System encompasses several layers to ensure comprehensive coverage:

1. Unit Testing: We use pytest to test individual components, particularly the Account model, in isolation.
2. Functional Testing: Automated tests verify the correct operation of API endpoints and their responses.
3. Integration Testing: We test the interaction between different components of the system, such as the API and the database.
4. User Acceptance Testing (UAT): Real users will interact with the system in a production-like environment to validate usability and functionality.

Major testing activities include:
- Developing and maintaining automated test suites
- Continuous integration testing on each code push
- Regular manual testing sessions
- Periodic security and performance testing

We utilize the following testing tools:
- pytest for unit and functional testing
- GitHub Actions for continuous integration and automated test runs
- Bruno for API testing and documentation

#### Tests to be Performed

Our test suite includes the following categories of tests:

1. Unit Tests:
   - test_create_account: Verifies correct Account model instantiation

2. Functional Tests:
   - Basic endpoint tests (root and '/skull')
   - Account management tests (GET, POST, PUT, DELETE operations)
   - Error handling tests (404 and 500 errors)

Detailed explanations of each test:

• Functional testing is implemented through a comprehensive suite of automated tests that ensure key functionalities are working correctly:

  - Basic endpoint tests: Verify that the root ('/') and '/skull' endpoints respond with the expected status codes and content.
  - Account management tests:
    - GET /accounts: Ensures the endpoint returns a 200 status code.
    - POST /accounts: Verifies account creation with valid data returns a 200 status and correct account details.
    - GET /accounts/<id>: Checks that retrieving a specific account works correctly.
    - PUT /accounts/<id>: Tests account update functionality.
    - DELETE /accounts/<id>: Ensures accounts can be deleted and are removed from the list.
  - Error handling tests:
    - Tests for 404 errors on non-existent paths.
    - Verifies 500 errors for operations on non-existent accounts.
    - Checks for 500 errors when creating accounts with missing fields.

• Unit testing is employed to verify the integrity of individual components, particularly the Account model:

  - The test_create_account function ensures that when a new Account is instantiated:
    - All fields (name, currency, country) are correctly initialized.
    - An account_number is generated.
    - The balance starts at zero.
    - The status defaults to "Active".

• User Acceptance Testing (UAT) phase:

  - Will involve real users interacting with the application in an environment mirroring production.
  - Users will execute tasks such as creating accounts and performing transactions.
  - Tests will assess whether the application meets user needs and expectations.
  - Any discrepancies, unexpected behaviors, or missing functionalities will be documented for resolution prior to deployment.
  - This approach validates usability and ensures alignment with user requirements, enhancing user satisfaction upon release.
