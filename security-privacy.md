# Security and Privacy

## Security boundaries

- Authentication and sessions are isolated in `/auth`.
- Provider secrets use a dedicated secret-management abstraction.
- Client applications never receive provider API secrets.
- Third-party account credentials are not persisted as ordinary domain fields.
- Playback tokens are short-lived and scoped.
- Receiver control requires authenticated leases and authorization checks.
- Admin and provider operations are audited.

## Privacy

Recommendation events are personal data. The implementation must support:

- clear privacy notice
- data minimization
- retention controls
- export/delete mechanisms where legally required
- consent/controls for personalized recommendations where required
- protection against exposing a user's detailed history to other users

## Multi-tenancy

If organizations/broadcasters/providers get operational workspaces, tenancy must be enforced server-side. User-facing discovery can be global without weakening tenant isolation for business data.

## Abuse

Controls must address:

- stream abuse and scraping
- receiver monopolization
- automated account creation
- fraudulent entitlements
- unauthorized provider integration attempts
- malicious metadata injection
- moderation/reporting abuse
