# Travlr Getaways – CS 465 Full Stack Development

**Brittany Kanupp**  
Southern New Hampshire University

## Project Overview

Travlr Getaways is a full stack travel booking application built using the MEAN stack (MongoDB, Express, Angular, and Node.js). The customer-facing website allows travelers to browse and filter travel packages, create accounts, reserve trips, and view their itineraries. The administrative single-page application (SPA) allows authorized staff to manage trips, pricing, and customer information. Both interfaces communicate with a shared backend and MongoDB database.

## Architecture

In this project, I worked with two different approaches to frontend development. The customer-facing website uses Express, HTML, CSS, JavaScript, and Handlebars templates. Express handles incoming requests and renders HTML on the server using trip information retrieved through the API. Client-side JavaScript adds interactivity, such as handling account sign-in and reservations. This approach works well for a public website that displays travel information and uses traditional page navigation.

The administrative side uses Angular to create a single-page application. Unlike the traditional Express website, Angular can navigate between views, update trip cards, and display changes without reloading the entire page. Angular components, services, routing, and forms make the administrative interface easier to organize and maintain. Both approaches provide a user interface, but the Express application relies primarily on server-side rendering, while Angular handles much of the rendering and interaction in the browser.

MongoDB was used for the backend because it is a NoSQL database that stores information in flexible, document-based collections. Its document structure fits the application's trip, user, and reservation records and works naturally with JavaScript and JSON-based APIs. Mongoose provides schemas, validation, and a consistent way to retrieve and update records. This combination reduces the need to translate information between different data formats while allowing the application to accommodate future changes.

## Functionality

JSON and JavaScript are related, but they serve different purposes. JavaScript is a programming language used to implement application logic, while JSON is a text-based data format used to represent and exchange information. JSON does not contain executable functions or application logic. In Travlr Getaways, the Express REST API returns trip records as JSON, and the Angular frontend uses that information to display travel packages. When an administrator creates or updates a trip, the frontend sends JSON back to the API, where the data is validated and saved to MongoDB.

Throughout the project, the code was refactored to improve functionality and maintainability. One example was moving away from static HTML trip listings and using Handlebars templates to dynamically display trip data. Another was replacing reads from a local JSON file with a REST API connected to MongoDB. On the administrative side, the trip card and trip form were separated into reusable Angular components, and HTTP requests were centralized in the trip data service. Authentication and authorization checks were also centralized in middleware rather than repeating security logic in every protected endpoint.

Reusable UI components reduce duplicate code, improve consistency across the application, and make maintenance easier. For example, the same trip card can display different travel packages by receiving different data, and the shared trip form supports both creating and editing trips. Changes to these components can be made in one location instead of modifying every individual screen.

## Testing

RESTful APIs use HTTP methods and endpoints to communicate between the frontend and backend. An endpoint is a specific URL that provides access to a resource or operation. In Travlr Getaways, `GET /api/trips` retrieves the trip collection, `POST /api/trips` creates a trip, `PUT /api/trips/:tripCode` updates a specific trip, and `DELETE /api/trips/:tripCode` removes a trip. Each method requires different tests to ensure that the server returns the expected status code, response data, and database changes.

Security adds another layer to testing because successful requests alone do not prove that an application is secure. The final application uses salted and hashed passwords, JSON Web Tokens (JWTs), and role-based authorization. Public trip information can be retrieved without authentication, while administrative write requests require a valid administrator token. Customer reservations require authentication and are restricted to the signed-in customer.

The final integration test checked the application against a running MongoDB database. It verified successful trip creation and updates, persistence through subsequent GET requests, account registration, authentication, reservations, and customer management. It also checked that unauthenticated administrative requests returned HTTP 401, customer attempts to create trips returned HTTP 403, invalid credentials and tampered tokens were rejected, and deleted trips returned HTTP 404. The Angular build and backend integration tests passed. Manual browser testing remains useful for checking form validation, navigation, and the user experience.

## Reflection

This course helped me develop a stronger understanding of how the different parts of a full stack application work together. Instead of focusing only on what the user sees, I learned to consider how frontend interactions, server-side logic, APIs, databases, and security all contribute to the functionality of an application. Working on Travlr Getaways helped me understand why organized project structures and separation of responsibilities are important, especially as an application becomes more complex.

I developed skills in JavaScript, Express, Node.js, Angular, RESTful API development, MongoDB, Mongoose, and authentication. I also gained experience working with reusable UI components, debugging application issues, testing API endpoints, and documenting software architecture. These skills support my professional goal of becoming a well-rounded software developer and make me a more marketable candidate by allowing me to demonstrate experience with both frontend and backend development. Moving forward, I would like to continue improving my skills in application security, automated testing, and deploying full stack applications.

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript, Handlebars, Angular, TypeScript, Bootstrap
- **Backend:** Node.js, Express, REST APIs
- **Database:** MongoDB and Mongoose
- **Security:** JWT authentication, password hashing, role-based authorization

## Running the Application

Requirements: Node.js 22.12 or later in the 22.x series, or Node.js 24.x; npm; and a running MongoDB Community Server.

From the directory containing `app.js` and `package.json`, open Windows Command Prompt and run the following. Replace the example administrator password with your own password of at least 10 characters. Do not commit actual credentials to GitHub.

```bat
npm ci
npm run seed
set "ADMIN_EMAIL=admin@travlr.test"
set "ADMIN_PASSWORD=ChooseYourOwnStrongPassword!"
npm run create-admin
npm --prefix app_admin ci
npm --prefix app_admin run build
npm start
```

| Application | Local URL |
| --- | --- |
| Public website | http://127.0.0.1:3000/ |
| Travel catalog | http://127.0.0.1:3000/travel |
| Customer account | http://127.0.0.1:3000/account |
| Administrator SPA | http://127.0.0.1:3000/admin/ |

For a non-default MongoDB connection, configure the `MONGODB_URI` environment variable before starting the application. Run the integration test from a second command prompt with the configured administrator credentials:

```bat
node tests/integration.js
```

Use a separate test database to avoid adding test accounts and reservations to your regular database. The included `TEST_RESULTS.txt` records a successful integration test. This application is a local coursework prototype and is not a deployed live booking or payment processing service.
