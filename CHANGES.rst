1.7.6 (unreleased)
------------------

- Nothing changed yet.


1.7.5 (2026-12-23)
------------------

- pas.plugins.kimug 2.0.1, from the buildout.smartweb pins

    - Support Plone 6.2 / Python >=3.11 only
      [remdub]

    - WEB-4556 : Fix the settings check of the control panel, which reported an
      error when the Keycloak client has a relative redirect URI
      (``/acl_users/oidc/callback``): resolve it against the root URL of the client,
      as Keycloak does. Name the plugin in the logged error.
      [remdub]

    - WEB-4557 : Import the members of every group listed in ``allowed_groups`` with
      ``@@keycloak_users``. Only the first group found in Keycloak was imported.
      [remdub]

- WEB-4554 : plone.observability 2.1.0, from the buildout.smartweb pins, no longer checked
  out from a fork: a ``gc.pause`` span fills the gap a long garbage collection leaves in a
  trace, and Plone pages get their ``viewletmanager`` and ``viewlet`` spans
  [remdub]


1.7.4-quick (2026-12-15)
------------------------

- Plone 6.2.4: security fixes of Plone Security Hotfix 20261215 (CMFPlone, CMFEditions,
  CMFDiffTool, plone.app.standardtiles, plone.tiles, plone.app.portlets, plone.app.event,
  plone.protect, AccessControl). Docker image on plone-base 6.2.4 and zc.buildout 6.1.0
  [thomlamb]

- plone.observability 2.0.1, from the buildout.smartweb pins: request metrics count
  logged-in requests as ``auth="authenticated"`` (they all counted as ``anonymous``)
  [remdub]


1.7.3 (2026-12-09)
------------------

- Drop the plone.observability fork checkout: 2.0.0 is released
  [remdub]


1.7.2 (2026-12-07)
------------------

- imio.directory.policy 2.0.1

    - SUP-58263 : Fix the contact categories field: it gave a plain select with a single value since
      ``collective.z3cform.select2`` 4.0.0, so saving a contact kept only one of its categories.
      Taxonomy fields are edited again in the Plone select2 widget, with several values:
      a ``collective.monkeypatcher`` patch replaces ``collective.z3cform.select2``.
      [boulch]


1.7.1 (2026-12-03)
------------------

- Trace less: check out plone.observability from a fork (as buildout.smartweb) until a
  release names the root request span after the HTTP method alone
  [remdub]


1.7.0 (2026-12-01)
------------------

- imio.directory.core 2.1.0

    - WEB-4542 : Fix the ``contact_type`` catalog metadata: it read a ``contact_type`` attribute that
      contacts do not have, so it was always empty (``metadata_fields=contact_type`` gave ``null``,
      ``@search-filters`` gave no contact type). An indexer now gives the contact ``type``.
      The upgrade step fills it on existing contacts.
      [boulch]

    - WEB-4543 : Add an optional ``smartweb_site_url`` field on entities: the URL of the public
      SmartWeb site of the entity (http or https). Only a Manager changes it (``cmf.ManagePortal``);
      everyone reads it, the REST API included, so that mcp-omnia links its answers to that website.
      [boulch]

- WEB-4533 : Plone 6.2.3 migration. Extend the Plone 6.2.3 pins and the pins and
  sources of buildout.smartweb.
  [boulch]

- WEB-4533 : Add ``make test``: build the production image, boot it with Postgres, Solr and
  memcached, and run smoke tests (``IMIO/gha`` ``plone-image-test-notify`` checks plus
  ``tests/test_directory.py``). CI runs them on pull requests, and ``staging.yml`` on
  each push to ``main``: it tags the image ``:staging`` and deploys it only if they pass,
  so a failing image is never deployed nor promoted to production. Add the Plone 6.2
  migration guide (``docs/plone62-migration.md``)
  [remdub]

- WEB-4533 : Bump packages for PEP 420 native namespaces and drop of ``pkg_resources``.
  More details for each package in the changelog of its own repository (linked below).

    - `collective.autopublishing 2.0.0 <https://github.com/collective/collective.autopublishing/blob/master/CHANGES.md>`__
    - `collective.behavior.talcondition 2.0.0 <https://github.com/collective/collective.behavior.talcondition/blob/master/CHANGES.md>`__
    - `collective.fingerpointing 2.0.0 <https://github.com/collective/collective.fingerpointing/blob/master/CHANGES.rst>`__
    - `collective.messagesviewlet 2.0.0 <https://github.com/collective/collective.messagesviewlet/blob/master/CHANGES.rst>`__
    - `collective.privacy 2.0.0 <https://github.com/collective/collective.privacy/blob/master/CHANGES.rst>`__
    - `collective.schedulefield 2.0.0 <https://github.com/IMIO/collective.schedulefield/blob/master/CHANGES.md>`__
    - `collective.timedevents 2.0.0 <https://github.com/collective/collective.timedevents/blob/master/CHANGES.rst>`__
    - `collective.upgrade 3.0.0 <https://github.com/collective/collective.upgrade/blob/master/CHANGES.rst>`__
    - `imio.directory.core 2.0.0 <https://github.com/IMIO/imio.directory.core/blob/main/CHANGES.rst>`__
    - `imio.directory.policy 2.0.0 <https://github.com/IMIO/imio.directory.policy/blob/main/CHANGES.rst>`__ (its wheel is still old-style: 2.0.1 will fix it)
    - `imio.gdpr 2.0.0 <https://github.com/IMIO/imio.gdpr/blob/master/CHANGES.rst>`__
    - `imio.pyutils 1.3.0 <https://github.com/IMIO/imio.pyutils/blob/master/CHANGES.rst>`__
    - `imio.smartweb.common 2.0.0 <https://github.com/IMIO/imio.smartweb.common/blob/main/CHANGES.rst>`__
    - `imio.smartweb.locales 2.0.0 <https://github.com/IMIO/imio.smartweb.locales/blob/main/CHANGES.rst>`__

  The other packages come with the pins of buildout.smartweb: see its
  `changelog <https://github.com/IMIO/buildout.smartweb/blob/main/CHANGES.rst>`__.
  [boulch, remdub]


1.6.19 (2026-11-12)
-------------------

- WEB-4531 : Plone security fix 20261110
  [remdub, boulch]

- imio.smartweb.common 1.2.65

    - Add ``@vocabulary-translations/<vocabulary_name>`` endpoint.
      It gives the token and the title in fr, nl, de and en of each term of a vocabulary.
      [boulch]

    - WEB-4530 : Load the "JavaScript integration (head)" snippet through
      ``@@get_analytics``, after cookie consent, like the footer one. It was
      rendered in the page head, so trackers pasted there ran before consent.
      [remdub]

- imio.smartweb.common 1.2.64

    - WEB-4507 : Fix the ``started_zope`` startup subscriber: commit the resource
      registry mtime update, which was never saved, so the ``resourceRegistries``
      ETag changes at each instance restart. Close the ZODB connection it opened,
      which stayed idle in transaction on PostgreSQL for the whole process lifetime.
      [remdub]

- imio.directory.core 1.2.31

    - WEB-4520 : Fix HTTP 500 when you click "Categorize with AI" on a new contact.
      [boulch]


