# Configuration

## Environment configuration
The project may use a `.env` file or deployment environment variables. The exact variable names must be taken from the project's settings and service configuration.

Common configuration categories include:
- Django secret key and debug mode
- Allowed hosts and CSRF trusted origins
- Database connection
- Static and media file paths
- Email service settings
- Matrix homeserver URL, server name and service credentials
- M-Pesa/Daraja credentials and callback configuration

## Local development
Use development-only credentials and keep `DEBUG` enabled only in a local environment.

## Production
- Set `DEBUG=False`.
- Use a strong secret key supplied securely.
- Configure allowed hosts and HTTPS.
- Use production database credentials.
- Configure secure cookies and trusted origins.
- Restrict access to internal services.
- Configure backups, monitoring and log retention.

## Git ignore
Ensure local secrets and generated files are excluded from Git. A typical `.gitignore` should exclude `.env`, virtual environments, `__pycache__`, `.pyc` files, `node_modules`, local database files and generated user uploads where appropriate. Review the project's actual deployment needs before excluding media or static assets.
