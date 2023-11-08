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

Der GSB Sitepackage Kickstarter hilft dir bei den ersten Schritten mit dem GSB 11. Nach Abschluss der beschriebenen Schritte hast du eine lauffähige lokale Entwicklungsummgebung des GSB 11 mit Beispielinhalten und du bist in der Lage Implementierungen in dein zentrales Mandanten-Gitlab Repository zu committen.

## Voraussetzungen
Um den Prozess komplett durchlaufen zu können, brauchst du ein paar Dinge vorab:
- [ddev][ddev-url] auf deinem Computer
- Zugangsdaten (Nutzername, Passwort) zum GSB Gitlab
- Deploytoken (Nutzername, Passwort) zum GSB Gitlab
- Git Remote Adresse zu deinem Mandanten-Site-Package Repository

## Lokale Installation

Die folgenden Schritte richten eine GSB 11-Website mit diesem Sitepackage als Composer-Root-Paket ein.

1. **Authentifizierung mit dem GSB Gitlab**
   ```sh
   composer config -g gitlab-domains git.gsb-itzbund.de && \
   composer config -g repositories.6 composer https://git.gsb-itzbund.de/api/v4/group/6/-/packages/composer/
   ```
   Nutzername und Passwort setzen
   ```sh
   composer config -g gitlab-token.git.gsb-itzbund.de <user> <password>
   ```

1. **GSB 11 Projekt erstellen**
   ```sh
   composer create-project itzbund/gsb-sitepackage:dev-main gsb11-mandant && cd gsb11-mandant
   ```

1. **Lokale Umgebung starten**
   ```sh
   ddev start
   ```

1. **GSB 11 installieren**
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

1. **Extensions installieren**
   ```
   ddev exec .build/bin/typo3 extension:setup
   ddev composer remove itzbund/gsb-distribution
   ```
   > HINWEIS: Wir entfernen die Distribution Extension, da die Beispielinhalte (Seitenbaum und Dateien) bereits durch die Einrichtung der Erweiterungen geladen wurden und nun nicht mehr benötigt wird.

1. **Bauen und aktivieren des Frontend**
   ```sh
   ddev npm --prefix .build/vendor/itzbund/gsb-frontend/Build install && \
   ddev npm --prefix .build/vendor/itzbund/gsb-frontend/Build run build && \
   ddev exec rm -R .build/public/_assets && \
   ddev composer install
   ```

1. **Project starten**
   ```sh
   ddev launch
   ```

1. **Im Redaktionsbackend einloggen**
   Was ist das BE Passwort?

1. **Git initialisieren und Remote Repository anbinden**
   ```sh
   git init --initial-branch=main
   git remote add origin https://git.gsb-itzbund.de/gsb11/sitepackages/<Remote Adresse zu deinem Mandanten-Site-Package Repository>
   git add .
   git commit -m "Initial commit"
   git push --set-upstream origin main
   ``````


<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[ddev-url]: https://ddev.readthedocs.io/en/stable/
[jira-backlog-url]: https://jira.powerofone.de/jira/secure/RapidBoard.jspa?rapidView=2924&projectKey=ITZBUNDPHP&view=planning&issueLimit=100
[jira-bug-url]: https://jira.powerofone.de/jira/secure/CreateIssue!default.jspa?pid=21636&issuetype=1
[jira-story-url]: https://jira.powerofone.de/jira/secure/CreateIssue.jspa?pid=21636&issuetype=10
[kickstarter-url]: https://git.gsb-itzbund.de/gsb11/extensions/gsb_sitepackage
[typo3-url]: https://get.typo3.org/
[typo3-licenses-url]: https://typo3.org/project/licenses