1.6.18 (2026-10-27)
-------------------

imio.smartweb.common 1.2.63

    - WEB-4404 : Add a ``lastBan`` ETag component, the time of the site's last
      BAN. A BAN (message, footer, hero banner) now changes the pages ETag, so
      browsers get the new page instead of a 304.
      [remdub]

imio.smartweb.common 1.2.62

    - ODWB : hide the push key in logs (sent url and connection / timeout errors).
      [remdub]

    - WEB-4404 : Send BAN requests to the caching servers after the transaction
      commit. A page requested between the BAN and the commit was cached again
      with the old content (e.g. a message not yet (de)activated).
      [remdub]

    - WEB-4404 : Add a timeout on BAN requests (``BAN_TIMEOUT``, 5 s) so an
      unreachable caching server can't block the save. A failing server is logged
      and the next ones are still banned.
      [remdub]

- imio.directory.core 1.2.30

    - Add ``@search_generation`` endpoint. it gives the generation of the ``@search`` results for one entity.
      The generation changes when the cache of ``@search`` is cleared for this entity.
      imio.smartweb.core can then keep the contacts in its cache and ask for them again
      only when they change. The answer is small and is never cached (``Cache-Control: no-store``).
      [boulch]

    - ``@search`` endpoint : RAM cache of the results for the contacts of one entity
      (``selected_entities`` parameter with one UID), for anonymous users only.
      A change on a contact (or on the ``populating_entities`` of an entity) clears the cache
      of its entity. The cache can be disabled with the
      ``imio.directory.core.search_cache_enabled`` registry record.
      [boulch]

    - ``@search`` endpoint : the ``Last-Modified`` header and the ETag now use the time of the
      last change in the contacts of the entity (``selected_entities`` parameter with one UID).
      Before, they used the modification date of the site. Varnish then always got a 304
      and kept the old results. When the entity is not known, no 304 is sent.
      [boulch]

    - ``@search`` endpoint : a change on a contact now also clears the cache of the entities
      that show this contact (``selected_entities``), also after a move.
      [boulch]

    - ``@search`` endpoint : after the commit of a change in the contacts, send a BAN of
      ``@search`` to the Varnish servers (``CACHING_SERVERS``). The clients get the new results
      at once, not after the end of the Varnish TTL. Send the BAN only one time for each
      transaction, and not when the transaction fails.
      Requires imio.smartweb.common >= 1.2.62 (``ban_physicalpath`` sends the BAN after the
      commit).
      [boulch]


1.6.17 (2026-10-20)
-------------------

- imio.directory.core 1.2.29

    - WEB-4504 : Remove useless term in facilities vocabulary
      [boulch]

- imio.directory.core 1.2.28

    - ODWB (security) : ``@odwb`` and ``@odwb_entities`` now require ``cmf.ManagePortal``. 
      And non-published contact is never sent by ``@odwb``.
      [boulch]

    - ODWB : send contact keywords (``subjects``) as a list.
      [boulch]

    - ODWB : use ``odwb_send`` from imio.smartweb.common to send by batches.
      [boulch]

    - ODWB contact delete now uses ``odwb_post`` (timeout, error handling) and
      returns the same sending summary as ``@odwb``.
      [boulch]

    - ``@odwb_entities`` now sends by batches and returns the same sending summary
      as ``@odwb``.
      [boulch]

    - ``@odwb`` now returns a sending summary (service, total, sent, and per batch
      size / ODWB status code / response) instead of the last ODWB response text.
      Fix crash when there is no contact to send. Fix logger name.
      Requires imio.smartweb.common with ``odwb_post``.
      [boulch]

    - WEB-4449 : Add local categories on entities and a local category on contacts.
      Send local category (token / title) to ODWB.
      [boulch]

- imio.smartweb.common 1.2.61

    - ODWB : add ``odwb_send`` to send items by batches (push or delete) and
      return a sending summary (service, total, sent, batches).
      [boulch]

    - Add ``imio.smartweb.common.sso``: ``get_sso_auth_header()`` gives the
      ``Authorization`` header to call another iMio application. It is a Keycloak
      (sso-apps) token, kept in cache until it expires, or a basic auth fallback
      (``SSO_APPS_USER_USERNAME`` / ``SSO_APPS_USER_PASSWORD``) when the SSO config is
      not complete (local development). Also add ``basic_auth_header()``.
      [boulch]

    - ODWB : add ``odwb_post`` returning ODWB status code and response text
      (``status_code`` is None when ODWB is unreachable). ``odwb_query`` is unchanged.
      [boulch]

    - Security: restrict ``@find`` endpoint. Only read catalog columns
      or dexterity schema fields: field names given by the client are never called
      anymore (brains acquire from ``portal_catalog``, so any zero-argument method of
      the object or of the catalog could be triggered) and private names (``_*``)
      are ignored or rejected.
      [boulch]

    - @find (type_of_request=catalog): add ``_group_by`` (``ancestor_type`` or
      ``field``) and ``_aggregate`` (``list``, ``count``, ``distinct_count``)
      special parameters to group and aggregate catalog results
      [boulch]

    - Add an AI button below the lead image caption field.
      The button shows only when the caption field is visible (text sections).
      The button sends the image to the new ``@@process-image-metadata`` view.
      The view sends the image to the Omnia ``deduce-metadata`` agent.
      The button writes the title of the result in the caption field.
      [boulch]

    - Add an upgrade step (1044 to 1045) to register the ``ia_image_metadata.js``
      bundle.
      [boulch]

    - Refactor : Add get_image_file function. This function returns the
      image of an object in the format of deduce_metadata.
      [boulch]

- imio.smartweb.common 1.2.60

    - WEBBDC-2790 : Move the remote directory contact vocabulary, the ``Choice``/ajax-select
      converter, the two proxy views (``@@directory_contact_info`` and
      ``@@directory_entities_info``) and the contact autofill script here from
      ``imio.events.core``, so both ``imio.events.core`` and ``imio.news.core`` can share
      them. ``get_directory_url()`` is now used by every caller, so the
      ``imio.smartweb.common.directory_url`` registry override is honoured consistently.
      [boulch]

    - WEB-4485 : Restore the ``plone.content_css`` purge lost in 1.2.29, which let the
      TinyMCE ``importcss`` plugin re-add the barceloneta ``.highlight-inline`` and
      ``p.highlight-paragraph`` styles to the Formats menu.
      [boulch]

- imio.smartweb.common 1.2.59

    - WEB-4461 : Add a "Save and publish" button on the add and edit forms, enabled per content
      type through the new ``imio.smartweb.save_and_publish`` behavior. The button is
      only offered to users who may actually publish: on the add form the workflow
      guard is checked against the container, so an editor without the publication
      permission never sees the button
      [boulch]

- imio.smartweb.common 1.2.58

    - Remove the ``TokenAuthCoreAPIService`` adapter (WEB-4373 workaround): since
      imio.omnia.core 1.0 (OIA-241) the Omnia Core API authenticates itself with a
      Keycloak SSO-Apps token, and authlib overwrites the ``Authorization`` header
      we injected, so the adapter only spent an extra ``imio.helpers.ws``
      token round-trip per request. Drops the ``imio.helpers`` dependency and
      requires ``imio.omnia.core >= 1.0``.
      [boulch]

    - Cache (per language) the remote directory entities vocabulary for 300s
      Memoize the German topics and iam vocabularies
      [boulch]

    - Fix registry export (control panel / GenericSetup) crashing with
      ``TypeError: Argument must be bytes or unicode, got 'NoneType'`` on
      interface-aware records without a fieldName (e.g. ``smartweb.icon.*``)
      [boulch]


