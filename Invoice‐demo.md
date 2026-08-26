# Invoice Application Milestones

## Completed Milestones

- [x] Install Flutter.
- [x] Install Android Studio.
- [x] Configure the Android SDK.
- [x] Accept Android SDK licenses.
- [x] Create and run a Pixel 7 Android emulator.
- [x] Create the Flutter project.
- [x] Run the Flutter application on the Android emulator.
- [x] Create the Spring Boot application.
- [x] Run Spring Boot inside WSL.
- [x] Connect Spring Boot to PostgreSQL.
- [x] Configure Spring Boot on port `8080`.
- [x] Configure Spring Boot for WSL networking.
- [x] Add the following backend network configuration:

```properties
server.port=8080
server.address=0.0.0.0

Features Still To Implement
Authentication
 Create a Flutter login screen.
 Remove hard-coded Flutter credentials.
 Store credentials securely.
 Replace Basic Authentication with JWT or OAuth2.
 Add logout functionality.
 Add user roles and permissions.
 Add session expiration handling.
Invoice Lifecycle
 Add invoice details screen.
 Add invoice editing.
 Add invoice deletion.
 Add invoice status changes.
 Add draft status.
 Add submitted status.
 Add approved status.
 Add rejected status.
 Add paid status.
 Add invoice approval workflow.
 Add invoice rejection reasons.
 Add invoice payment tracking.

Invoice Information
 Add supplier details.
 Add customer address.
 Add customer contact information.
 Add invoice date.
 Add due date.
 Add payment terms.
 Add tax details.
 Add discount details.
 Add invoice line items.
 Add subtotal calculation.
 Add tax calculation.
 Add total calculation.
 Add invoice notes.
 Add invoice attachments.
Invoice Search and Filtering
 Add invoice search.
 Filter by customer.
 Filter by status.
 Filter by date.
 Filter by currency.
 Sort by invoice number.
 Sort by amount.
 Sort by date.
 Add pagination.
XML Integration
 Upload XML invoices.
 Parse XML files.
 Validate XML structure.
 Display XML validation errors.
 Store original XML files.
 Map XML fields to invoice fields.
 Support standardized e-invoice formats.
 Add XML processing logs.
SFTP Integration
 Configure SFTP connections.
 Store SFTP connection settings securely.
 Upload files through SFTP.
 Download files through SFTP.
 Validate transferred files.
 Add SFTP transfer history.
 Add retry handling.
 Add SFTP error logs.
REST API Integration
 Configure external API endpoints.
 Add API authentication settings.
 Configure request headers.
 Configure webhooks.
 Process webhook events.
 Add request logging.
 Add response logging.
 Add API retry handling.
 Add API timeout handling.
 Add integration error reporting.
ERP Integration
 Design ERP integration interfaces.
 Add Sage integration support.
 Add NetSuite integration support.
 Add SAP integration support.
 Synchronize customers.
 Synchronize suppliers.
 Synchronize invoices.
 Synchronize payment statuses.
 Add ERP synchronization logs.
SSO Integration
 Support SAML.
 Support OpenID Connect.
 Support OAuth2.
 Configure identity providers.
 Implement login redirects.
 Implement callback handling.
 Implement secure logout.
 Add SSO error handling.
 Add identity-provider configuration.
Client and Project Management
 Add client management.
 Add project management.
 Add project members.
 Add project status.
 Add delivery milestones.
 Add milestone dates.
 Add milestone ownership.
 Add stakeholder notes.
 Add project activity history.
UAT and Change Management
 Add UAT test cases.
 Track UAT progress.
 Record UAT results.
 Track defects.
 Track workflow changes.
 Add training tasks.
 Add training completion status.
 Add client sign-off.
 Add change-management notes.
Integration Troubleshooting
 Add integration health status.
 Add application logs.
 Add request and response logs.
 Add server response inspection.
 Add data-flow error reporting.
 Add failed integration records.
 Add retry controls.
 Add escalation status.
 Add diagnostic information.
Database and Production Readiness
 Add Flyway or Liquibase migrations.
 Replace ddl-auto=update.
 Add development configuration.
 Add test configuration.
 Add production configuration.
 Move database credentials to environment variables.
 Secure all application secrets.
 Add database indexes.
 Add database backup strategy.
 Add production logging.
 Add health checks.
 Add monitoring.
 Add API documentation.
 Add CI/CD pipeline.
 Add deployment configuration.
