<a name="readme-top"></a>



<!-- PROJECT SHIELDS -->

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://git.gsb-itzbund.de/gsb11extensions/gsb_core">
    <img src="https://produkt.gsb.bund.de/SiteGlobals/Frontend/Images/logo.png?__blob=normal&v=1" alt="Logo" width="300">
  </a>

<h3 align="center">Government Side Builder (GSB)</h3>

  <p align="center">
    Die Content Management Lösung für die deutsche Bundesverwaltung - von der Verwaltung für die Verwaltung
    <br />
    <br />
    <a href="https://demo.gsb-itzbund.de/">Demo ansehen</a>
    ·
    <a href="https://jira.powerofone.de/jira/secure/CreateIssue!default.jspa?pid=21636&issuetype=1">Fehler melden</a>
    ·
    <a href="https://jira.powerofone.de/jira/secure/CreateIssue.jspa?pid=21636&issuetype=10">Feature anfragen</a>
  </p>
</div>

## Voraussetzungen
Um den Prozess komplett durchlaufen zu können, brauchst du ein paar Dinge
- ddev installiert
- Zugangsdaten (Nutzername, Passwort) zum GSB Gitlab
- Deploytoken (Nutzername, Passwort) zum GSB Gitlab
- Git Remote Adresse zu deinem Mandanten-Site-Package Repository

## Installation

The following steps set up a TYPO3 website using this package as a composer root package.

1. **Authenticate**
   ```sh
   composer config -g gitlab-domains git.gsb-itzbund.de && \
   composer config -g repositories.6 composer https://git.gsb-itzbund.de/api/v4/group/6/-/packages/composer/
   ```
   Set username and passwod
   ```sh
   composer config -g gitlab-token.git.gsb-itzbund.de <user> <password>
   ```

1. **Get source code**
   ```sh
   composer create-project itzbund/gsb-sitepackage:dev-main gsb11-mandant && cd gsb11-mandant
   ```

1. **Start local environment**
   ```sh
   ddev start
   ```

1. **Setup TYPO3**
   ```
   ddev exec cp .build/vendor/typo3/cms-install/Resources/Private/FolderStructureTemplateFiles/root-htaccess .build/public/.htaccess && \
   ddev exec .build/bin/typo3 setup \
   --no-interaction \
   --server-type=apache \
   --driver=mysqli \
   --host=db \
   --port=3306 \
   --dbname=db \
   --username=db \
   --password=db \
   --admin-username=admin \
   --admin-user-password=P§as$$word \
   --admin-email='' \
   --project-name="GSB11"
   ```

1. **Setup extensions and remove dummy content**
   ```
   ddev exec .build/bin/typo3 extension:setup
   ddev composer remove itzbund/gsb-distribution
   ```
   > NOTE: We remove the distribution since the page tree and assets have been loaded by setting up the extensions.

1. **Build and activate the Frontend**
   ```sh
   ddev npm --prefix .build/vendor/itzbund/gsb-frontend/Build install && \
   ddev npm --prefix .build/vendor/itzbund/gsb-frontend/Build run build && \
   ddev exec rm -R .build/public/_assets && \
   ddev composer install
   ```

1. **Launch project**
   ```sh
   ddev launch
   ```

1. **Log into backend**
   Was ist das BE Passwort?

1. **Git Remote Repository anbinden**
   mit deinem neuen lokalen Repository verbinden