1.6.16 (2026-07-26)
-------------------

- imio.smartweb.common 1.2.57

    - Refactor : Move imio.smartweb.vocabulary.ContactBlocks from imio.smartweb.core to imio.smartweb.common (usefull for linked contact in auth sources)
      [boulch]

    - SUP-53555 : Use schema.TextLine (with validator) instead of schema.Int for zipcode field to avoid an awkward space (ex : 5 300 when editing the field) + upgrade steps
      [boulch]


1.6.15 (2026-07-07)
-------------------

- imio.smartweb.common 1.2.56

    - update to Plone 6.1.5 and buidlout 5-x versions
      [bouch]

    - OIA-106: Remove the legacy IA TinyMCE plugins SELECTIVELY in the 1039->1040
      upgrade (Python handler) instead of purging the whole ``plone.custom_plugins``
      list, so plugins appended by other add-ons (e.g. ``omnia`` from
      imio.omnia.tinymce) are preserved regardless of upgrade ordering.
      [boulch]

    - OIA-106 : Remove the IA tools from TinyMCE (custom plugins, IA menu and toolbar button),
      unregister the ``tinymce.js`` resource and drop the now-unused JS files.
      Upgrade step 1039 -> 1040.
      [boulch]

    - OIA-106 : Get the IA service URL and authentication from ``imio.omnia.core``
      (``IOmniaCoreAPIService`` adapter) instead of the local ``IPA_URL`` /
      ``APPLICATION_ID`` / ``PROJECT_ID`` constants, which are removed from
      ``config.py``. Impacts the suggested titles / categorization views and the
      categorization widget.
      [boulch]

    - OIA-106 : Pre-fill the ``imio.omnia.core`` control panel fields
      ``application_id`` and ``organization_id`` from the legacy ``application_id``
      and ``PROJECT_ID`` env vars (on install and via upgrade step 1040 -> 1041),
      unless already set.
      [boulch]

    - OIA-106 : Set the ``imio.omnia.core`` control panel default settings
      (``core_api_url`` and ``enable_proxy``) on install and via upgrade step
      1041 -> 1042. Configuration moved from ``imio.smartweb.policy``.
      [boulch]

- Update to Plone 6.1.5 and buidlout 5-x versions.
  [boulch]


1.6.14-quick (2026-06-23)
-------------------------

- Security fixes in plone.app.contenttypes, plone.app.dexterity, plone.app.event,
  plone.app.portlets, RestrictedPython, plone.app.textfield, plone.restapi
  [remdub]


1.6.13 (2026-06-23)
-------------------

- imio.smartweb.common 1.2.55

    - Resolve the directory base URL for the remote entities vocabulary from the
      ``imio.smartweb.common.directory_url`` registry record (falls back to the
      ``DIRECTORY_URL`` env var / default).
      [boulch]

    - Reduce ``@search`` ``b_size`` to 3000.
      [boulch]

- pas.plugins.kimug 1.8.0

  - WEB-4448: Add Kimug Authenticated Users role and grant it to plugin-created users
    (new users on creation, existing users via the 1006→1007 upgrade step).
    [boulch, remdub]

- imio.directory.policy 1.1.9

    - Drop support for Python 3.10 and 3.11
      [remdub]

    - KEYC-77: Remove pas.plugins.imio from dependencies
      [remdub]

    - Add demo profile
      [boulch]

    - Migrate to Plone 6.1.3
      [boulch]


1.6.12-quick (2026-06-18)
-------------------------

- pas.plugins.kimug 1.7.2

    - Add reviewer roles to sso-apps users
      [remdub]


1.6.11-quick (2026-06-18)
-------------------------

- pas.plugins.kimug 1.7.1

    - Send an explicit `User-Agent` header when fetching Keycloak's JWKS: PyJWT's
      `PyJWKClient` defaults to `Python-urllib/<ver>`, which the production Keycloak
      WAF rejects with `403 Forbidden`, breaking Bearer-token verification. Each
      JWKS client is now built with `User-Agent: pas.plugins.kimug`.
      [bsuttor]


1.6.10 (2026-06-17)
-------------------

- pas.plugins.kimug 1.4.0 => 1.7.0

    - KEYC-77 : SSO-apps migration
      [remdub, bsuttor]

- imio.directory.core 1.2.27

    - CITIBDC-568 : Allow non-ASCII characters in schedule comments by overriding DictFieldDeserializer for ISchedule fields.
      [remdub]

    - Fix CSRF error : Wrong factory! Should be ContactCategoriesVocabularyFactory() instead of ContactCategoriesDe...
      [boulch]

    - WEB-4366 : Some refactoring. Attempt to improve the recording speed of a contact
      [boulch]


1.6.9 (2026-06-01)
------------------

- CITIBDC-592 : Add collective.exportimport to eggs
  [remdub]


1.6.8 (2026-05-05)
------------------

- imio.smartweb.common 1.2.53

    - WEB-4423 : Use ``RateLimiter`` in ``geocode_object`` to respect Nominatim's 1 req/s
      policy and catch ``GeocoderRateLimited`` so bulk imports are not aborted on 429.
      [remdub]

- imio.smartweb.common 1.2.52

    - Add timeouts for requests
      [boulch]

    - Add _has_children_of_type filter to search_from_json
      [boulch]

    - Use ``WEBSITE_HOSTNAME`` env var as Host header for BAN requests, falling back
      to ``portal.absolute_url()`` netloc. Adapt tests accordingly.
      [remdub]

- imio.smartweb.common 1.2.51

    - WEB-4404 : Fix ``ban_physicalpath``: fall back to ``HTTP_HOST`` when ``X-Forwarded-Host``
      is absent (direct Varnish → Plone topology). Add tests for ``caching.py``.
      [remdub]

- imio.smartweb.common 1.2.50

    - WEB-4367 : Add avif to allowed image types
      [thomlamb]


1.6.7 (2026-03-30)
------------------

- imio.smartweb.common 1.2.49

    - OIA-109 : OMNIA : Add custom logo for TinyMCE IA Accessible button
      [thomlamb]

- imio.smartweb.common 1.2.48

    - WEB-3859 : "Instance-level cached" statics vocabularies
      [boulch]

    - Migrate to Plone 6.1.4
      [boulch]

    - OIA-109 : OMNIA : Improve handling of "Not enough content to categorize" message for imio.directory.Contact
      [boulch]

- WEB-4366 : Increase target number of objects in memory per cache
  [boulch]

- imio.smartweb.common 1.2.42 => 1.2.47

    - OIA-109 : OMNIA : Add some fields to check to be able to "CategorizeContent" with imio.directory.Contact
      [boulch]

