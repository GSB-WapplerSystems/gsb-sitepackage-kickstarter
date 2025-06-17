<!--
SPDX-FileCopyrightText: 2024 Bundesrepublik Deutschland, vertreten durch das BMI/ITZBund

SPDX-License-Identifier: GPL-3.0-or-later
-->

<!-- PROJECT SHIELDS -->
[![TYPO3 12](https://img.shields.io/badge/TYPO3-12-orange.svg)](https://get.typo3.org/version/12)

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb-sitepackage-kickstarter">
    <img src="https://www.itzbund.de/SiteGlobals/Frontend/Images/logo.svg?__blob=normal&v=18" alt="Logo" width="300">
  </a>
  <p align="center">
    Jumpstart your GSB11 powered tenant development.
  </p>
</div>

# GSB11 Sitepackage Kickstarter

The **GSB11 Sitepackage Kickstarter** will help you to get started with GSB11 tenant development. After completing the steps below, you will have a local development environment with sample content up and running. You will be able to commit your tenant configuration and development to your tenant GitLab repository.

## What do I get?

The purpose of the GSB11 Sitepackage Kickstarter is to provide developers with an easy entry into tenant development according to Option 2. See [Tenant Factsheet](https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb-sitepackage-kickstarter/-/blob/main/FACTSHEET.md).

Included after a successful setup are the core components of GSB11:

- Basic configuration and core development components (gsb-core)
- Accessibility improvements through a11y_backend
- Enhanced user management and security adjustments (gsb-feusermanagement)
- Prevention of phishing by removing metadata when uploading files (gsb-metadata-cleaner)
- Display of favorites on the dashboard through gsb-widgets
- the Accesable frontent without the federal style guide gsb_public_frontend

## What is missing?

The frontend according to the federal style guide (gsb_private_frontend) is not published and is only accessible to authorities. Access can be requested at <https://produkt.gsb.bund.de/kontakt>. Pre-filled pages with showcases on how certain content is managed gsb_destribution.

## Tenant Factsheet

Please have a first look into the [Tenant Factsheet](https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb-sitepackage-kickstarter/-/blob/main/FACTSHEET.md) upfront and use it as a reference for all questions regarding your tenant GSB11 project.

## Prerequisites

You need a few things upfront:

- [ddev][ddev-url] installed on your computer
- php version 8.2 installed on your computer including the [required extensions][typo3-requirements-url]
- [composer][composer-url] installed on your computer
- Login details (Username, Password) to OpenCoDE

## Preparation

1. **Authenticate with OpenCoDE**

   ```sh
   composer config -g gitlab-domains gitlab.opencode.de
   composer config -g repositories.gsb-sitepackage vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb-sitepackage-kickstarter.git
   composer config -g repositories.a11y-backend vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/a11y_backend.git
   composer config -g repositories.captainhook-hooks vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/captainhook-hooks.git
   composer config -g repositories.gsb-core vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb_core.git
   composer config -g repositories.gsb-feusermanagement vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb_feusermanagement.git
   composer config -g repositories.gsb-metadata-cleaner vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb_metadata_cleaner.git
   composer config -g repositories.gsb-widgets vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb_widgets.git
   composer config -g repositories.itzbund_mandatory vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/itzbund_mandatory.git
   composer config -g repositories.gsb_solr vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb_solr.git
   composer config -g repositories.gsb_clustered_caching vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb_clustered_caching.git
   composer config -g repositories.gsb-csp vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb-csp.git
   composer config -g repositories.gsb-ngninx-proxy vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb-ngninx-proxy.git
   composer config -g repositories.siteconfig_impexp vcs https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/siteconfig_impexp.git

   ```

   Set user and password (use your personal access token as password)

   ```sh
   composer config -g gitlab-token.gitlab.opencode.de <PASSWORD>
   ```

## Installation

> **NOTE**
>
> - We use Linux and macOS in our team, so the Windows setup may not work without errors.
>
> - If you are developing on Windows, use ddev in WSL2 and enter the following commands in the Linux shell.
>
> - If you notice an error, please [contribute](#contribute) your solution.

Follow the steps to set up a GSB11 website with this sitepackage as a composer root package.

1. **Create GSB11 project**

   ```sh
   git clone https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gsb-sitepackage-kickstarter.git gsb11-mandant && cd gsb11-mandant
   ```

   **If this command fails, try this workaround.**

    ```sh
   cd gsb11-mandant
   composer config --unset repositories.63
   rm composer.lock
   composer install
   
   ```

   **OR**
   remove the folowing from the composer.json

      ```json
       "repositories": {
            "63": {
                "type": "composer",
                "url": "https://git.gsb-itzbund.de/api/v4/group/63/-/packages/composer/packages.json"
            }
        }
   ```

    than run composer install

1. **Start local development environment**

   ```sh
   ddev start
   ```

1. **Install GSB11**

   ```sh
   ddev exec cp vendor/typo3/cms-install/Resources/Private/FolderStructureTemplateFiles/root-htaccess .build/public/.htaccess && \
   ddev exec vendor/bin/typo3 setup --force \
   --no-interaction \
   --server-type=apache \
   --driver=mysqli \
   --username=db \
   --password=db \
   --port=3306 \
   --host=db \
   --dbname=db \
   --admin-username=admin \
   --admin-user-password=Pas§§wor1 \
   --admin-email='' \
   --project-name="GSB11" \
   --create-site="https://gsb-sitepackage.ddev.site"
   ```

   > **NOTE**
   >
   > This configuration is used exclusively in the local development environment.
   > **The configuration is discarded in the deployment process!**
   > Please use a secure password

1. **Install extensions**

   ```sh
   ddev exec vendor/bin/typo3 extension:setup
   ```

1. **Launch project**

   ```sh
   ddev launch
   ```

you may need to configure $GLOBALS['TYPO3_CONF_VARS']['SYS']['trustedHostsPattern'] to gsb-sitepackage.ddev.site

1. **Login Backend**

   Visit <https://gsb-sitepackage.ddev.site/typo3> in your browser
   or use the

   ```sh
   ddev launch /typo3
   ```

   > NOTE
   >
   > You defined Username and Password in step 4 "Install GSB11".

1. **GSB11 GitLab only! Initialize Git and add remote repository**

   ```sh
   git init --initial-branch=main
   git remote add origin https://git.gsb-itzbund.de/gsb11/sitepackages/<NAME OF YOUR TENANT SITEPACKAGE REPOSITORY>
   git add .
   git commit -m "Initial commit"
   git push --set-upstream origin main
   ```

1. **Configure your GSB11 tenant** 🚀

<!--
1. **Login into the editor backend**
TBD
add Password
1. **Remove extensions you don't need**
TBD
1. **Configure your GSB**
TBD
-->

## Additional details

For further information, please refer to the readmes of the extensions. A list of available extensions is included in the Mandate Factsheet.

### Development

Explanations about caching in GSB11 and the CI/CD pipelines in development are stored in the GSB11 GitLab documentation project.

To successfully release a mandate version of GSB11, the site package must be developed with trunk-based development, with `main` being the standard branch. A merge into `release` triggers a stable release. The branches `main` and `release` are mandatory.

## Contribute

As with TYPO3, we encourage you to join the project by submitting changes. Development of the GSB11 happens mainly in the GSB11 TYPO3 extensions.

To get started, have a look at our [detailed contribution walkthrough](https://gitlab.opencode.de/bmi/government-site-builder-11/extensions/gitlab-profile/-/blob/main/CONTRIBUTING.md).

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[composer-url]: https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos
[ddev-url]: https://ddev.readthedocs.io/en/stable/
[typo3-requirements-url]: https://get.typo3.org/version/12#system-requirements
