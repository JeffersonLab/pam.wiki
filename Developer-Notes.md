# App Overview
This is a companion app to Red Hat Identity Manager and Keycloak that provides extra functionality.  In particular:

**1. Syncs account directory info to an Oracle relational database**    
For apps that prefer to access data via SQL.

**2. Puts some "Audit" in Identity, Policy, and Audit (IPA)**   
Red Hat Identity Manager (IdM) is based on FreeIPA, which stands for Identity, Policy, and Audit.  However, the Audit piece is mostly missing.  For our use-case we need a history of group membership changes.  This app accomplishes this task via the sync of account directory info to the Oracle database.  See: [Where is the "Audit" in IPA?](https://lists.fedorahosted.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/O33I6CNRWDITNHT6TZCWR3Q4543IAQTU/)   

**3. Adds an alternative password reset option via a brokered identity**   
As an alternative to an out-of-band communication of a one-time-password to users in need of password reset, this app provides the option for admins to temporarily allow users to reset their password after authenticating with a brokered identity.  An admin must enable this action and it expires quickly.  This avoids communication of one-time password, plus avoids complications with Keycloak web login needing to prompt for a password change.

**4. Creates a simplified profile and directory interface for users**   
Both Keycloak and IdM provide web interfaces for users to view their own profile and IdM at least provides a directory search.  Both interfaces are effectively disabled for users at our site (inaccessible / no proxy) due to complexity of interfaces and unfamiliarity with our users.  We want to provide a custom experience that matches our other "smoothness" apps and is simple.   Provide an easy way to check password expiration.

**5. Adds a simplified password change**         
Provides a one stop shop instead of pointing users to IdM web interface for this.

**6. Provides a JSON REST directory lookup web service for other apps to use**   
Many apps such as the logbooks client JELI app provide auto-complete user inputs   

**7. Provide a simplified interface for group membership admins**   
It's often useful to give a team leader or division admin of multiple teams permission to manage team membership in cases when it changes frequently without making them full admin in IdM.   Creating limited permissions in IdM interface for this does work, but the interface is overwhelming for someone simply wanting to manage group memberships for their own groups.

# Roles vs Groups
This app ties together Red Hat Identity Manager (IdM), Keycloak, and an Oracle Database to provide account management, authentication, and authorization for personnel at a facility for both UNIX hosts and web applications.    We put users into groups, which can be shared in IdM, UNIX hosts, Keycloak, and Oracle.  Traditionally a Group is a collection of Users while a Role is a collection of permissions. UNIX only explicitly has groups, so a group is generally 1-to-1 with an implied role (permission) in UNIX.  In web apps a user inherits roles/permissions based on group membership plus the environment context (the particular app).  For example a particular group may grant you file system permissions on UNIX and a particular data editing functionality in a web app.  Both roles and groups can be nested/hierarchical providing great flexibility, but also theoretically containing recursive infinite loops and further complicating the topic.

# Red Hat Identity Manager Dependency
Ideally we can use Docker to run all service dependencies, but this is tricky with IdM because it isn't very portable.  It is made up of a collection of services and is currently designed to run all services on a single host with systemd, which doesn't translate particularly well to the 1 service per container model.  See:  https://github.com/freeipa/freeipa-container/issues/578.   We run just the 389 directory service in a container by itself as an alternative, but with limited functionality.