- imio.directory.core 1.2.26

    - OIA-109 : OMNIA : Add ia "CategorizeContent" on imio.directory.Contact
      [boulch]

    - Migrate to Plone 6.1.4
      [boulch]

    - WEB-4366 : Undo RAM caching to @search endpoint. (trying firstly on news)
      [boulch]

    - Restrict serializer to REST requests only Avoid custom contact serializer in the context of export/import
      [boulch]

    - WEB-4366 : Add RAM caching to @search endpoint. Try to reduce latency
      [boulch]

    - Migrate to Plone 6.1.3
      [boulch]

- Upgrade buildout to Plone 6.1.4
  [boulch]


1.6.6 (2025-12-11)
------------------

- imio.smartweb.common 1.2.42

    - Add a new type of request in @find endpoint
      [boulch]


1.6.5 (2025-12-03)
------------------

- imio.smartweb.common 1.2.41

    - IAK-77 : IPA : Change icon with omnia set
      [thomlamb]

    - IAK-77 : IPA : Add new header to queries + some Refactoring
      [boulch]

    - IAK-77 : IPA : Add IA buttons to TinyMCE + fix payload
      [boulch]

- imio.smartweb.common 1.2.40

    - Catch Exception on geocoding to avoid blocking content creation
      if geopy service is down
      [remdub]


1.6.4 (2025-11-05)
------------------

- pas.plugins.kimug 1.4.0

    - Upgrade dev environment to Plone 6.1.3
      [remdub]

    - WEB-4322 : Override views related to user management
      We no longer create or modify users in Plone
      This is now handled by Keycloak
      [remdub]

    - Remove deprecated methods related to redirect uris
      We are not using those methods anymore since 1.3.0
      [remdub]


1.6.3 (2025-11-03)
------------------

- imio.smartweb.common 1.2.39

    - Migration to Plone 6.1.3
      [boulch]

- imio.smartweb.common 1.2.38

    - @find : Process None value in a field or ["None", "other value"] for agatha stats
      [boulch]

    - Add plone.app.caching include for futur proofing override
      [jchandelle]

- imio.smartweb.common 1.2.37

    Add new @find endpoint to find content in instance
    [boulch]

- Migrate to Plone 6.1.3
  [boulch]


1.6.2 (2025-09-30)
------------------

- pas.plugins.kimug 1.3.1

    - Do not gave administrator role for users in group iA.Smartweb.
      [bsuttor]

- pas.plugins.kimug 1.3.0

    - Skip OIDC settings configuration when Plone site or OIDC plugin is unavailable
      [remdub]

    - Set "came_from" session variable from HTTP_REFERER instead of came_from request.
      [bsuttor]

    - In controlpanel status, check if the redirect_uris set in Keycloak match the ones set in the OIDC plugin.
      [remdub]

    - Set OIDC settings from environment variables on instance boot
      [remdub, bsuttor]

- pas.plugins.kimug 1.2.0

    - Add controlpanel
      [remdub]

    - Add a view to set OIDC settings
      [remdub]

    - Add a view to import Keycloak users to Plone.
      [bsuttor]


1.6.1 (2025-09-09)
------------------

- pas.plugins.kimug 1.1.5

    - Upgrade-step to clean authentic users
      [remdub]

- pas.plugins.imio 3.0.0

    - Rename views to legacy
      So we avoid calling them by mistake.
      [remdub]

    - Remove usergroups_useroverview override
      [remdub]

- imio.directory.core 1.2.25

    - SUP-45951 : add review_state and url to csv export view
      [remdub]


1.6.0 (2025-08-29)
------------------

- imio.directory.policy 1.1.8

    - KEYC-23 : Add upgrade step to install kimug
      [bsuttor]


1.5.5 (2025-08-25)
------------------

- imio.directory.core 1.2.24

    - WEB-4057 : Enhance ergonomics of the schedule field
      [boulch]


1.5.4 (2025-07-30)
------------------

- imio.directory.core 1.2.23

    - WEB-4265 : Add new terms in facilities vocabulary
      [remdub]

- imio.smartweb.locales 1.1.32

    - Update translations
      [remdub]

- imio.smartweb.locales 1.1.31

    - Add some translations for new smartweb site admin control panel
      [boulch]


1.5.3 (2025-07-24)
------------------

- imio.directory.core 1.2.22

    - WEB-4286 : Fix geolocation for contacts with default coordinates
      [remdub]


1.5.2 (2025-06-25)
------------------

- imio.smartweb.common 1.2.36

    - WEB-4278 : Create translated (de) iam vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4278 : Create translated (de) topics vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4269 : Add Horizontal Rule option to the insert menu in TinyMCE
      [remdub]

- imio.directory.core 1.2.20

    - WEB-4278 : Create translated (de) contact categories vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4278 : Create translated (de) factilities vocabulary for e-guichet (citizen project)
      [boulch]

    - WEB-4278 : Create translated (de) contact types vocabulary for e-guichet (citizen project)
      [boulch]


1.5.1 (2025-05-26)
------------------

- imio.smartweb.common 1.2.35

    - CITI-7 : Fix retrieving mimeType for some picture files
      [boulch]

- imio.smartweb.common 1.2.34

    - WEB-4258 : Temporary CSS fix to unhide the "External link" tab when adding a new link.
      This a temporary fix while waiting for a new release in imio_smartweb_themes
      [remdub]

- imio.smartweb.common 1.2.33

    - WEB-4259 : Override plone.volto summary_serializer_metadata to solve a problem with new
      metadata fields being added to the summary serializer and breaking our search endpoints
      [bsuttor, remdub]

- imio.smartweb.locales 1.1.30

    - WEB-4260 : Override default Plone translation for TinyMCE "Insert link"
      We don't allow to upload files through the TinyMCE editor, so we don't need this
      [remdub]


1.5 (2025-05-20)
----------------

- imio.smartweb.common 1.2.32

    - WEB-4250 : Quick fix : Since Plone 6.1, AjaxSelectWidget is displaying in edit mode even if mode is "display"
      [boulch]

- imio.smartweb.locales 1.1.29

    - Update dev environment to Plone 6.1-latest
      [remdub]

- collective.schedulefield 1.1

    - Update locales https://github.com/IMIO/collective.schedulefield/issues/3
      [remdub]

    - Add test environment using pytest, with test coverage reaching 80% https://github.com/IMIO/collective.schedulefield/issues/2
      [remdub]

    - Fix MultiSchedule viewlet https://github.com/IMIO/collective.schedulefield/issues/4
      [remdub]

    - Upgrade dev environment to Plone 6.1-latest
      [remdub]

- imio.directory.core 1.2.19

    - Upgrade dev environment to Plone 6.1-latest
      [remdub]

    - Add tests for Plone 6.1-latest and add Python 3.13
      [remdub]

- imio.directory.policy 1.1.7

    - GHA tests on Python 3.10 3.11, 3.12 and 3.13
      [remdub]

    - Update Python classifiers to be compatible with Plone 6.1 and Python 3.13
      [remdub]

- imio.directory.policy 1.1.6

    - Update Python classifiers to be compatible with Python 3.12
      [remdub]

    - Migrate to Plone 6.0.14
      [boulch]

- imio.smartweb.common 1.2.31

    - Dirty css fix to hide the "Upload" button in the new pat-contentbrowser
      [remdub]

