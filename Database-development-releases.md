## Trainingland database development/releases
This document outlines the proposed “management” of the trainingland database, in terms of development and releases.

Development and testing should be done on the development server (for now 178.79.143.102). 


### Releases
“Releases” of the development database should happen at regular intervals, but needs also to be aligned with e.g. DHIS releases:
- every month
- 1 week after new DHIS releases (to give time for testing)

In addition, it might be necessary to make additional releases for academies etc, but with some planning ahead it should be possible to avoid that as far as possible.


### Procedure for database “release”
Management of user roles, groups and sharing is critical, since the database relies on use of “sharing”. There will be a list of different user accounts givin access to specific “views” of the database, and this needs to be verified with new releases. For academies, we also needs to make sure there is an administrator account available so that organisers have full access.

The public trainingland should not be upgraded (DHIS) unless the development database has first been upgraded and tested.
