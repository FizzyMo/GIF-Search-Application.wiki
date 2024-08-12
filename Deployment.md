<h2 align="center">Deployment</h2>

### Overview
Deployment of the GIF Search Application is handled through Vercel, a platform that provides seamless integration with GitHub for automatic deployments. This ensures that the application is always up-to-date with the latest changes from the main branch.

###  Vercel Setup
* **Project Setup:** Connected the GitHub repository to Vercel, including setting up the project and configuring environment variables.
* **Environment Variables:** Securely managing environment variables in Vercel to keep sensitive information, such as API keys, out of the codebase.

### Continuous Deployment
* **Process:** Every time a commit is pushed to the main branch, Vercel automatically deploys the latest version of the application. This ensures that the live version of the app is always up-to-date.
* **Preview Deployments:** Vercel also provides preview deployments allowing to test changes in a live environment before they are merged.