- imio.smartweb.common 1.2.30

    - Upgrade missing TinyMCE settings to version 7
      [remdub]

- imio.smartweb.common 1.2.29

    - Upgrade TinyMCE settings to version 7
      [remdub]

- imio.smartweb.common 1.2.28

    - Upgrade dev environment to Plone 6.1-latest
      [remdub]

    - Add tests for Plone 6.1-latest and add Python 3.13
      [remdub]

- collective.upgrade (plone61 branch)

    - Portal_properties is no longer a persistent tool (Plone 6.1 compatibility)
      [bsuttor]

- zope.session 5.1

    - Python 3.10, 3.11 compatibility
      For more details, see : https://raw.githubusercontent.com/zopefoundation/zope.session/refs/heads/master/CHANGES.rst

- z3c.unconfigure 2.1

    - Python 3.12, 3.13 compatibility
      For more details, see : https://raw.githubusercontent.com/zopefoundation/z3c.unconfigure/refs/heads/master/CHANGES.rst

- z3c.jbot 2.2

    - Drop support for Python 3.8
      For more details, see : https://raw.githubusercontent.com/zopefoundation/z3c.jbot/refs/heads/master/CHANGES.rst

- RelStorage 4.1.1

    - Python 3.13 compatibility
      For more details, see : https://raw.githubusercontent.com/zodb/relstorage/refs/heads/master/CHANGES.rst

- psycopg2 2.9.10

    - Python 3.13 compatibility
      For more details, see : https://raw.githubusercontent.com/psycopg/psycopg2/refs/heads/master/NEWS

- plone.gallery 1.1.6

    - For more details, see : https://raw.githubusercontent.com/plone/plone.gallery/refs/heads/master/CHANGES.rst

- pas.plugins.authomatic 2.0.0rc3

    - Pinned new version for Plone 6.1 compatibility
      For more details, see : https://raw.githubusercontent.com/collective/pas.plugins.authomatic/refs/heads/main/CHANGELOG.md

- pas.plugins.imio 2.1

    - Plone 6.1 compatibility.
      [remdub]


1.4.9 (2025-03-19)
------------------

- imio.directory.core 1.2.18

    - Update Python classifiers to be compatible with Python 3.12
      [remdub]

    - Migrate to Plone 6.0.14
      [boulch]

- imio.smartweb.common 1.2.27

    - WEB-4122 : Create adapter/validator to filter valid image mimetype in our solutions
      [boulch]

- imio.smartweb.common 1.2.26

    - WEB-4212: Fixe i18n:domain for skip to content
      [thomlamb]

- WEB-4226 : Use waitress instead of gunicorn
  The issue leading to a high load with waitress has been fixed in waitress 3.0.1
  See https://github.com/Pylons/waitress/pull/435
  [remdub]

- imio.smartweb.common 1.2.25

    - WEB-4232 : Fix JQuery.
      Version 1.2.24 contained issues affecting the smooth running of the preventing deletion of a taxonomy term
      [boulch]

- imio.smartweb.common 1.2.24

    - WEB-4232 : Refactoring of the code that prevents the deletion of a taxonomy term if it is used in at least one object
      [boulch]

- imio.smartweb.common 1.2.23

    - WEB-3718 : Accessibility : Add aria-label for consent buttons
      [boulch]


1.4.8 (2025-02-24)
------------------

- imio.smartweb.common 1.2.22

    - WEB-4153 : Ruleset plone.stableResource for image scales
      [remdub]


1.4.7 (2025-02-02)
------------------

- Set event log level to error in production configuration and debug in dev configuration
  [bsuttor]

