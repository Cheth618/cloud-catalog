

\# Enterprise Cloud Service Catalog



\## Project Overview



Enterprise Cloud Service Catalog is a Node.js web application developed using the Express framework. It provides a simple web interface to explore cloud services and access system health information through REST API endpoints.



\## Developer Information



\- \*\*Name:\*\* Chethan N.

\- \*\*Roll Number:\*\* 2648018



\## Technologies Used



\- Node.js

\- Express.js

\- HTML5

\- CSS3

\- JavaScript

\- GitHub

\- Vercel



\## Features



\- Cloud Service Catalog homepage.

\- REST API for cloud services.

\- System health status API.

\- Responsive HTML interface.

\- Dynamic port configuration.

\- Cloud deployment using Vercel.



\## API Endpoints



| Method | Endpoint | Description |

|---|---|---|

| GET | `/api/services` | Returns cloud service details in JSON format. |

| GET | `/api/status` | Returns system health information. |



\## Port Configuration: Local vs Production





Locally, the application uses port 8080 as its default port through process.env.PORT || 8080. This allows developers to access the application at http://localhost:8080 during development and testing. If another local port is provided through the PORT environment variable, the application uses that value instead. When deployed on Vercel, the platform manages the production environment and provides the appropriate port through its hosting infrastructure. The application reads the supplied value using process.env.PORT rather than forcing port 8080. This keeps the application compatible with Vercel. Therefore, 8080 is a local fallback, while Vercel handles production networking, incoming requests, and routing automatically and correctly.





\## Live Deployment



\*\*Vercel URL:\*\* https://cloud-catalog-sigma.vercel.app/



\## GitHub Repository



\*\*Repository:\*\* https://github.com/Cheth618/cloud-catalog



