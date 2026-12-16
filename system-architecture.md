# System Architecture

## High-level design
Hostel Kenya is built as a Django web application. Django handles HTTP requests, application logic, authentication, persistence and server-rendered pages. The project may also include JavaScript assets for interactive browser features.

## Main logical areas
- **Accounts and authentication:** user identity, login and role-based access.
- **Institutions / student context:** institution-related information where configured.
- **Hostel listings:** hostel details, photos, amenities, rules and descriptions.
- **Landlord onboarding:** landlord registration, administrator communication and approval.
- **Bookings:** booking-related workflows implemented by the project.
- **Payments:** payment workflow and transaction records, subject to gateway configuration.
- **Messaging:** user-to-user and group communication; Matrix is used as the intended messaging infrastructure.
- **Administration and dashboards:** management views for platform operators and users.

## Request flow
1. A user interacts with a page in the browser.
2. The browser sends a request to a Django URL.
3. The corresponding view validates permissions and input.
4. Application services and models perform business operations.
5. Django returns a rendered page or structured response.

## Messaging architecture
The messaging implementation is designed to integrate Django with a self-hosted Matrix Synapse server. Django manages application-level access and room association, while Matrix provides room synchronization and encrypted messaging capabilities through a browser Matrix client.

The configured encryption design uses the Matrix Megolm room encryption algorithm (`m.megolm.v1.aes-sha2`). Do not describe messaging as fully end-to-end encrypted until key upload, device verification/trust, message sending, cross-account decryption and persistence have all been successfully tested.

## Deployment view
A production deployment should separate:
- Django application service
- Persistent relational database
- Static and uploaded media storage
- Matrix Synapse service and its database, if Matrix is enabled
- Reverse proxy and HTTPS termination
- Background workers, if required by enabled features

Actual services and deployment topology must match the deployment configuration.