- imio.smartweb.common 1.2.21

    - Fix: Updated to align scale behavior with the fix in plone.scale ([commit a352815](https://github.com/plone/plone.scale/commit/a352815#diff-24f46fc714c6d36041bcea7e64a7d5aeceacd929eb802655276a1d8f4b4576f4R209))
      [boulch]


1.4.6 (2025-01-29)
------------------

- Migrate to Python 3.12, Plone 6.0.14
  [boulch, remdub]

- z3c.jbot 2.1

    - Fix error when Plone site is not yet set as in first index_html call on Zope
      [bsuttor]


1.4.5 (2025-01-20)
------------------

- imio.directory.policy 1.1.5

  - WEB-4153: Increase caching values
    [remdub]


1.4.4 (2025-01-08)
------------------

- imio.directory.core 1.2.17

  - WEB-4153 : Add a new cacheRuleset to use with our custom rest endpoints
    [remdub]

- imio.directory.policy 1.1.4

  - WEB-4153: Set moderateCaching for imio.directory.core.rest
    [remdub]


1.4.3 (2025-01-07)
------------------

- Increase gunicorn limit_request_line to allow long urls and avoid 400 errors
  [remdub]


1.4.2 (2024-10-14)
------------------

- Sync gunicorn version with Plone 6.0.9
  [remdub]

- imio.directory.core 1.2.16

  - WEB-4027 : Add "Linkedin" as a new type of site term
    [boulch]

  - WEB-4088 : Fix missing include package .rest. we couldn't directly call @odwb endpoints.
    [boulch]


1.4.1 (2024-07-31)
------------------

- WEB-3995 : Bump RelStorage to 4.0.0
  [remdub]

- WEB-3995 : Bump psycopg2 to 2.9.9
  [remdub]

- Upgrade to Zope 5.9
  [remdub]


1.4 (2024-07-02)
----------------

- Upgrade docker image to Ubuntu 22.04
  [remdub]


1.3.10 (2024-07-01)
-------------------

- imio.directory.core 1.2.15

    - WEB-4088 : Add after commit hook to reduce bad image upload to odwb because of the transaction speed
      New contact hasn't time to go from private to published state ?!
      [boulch]

- imio.smartweb.common 1.2.18

    - WEB-4088 : Refactor code for odwb staging availability
      [boulch]

    - GHA tests on Python 3.8 3.9 and 3.10
      [remdub]

- imio.directory.core 1.2.14

    - WEB-4088 : Rename some fields to match with odwb dataset
      [boulch]

    - GHA tests on Python 3.8 3.9 and 3.10
      [remdub]


1.3.9 (2024-06-10)
------------------

- imio.smartweb.common 1.2.17

    - WEB-4113 : Add `TranslatedAjaxSelectFieldWidget` to fix translations of initial
      values in select2 fields
      [laulaz]

- imio.smartweb.common 1.2.16

    - WEB-4107 : Update resource registries modification time (used as ETag) at Zope startup
      [laulaz]


1.3.8 (2024-06-06)
------------------

- imio.directory.core 1.2.13

    - Geocode contact only if longitude and latitude are empty on csv import
      [laulaz, remdub]


1.3.7 (2024-05-30)
------------------

- imio.directory.core 1.2.12

    - Fix upgrade step
      [boulch]

- imio.smartweb.locales 1.1.9 => 1.1.18

    - Add missing FR translations
      [laulaz]

- imio.directory.core 1.2.11

    - WEB-4088 : Add some odwb endpoints (for contacts , for entities)
      Cover use case for sending data in odwb for a staging environment
      [boulch]

    - Fix Topics in SearchableText translated indexes
      [laulaz]

- imio.smartweb.common 1.2.15

    - Fix missing ZCML dependency
      [laulaz]

- imio.smartweb.common 1.2.14

    - Fix bundles: Remove obsolete patterns bundle and fix a previous upgrade for
      eea.facetednavigation
      [laulaz]

    - Fix translate call (was causing incorrect string in .po file)
      [laulaz]

    - Fix translation message string
      [laulaz]

- imio.smartweb.common 1.2.13

    - WEB-4088 : Cover use case for sending data in odwb for a staging environment
      [boulch]

    - Ensure translation of vocabularies when used with `AjaxSelectFieldWidget`
      [laulaz]

    - Remove useless `container_uid` from `search-filters` results
      [laulaz]

    - WEB-3864 : Ensure that a taxonomy term that is deleted is not used anywhere
      [boulch]

    - WEB-3862 : Unpatch (restore original) eea.facetednavigation jquery
      [laulaz]

- imio.smartweb.common 1.2.12

    - WEB-4102 : Add second skip to footer
      [thomlamb]

- imio.smartweb.common 1.2.11

    - WEB-4101 : Fix vocabulary terms translation (for Topics only - for the moment)
      when used with `AjaxSelectFieldWidget`
      [laulaz]

- imio.smartweb.common 1.2.10

    - WEB-4101 : Change Topics field widget to keep value ordering
      [laulaz]

    - WEB-4088 : Implement some odwb utils and generic classes
      [boulch]


1.3.6 (2024-04-14)
------------------

- Update versions of setuptools, wheel, pip, Plone in Dockerfile
  [boulch]

- imio.directory.core 1.2.10

    - WEB-4095 : Use "|" separator instead of "," when exporting contacts to csv file
      [boulch]

- Migrate to Plone 6.0.9
  [boulch]


1.3.5 (2024-03-05)
------------------

- imio.directory.core 1.2.9

    - WEB-4072, WEB-4073 : Enable solr.fields behavior on some content types
      [remdub]

    - WEB-4006 : Exclude some content types from search results
      [remdub]

- collective.solr 9.3.0

    - Add support of https connections
      [remdub]

    - Add french locales
      [remdub]

- collective.solr 9.2.3

    - Add upgrade step for missing stopwords registry entries
      [remdub]

1.3.4 (2024-02-12)
------------------

- imio.directory.core 1.2.8

    - MWEBRCHA-14 : Add view to export contacts to csv file
      [boulch]

- imio.smartweb.common 1.2.9

    - WEB-4064 : Reindex SolR because of changes in schema
      [remdub]

- imio.smartweb.common 1.2.8

    - Fix skip content sr-only
      [thomlamb]

- imio.smartweb.common 1.2.7

    - WEB-4046 : Add css for "Skip to content"
      [thomlamb]

    - WEB-4046 : Add "Skip to content" link for a11y
      [laulaz]

    - WEB-4048 : Put focus on cookies accept button for a11y
      [laulaz]


1.3.3 (2024-02-05)
------------------

- imio.directory.core 1.2.7

    - SUP-34841 : Fix contact serializer when contact hasn't schedule
      [boulch]

- imio.directory.core 1.2.6

    - WEB-4006 : Also reindex solr on SearchableText upgrade step
      [remdub]

- imio.directory.core 1.2.5

    - WEB-4006 : Add mail and phone labels in SearchableText
      [remdub]


1.3.2 (2024-01-29)
------------------

- imio.directory.core 1.2.4

    - WEB-4052 : If no schedule so we set "table_date" to None instead of []
      [boulch]

- imio.directory.core 1.2.3

    - WEB-4041 : Handle new "carre" scale
      [boulch]

    - WEB-4007 : Update contact serializer and use ContactProperties to get well formated schedule and help displaying schedule in REACT directory view
      [boulch]

- imio.smartweb.common 1.2.6

    - WEB-4041 : Add new "carre" scale
      [boulch]

- imio.smartweb.common 1.2.5

    - WEB-4007 : Get ContactProperties out of imio.smartweb.core to also use it in imio.directory.core and 
      simplifying formated schedule displaying in REACT directory view
      [boulch]

    - WEB-4029 : File and Image content types don't have WF so we set effective date equal to created date
      [boulch]

- imio.smartweb.common 1.2.4

    - WEB-3783 : Rebuild url with request.form datas (usefull with react views)
      [boulch]


1.3.1-quick (2023-11-23)
------------------------

- Release to force new docker tag / deploy after incomplete build
  [laulaz]


1.3 (2023-11-22)
----------------

- imio.smartweb.common 1.2.3

    - Improve image compression quality
      [laulaz]
  
    - Change portrait scales dimensions
      [laulaz]
  
- imio.smartweb.common 1.2.2

    - Fix missing values for facilities lists (causing None in REST views filters) See collective/collective.solr#366
      [laulaz]

    - Fix last upgrade steps: when run from command line, we need to adopt admin user to find private objects
      [laulaz]

    - WEB-4003 : Fix missing TextField mimetypes
      [laulaz]

- imio.smartweb.common 1.2.1
    - SUP-33128 : Fix eea.facetednavigation : Hide items with 0 results
      [boulch, laz]

    - Refactor less and js compilation + Add compilations files
      [boulch]

- imio.smartweb.locales 1.1.9
    - WEB-4018 : Add missing French translations (new termes in directory vocabulary)
      [boulch]

- imio.directory.core 1.2.2

    - WEB-4018 : Add three new terms in facitilites vocabulary
      [boulch]

    - Fix missing values for topics / iam lists (causing None in REST views filters) See collective/collective.solr#366
      [laulaz]

- imio.smartweb.locales 1.1.8
    - Add missing French translations
      [laulaz]

- Develop collective.solr to implement https connection DEVOPS-3
  [remdub]

- imio.directory.core 1.2.1

    - Remove logo field from cropping editor
      [laulaz]

- imio.directory.core 1.2

    - WEB-3985 : Use new portrait / paysage scales & logic
      [boulch, laulaz]

    - WEB-3985 : Remove old cropping information when image changes
      [boulch, laulaz]

- imio.smartweb.common 1.2

    - WEB-3985 : New portrait / paysage scales & logic.
      We have re-defined the scales & sizes used in smartweb.
      We let the user crop only 2 big portrait / paysage scales and make the calculation behind the scenes for all
      other smaller scales.
      We also fixed the cropping information clearing on images changes.
      [boulch, laulaz]


1.2.9 (2023-10-25)
------------------

- imio.directory.core 1.1.11

    - MWEBITTA-21 : Add entities subscribing to share all contacts
      [boulch, laulaz]

- imio.smartweb.locales 1.1.7
    - Add missing French translations
      [boulch]

    - Update translations
      [boulch]

- imio.smartweb.locales 1.1.6

    - Add missing French translations (external content section and contact section)
      [boulch]


1.2.8 (2023-10-09)
------------------

- imio.directory.core 1.1.10

    - WEB-3918 : Add missing DE translations for contact_category taxonomy
      [laulaz]

    - Update contact_category taxonomy data to reflect production site data
      [laulaz]

- imio.directory.policy 1.1.3

    - WEB-3954 : Hide cropping action on Image type
      [boulch]

    - Migrate to Plone 6.0.4
      [boulch]

- imio.smartweb.locales 1.1.5

    - Add missing translations [boulch]

- imio.smartweb.locales 1.1.4

    - Add missing French translation (folder_contents properties)
      [laulaz]

    - Migrate to Plone 6.0.4
      [boulch]

- imio.smartweb.common 1.1.9
    - WEB-3974 : Add new registry key (imio.smartweb.common.log) to activate logging in smartweb / auth sources products
      [boulch]

    - Fix AttributeError in case of instance behaviors attributes that are not on all objects
      [boulch]

- imio.smartweb.common 1.1.8

    - WEB-3960 : Clean unhautorized xml chars out of text when added or modified contents Temporary patch.
      Waiting for this fix : plone/plone.app.z3cform#167
      [boulch]

    - WEB-3955 : Authentic sources : Crop view on Image type should not return scales
      [boulch]

- imio.smartweb.common 1.1.7

    - Change banner scale to have infinite height
      [laulaz]

    - Migrate to Plone 6.0.4
      [boulch]


1.2.7 (2023-05-30)
------------------

- imio.directory.core 1.1.9

    - Fix condition when facing `Missing.Value` to avoid traceback in serializer
      [laulaz]

    - WEB-3918 : Add missing DE translations for contact_category taxonomy
      [laulaz]

    - Migrate to Plone 6.0.4
      [boulch]

    - Update contact_category taxonomy data to reflect production site data
      [laulaz]

- Rollback to Zope 5.8 for now because of a bug in POST requests with gunicorn
  [boulch]

- WEB-3781 : Add autopublish script
  [remdub]

- Migrate to Plone 6.0.4
  [boulch]


1.2.6 (2023-04-25)
------------------

- imio.smartweb.common 1.1.6

    - Don't use image_scales metadata anymore (Fix faceted)
      [boulch, laulaz]

    - Update object modification date if cropping was removed/updated
      [boulch, laulaz]

- imio.directory.policy 1.1.2

    - Add module : collective.messagesviewlet
      [boulch]

    - Migrate to Plone 6.0.2
      [boulch]


1.2.5 (2023-04-02)
------------------

- imio.directory.core 1.1.8

    - WEB-3909 : Add upgrade step to fix wrongly stored datagrid fields values
      [laulaz]


1.2.4-quick (2023-03-20)
------------------------

- Push images to prod registry.
  [bsuttor]


1.2.3 (2023-03-19)
------------------

- imio.directory.core 1.1.7

    - Fix non empty fields check after Datagridfield update
      [laulaz]

- imio.directory.core 1.1.6

    - Define non empty fields for choices in contact Datagridfield rows & fix labels
      [laulaz]

- imio.directory.core 1.1.5
    
    - Fix "required field" errors in empty Datagridfield rows
      [laulaz]

- imio.smartweb.common 1.1.5

    - WEB-3862 : Patch (Remove select2) eea.facetednavigation jquery
      [laulaz, boulch]

- Get collective.solr = 9.1.1 from buildout.smartweb/versions.cfg
  [boulch]

- imio.smartweb.locales 1.1.3

    - Add missing French translations (Cirkwi & image dimensions warning)
      [laulaz]

    - Migrate to Plone 6.0.2
      [boulch]

- imio.directory.core 1.1.4

    - Add warning message if images are too small to be cropped
      [laulaz]

    - Migrate to Plone 6.0.2
      [boulch]

- imio.smartweb.common 1.1.4

    - Allow to add portal messages when content images are too small for cropping. This can be done dynamically on a view call with a single line of code: show_warning_for_scales(self.context, self.request)
      [laulaz]

    - Migrate to Plone 6.0.2 [boulch]  


1.2.2-quick (2023-03-08)
------------------------

- Develop collective.solr to fix an issue with image_scales metadata
  [mpeeters]


1.2.1 (2023-03-07)
------------------

- Migrate to Plone 6.0.2
  [boulch]


1.2.0 (2023-02-28)
------------------

- imio.directory.core 1.1.3

    - Avoid auto-appending new lines to Datagrid fields when clicked
      [laulaz]

    - Fix reindex after cut / copy / paste in some cases
      [laulaz]

    - Add DE translations in contact_category taxonomy
      [laulaz]

- imio.smartweb.locales 1.1.2

    - WEB-3848 : Add missing translations
      [boulch]

- imio.smartweb.common 1.1.3

    - WEB-3852 : Fix atom/syndication registry keys
      [boulch]


1.2 (2023-02-20)
----------------

- imio.directory.core 1.1.2

    - Remove unused title_fr and description_fr metadatas
      [laulaz]

    - Remove SearchableText_fr (Solr will use SearchableText for FR)
      [laulaz]

- plone.formwidget.geolocation > fix-geosearch

    - Fix usage of default location from configuration
      [mpeeters]

    - Ensure that the marker is the main marker to fix geosearch
      [mpeeters]

- imio.smartweb.common 1.1.2

    - Call @@consent-json view on navigation root (instead of context)
      [laulaz]

    - Ensure Ajax requests are always uncached
      [laulaz]

- Update to Plone 6.0.0.2
  [laulaz]

- imio.smartweb.locales 1.1

    - Add DE translations (with copied French sentences for now)
      [laulaz]

    - Update buildout to Plone 6.0.0 final
      [laulaz]

- imio.directory.policy 1.1.1

    - Install and configure autopublishing (with 15 min tick subscriber)
      [boulch]

    - Remove obsolete TinyMCE override
      [laulaz]

    - Remove available languages (we don't need them anymore)
      [laulaz]

- imio.directory.core 1.1.1

    - Add taxonomy_contact_category_for_filtering index to allow complex queries
      from smartweb directory views
      [laulaz]

    - Add new descriptions metadatas and SearchableText indexes for multilingual
      [laulaz]

- imio.smartweb.common 1.1.1

    - Allow to choose language for vocabulary term translation
      [laulaz]

    - Use bootstrap dropdown-toggle for fieldsets collapse icon on edit forms
      [laulaz]

    - Fix TinyMCE menu bar and format menu
      [laulaz]

    - Update `widget.pt` override from `plone.app.z3cform.templates`
      [laulaz]

    - Improve monkeypatch to fix TTW resource calling
      [laulaz]

    - Update buildout to get Plone 6.0.0 final
      [laulaz]

- imio.smartweb.common 1.1

    - Add monkeypatch to fix TTW resource calling
      See https://github.com/plone/Products.CMFPlone/issues/3705
      [laulaz]

    - Uninstall collective.js.jqueryui
      [boulch]

    - Remove faceted deprecated bundles
      [boulch]

    - Migrate to Plone 6 : remove dexteritytextindexer, use new simplified
      resources registry, fix TinyMCE configuration and images scales,
      manual minimized js
      [laulaz, boulch]

- imio.directory.policy 1.1

    - Update to Plone 6.0.0 final
      [boulch]

- imio.directory.core 1.1

    - Update to Plone 6.0.0 final
      [boulch]

    - Add eea.faceted.navigable behavior on Entity type
      [laulaz]

- Update to Plone 6.0.0 final
  [boulch]


1.1 (2022-11-22)
----------------

- imio.directory.core 1.0

    - Add multilingual features: New fields, vocabularies translations, restapi serializer
      [laulaz]

- imio.directory.policy 1.0

    - Add available languages to prepare for multilingual
      [laulaz]

    - Update buildout to use Plone 6.0.0a3 packages versions
      [boulch]

- imio.smartweb.locales 1.0.8

    - Add missing French translations (Sendinblue, multilingual)
      [laulaz]

- imio.smartweb.common 1.0.10

    - Ignore batch related query parameters for search-filters endpoint
      [laulaz]

- imio.smartweb.common 1.0.9

    - Add helper method to get language from smartweb REST requests This is needed for multilingual authentic sources
      [laulaz]

    - Allow to translate vocabulary terms titles in search-filters endpoint This is needed for multilingual authentic sources
      [laulaz]

- imio.smartweb.common 1.0.8

    - MWEB-54 : Update TinyMCE : Add non breaking space option
      [boulch]



1.0.10 (2022-10-30)
-------------------

- imio.smartweb.locales 1.0.7

    - Add some directory fields translations
      [boulch]

    - Exclude profiles.zcml from translations
      [laulaz]

- imio.directory.core 1.0a7

    - Fix translation
      [boulch]

    - WEB-3762 : Reorder contact fields to encourage good completion + add some fields descriptions
      [boulch]



1.0.9 (2022-10-23)
------------------

- imio.directory.core 1.0a6

    - WEB-3770 : Force include_items in serializer to True to get files and pictures included in contact
      [boulch]

    - Add eea.faceted.navigable behavior on Entity type
      [laulaz]


1.0.8 (2022-09-06)
------------------

- Blobs are now on filesystem.
  [bsuttor]

- imio.directory.core 1.0a5

    - WEB-3726 : Add subjects (keyword) in SearchableText
      [boulch]


1.0.7-quick (2022-07-18)
------------------------

- Update pas.plugins.imio 2.0.6.
  [bsuttor]


1.0.6-quick (2022-07-14)
------------------------

- imio.directory.core 1.0a4

    - Update contact_category taxonomy data to reflect production site data
      [laulaz]

    - [WEBMIGP5-36] Add new vocabulary terms in imio.directory.vocabulary.SiteTypes (Instagram, Pinterest, Youtube)
      [boulch]

    - It's not allowed to put Images or Files in imio.directory.Entity
      [boulch]

- imio.smartweb.common 1.0.7

    - Add connection link in colophon
      [laulaz]

- imio.smartweb.common 1.0.6

    - Add ban_physicalpath method (taken from policy)
      [boulch, laulaz]

- imio.smartweb.common 1.0.5

    - Refactor rich description to retrieve html on a any description
      (from context or from other ways)
      [boulch]

- imio.smartweb.locales 1.0.6

    - Add Dutch translations files
      [laulaz]

    - Add faceted map translation
      [laulaz]

    - Add propose URLs translations
      [laulaz]

- imio.smartweb.locales 1.0.5

    - Add translation for Agent connection
      [laulaz]

- imio.smartweb.locales 1.0.4

    - Add translations for contact gallery
      [laulaz]

    - Add translations for post-it section
      [laulaz]


1.0.5 (2022-07-13)
------------------

- Update pas.plugins.imio 2.0.5, see https://github.com/IMIO/pas.plugins.imio/blob/2.0.5/CHANGES.rst
  [bsuttor]


1.0.4 (2022-05-03)
------------------

- imio.smartweb.locales 1.0.3

    - Add translation for image upload
      [laulaz]

    - Add translations for new icons
      [laulaz]

- imio.smartweb.locales 1.0.2

    - Add Hero banner related translations
      [laulaz]

- imio.smartweb.locales 1.0.1

    - Add missing translation for Local Manager & lead image portrait mode
      [laulaz]

- imio.smartweb.locales 1.0

    - Change 'minisite' to 'site partenaire' in French
      [laulaz]

    - Add icon field related translations
      [laulaz]

- imio.smartweb.locales 1.0a16

    - Fix translation
      [laulaz]

- imio.smartweb.locales 1.0a15

    - Add new icons translations (e-guichet & shopping)
      [laulaz]

- imio.smartweb.locales 1.0a14

    - Add social network translation
      [laulaz]

- imio.smartweb.locales 1.0a13

    - Add event dates related translations
      [laulaz]

- imio.smartweb.locales 1.0a12

    - Add e_guichet view and taxonomies instance behaviors translations
      [laulaz]

- imio.directory.core 1.0a3

    - Use unique urls for images scales to ease caching
      [boulch]

    - Use common.interfaces.ILocalManagerAware to mark a locally manageable content
      [boulch]

- imio.smartweb.common 1.0.4

    - Limit uploaded files sizes to 20Mo with JS (without reaching the server)
      [laulaz]

    - Add help text on lead image field also on edit forms
      [laulaz]

- imio.smartweb.common 1.0.3

    - Hide faceted actions
      [boulch]

- imio.smartweb.common 1.0.2

    - Hide unwanted upgrades from site-creation and quickinstaller
      [boulch]

    - Add local manager role and sharing permissions rolemap
      [boulch]

    - Add help text on lead image fields
      [boulch]

    - Fix privacy views JS calls (sometimes called on Zope root instead of Plone root)
      [laulaz]

    - Add Subject keywords to SearchableText index
      [laulaz]

- Use released version for collective.z3cform.select2
  [laulaz]


1.0.3 (2022-03-29)
------------------

- Remove gunicorn timeout to allow long requests
  [laulaz]

- Switch collective.solr from auto-checkout to 9.0.0a6 pinned buildout.smartweb version
  [boulch]


1.0.2 (2022-03-16)
------------------

- imio.smartweb.common 1.0.1

    - Allow readers, editors and reviewers to see inactive (expired) contents
      [laulaz]

- imio.smartweb.common 1.0.

    - Avoid traceback if @@get_analytics is called outside Plone site
      [laulaz]

- imio.smartweb.common 1.0a11

    - Load Analytics via JS call to avoid non-privacy aware caching
      [laulaz]

    - Change privacy views permissions to zope.Public
      [laulaz]

- imio.smartweb.common 1.0a10

    - Hide ical import related actions
      [laulaz]

- imio.smartweb.common 1.0a9

    - Update buildout to use Plone 6.0.0a3 packages versions
      [boulch]

    - Remove unneeded override: it has been included in plone.app.z3c.form
      See https://github.com/plone/plone.app.z3cform/issues/138
      [laulaz]

- Use https:// instead of git:// protocol
  See https://github.blog/2021-09-01-improving-git-protocol-security-github/
  [boulch]


1.0.1 (2022-03-11)
------------------

- Use collective.taxonomy checkout to fix taxonomy data TTW edition
  [laulaz]


1.0 (2022-03-01)
----------------

- Use Gunicorn instead of Waitress.
  [bsuttor]

- Add py-spy for debugging.
  [bsuttor]


1.0a2-quick (2022-02-11)
------------------------

- imio.directory.core 1.0a2

    - Add more checks / automatic corrections in contacts CSV import
      [laulaz]

    - Update buildout to use Plone 6.0.0a3 packages versions
      [boulch]

- Update buildout to use Plone 6.0.0a3 packages versions
  [boulch]


1.0a1 (2022-01-26)
------------------

- Initial release
  [boulch]
