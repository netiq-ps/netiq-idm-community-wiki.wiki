# AzureAD

## Authentication

### Client credentials

When using [Microsoft Graph to manage Azure AD](https://docs.microsoft.com/en-us/graph/api/resources/azure-ad-overview?view=graph-rest-1.0) in a custom [NetIQ Identity Manager REST driver](https://www.netiq.com/documentation/identity-manager-48-drivers/generic_rest/data/driver-for-rest.html) use these settings to authenticate with client credentials:

- Authentication Method: `OAuth2.0`
  - OAuth2.0 Token Management: `Generate Bearer Token`
    - Access Token URL: `https://login.microsoftonline.com/{domain}/oauth2/v2.0/token`
    - Authorization Query Options
      - `grant_type`: `client_credentials`
      - `scope`: `https://graph.microsoft.com/.default`
      - `client_id`: `{id}`
    - Secret Authorization Query Options
      - `client_secret`: `{secret}`
    - Authorization Header Fields
      - `Content-Type`: `application/x-www-form-urlencoded`
- Truststore file: `/opt/netiq/common/jre/lib/security/cacerts`
- Base URL for REST Resources: `https://graph.microsoft.com/v1.0/directory`

Replace `{domain}`, `{id}`, and `{secret}` with the values specific to your tenant.

### Certificate credentials

Applications can use a [JSON Web Token (JWT) assertion signed with a certificate](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-certificate-credentials) that the application owns for authentication. The resulting access token request looks like [this](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow#second-case-access-token-request-with-a-certificate).

**TBD:** Subscriber configuration.

## Migration to Microsoft Graph

Microsoft has announced to retire the [Azure Active Directory (Azure AD) Graph](https://docs.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview) API. With version 5.1.5, the Azure AD driver has therefore switched to using the Microsoft Graph API. As a number of property names have changed, you need to update your schema mapping. These changes are documented in [Property differences between Azure AD Graph and Microsoft Graph](https://docs.microsoft.com/en-us/graph/migrate-azure-ad-graph-property-differences). Using unknown property names do cause the driver to fail on startup.

## Resource types

### Administrative Units

See <https://docs.microsoft.com/en-us/graph/api/resources/administrativeunit?view=graph-rest-1.0>.
