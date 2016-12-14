View Audit:

Alva had asked me to audit all of the application views to identify which have application logic within them. This needs to be incrementally refactored out to cleanse our views of any business logic.

Please don't interpret my intensive interrogation of this as any personal attacks on anybody. This is meant to just be a newcomers objective scrutiny of this after a fairly thorough audit of the code architecture. I also know that this isn't going to be a one-time overhaul. This is more about taking the wheel of the ship and slightly turning it towards a new bearing which is:

1. We should only have one view in our Django app that renders HTML, which is: `url('$^', 'views.index')` or some such thing. That should then render a Polymer / Angular / React app of some sort. I propose Polymer since it's built strictly on the web platform and doesn't require us to adopt any other paradigms.
2. The REST API should then be the "canonical source of truth" for the entire app, and it should itself be a wrapper around various middleware packages that we implement (auth, access, CRUD, etc)
3. Any resources I suggest moving or consolidating should of course have proper 301 redirects so as not to break any existing applications.


User Functions via "theme" module
------
- **UserProfileView** contains ACL logic and direct Model access
- **comment** and **rating** both contain ACL, caching, AJAX detection, validation logic, and model access through Django forms
- **signup** - model access through Django forms. verification logic, string literals
- **update_user_profile** - transactional logic, direct model access, string literals, validation
- **send_verification_email_for_email_update** - this looks fairly OK but should still be part of a middleware fired by a REST API call from the UI.
- **email_verify** - authentication logic, direct model access
- **deactivate_user** - this looks OK but should be part of the REST API.
- **delete_irods_account** - validation logic, shell command execution, direct model access
- **create_irods_account** - validation logic, shell command execution, direct model access

Views in hs_core/__init__.py
------
We likely want to start moving things out of __init__.py to properly named *.py files, but this is a secondary concern.
- **verify** - Direct model access, verification, authentication


Search
----
This may actually be another good candidate for early refactoring. What these views currently do are take data from a Django form and then use the Haystack functions to search the data and then return it as data to the `render_to_response` functions. This can easily be refactored to an AJAX call via the REST API that returns JSON to a renderer in the UI layer.

Sitemap
------
This is an exception, where it's preferable where the data in this view is rendered from the server and displayed without AJAX so crawlers have an easier time to get to it. Leave as is BUT:
- Generate sitemap.xml for direct submission to Google: https://en.wikipedia.org/wiki/Sitemaps

Collaboration / Groups
------
These aren't highly problematic but are still marked for refactor.

**CollaborateView** - Direct model access and light ACL
**MyGroupsView** - Direct model access and light ACL
**GroupView** - Direct model access, ACL (contains TODO, so incomplete ACL as well


Resource Map, Metadata Terms, Metrics, Time Series / SQLite, iRODS, Docker Processes
-----
I don't like seeing stuff like `visitors = hs_tracking.Visitor.objects.all()` in the views, but these are all fairly compartmentalized so we can keep them as is. Keeping a consistent URL scheme under /hsapi would be better. That way we can avoid things like `rest_download`, which calls `download`, etc.

Are we even still using the reporting module in light of the ELK stack?


API Views
----
Finally, anything that falls under /hsapi is not considered part of this audit, and will be addressed separately.

---------

What follows below are third party resources we may/may not be able to jettison if we have a compartmentalized UI layer.

inplaceeditform, autocomplete
-----
These are nice Django packages but can be replaced with a Polymer/React/Angular component on the FE

Mezzanine
------
This is one of the more unruly bits of this app to me. I don't see what value mezzanine brings us since nobody is editing the copy often enough to warrant its use as a CMS. Does it give us internationalization/localization? Do we use any parts of it that necessitate its existence?

Admin
----
I would love to move back to the standard Django Admin form and build out advanced functionality there by extending admin classes, and move away from Mezzanine entirely.