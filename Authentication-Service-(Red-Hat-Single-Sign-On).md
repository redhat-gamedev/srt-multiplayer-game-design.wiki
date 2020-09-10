# Authentication Service (Red Hat Single Sign-On)
Red Hat Single Sign-On (RHSSO) is the productized version of the upstream
Keycloak project. It provides a rich authentication feature-set that we can
use for both authenticating players as well as inter-service authentication.

## Installation on OpenShift
RHSSO can be installed on OpenShift using an operator and following [these
instructions](https://access.redhat.com/documentation/en-us/red_hat_single_sign-on/7.4/html/server_installation_and_configuration_guide/operator).

We will have a realm for users, tied into GitHub authentication, and possibly
another / other realm(s) for services.

RHSSO requires a relational database to store its state. The default
configuration for the operator is to deploy a PostgreSQL instance. In
practice we would use an enterprise-supported solution (perhaps CrunchyDB) as
opposed to the best-effort RDB support provided by Red Hat.