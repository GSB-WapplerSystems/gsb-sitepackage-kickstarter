<!-- PROJECT SHIELDS -->
[![TYPO3 12](https://img.shields.io/badge/TYPO3-12-orange.svg)](https://get.typo3.org/version/12)

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://git.gsb-itzbund.de/gsb11extensions/gsb_core">
    <img src="https://produkt.gsb.bund.de/SiteGlobals/Frontend/Images/logo.png?__blob=normal&v=1" alt="Logo" width="300">
  </a>

<h3 align="center">GSB&nbsp;11 Sitepackage Kickstarter</h3>

  <p align="center">
    Jumpstart your GSB&nbsp;11 powered tenant development.
    <br>
    <br>
    <a href="https://demo.gsb-itzbund.de/">See the Demo</a>
    ·
    
    ·
    <br>
    <small><small>(you'll need a username & password)</small></small>
  </p>
</div>


## About
The **GSB Sitepackage Kickstarter** will help you to get started with GSB&nbsp;11 tenant development. After completing the steps below, you will have an local development environment with sample content up and running. You will be able to commit your tenant configuration and development to your tenant GitLab repository.

## Tenant Factsheet
Please have a first look into the [Tenant Factsheet](https://git.gsb-itzbund.de/gsb11/extensions/gsb_sitepackage/-/blob/main/FACTSHEET.md) upfront and use it as a reference for all questions regarding your tenant GSB 11 project.

## Prerequisites
You need a few things upfront:

- [ddev][ddev-url] installed on your computer
- [composer][composer-url] installed on your computer
- Login details (Username, Passwort) to GSB&nbsp;11 GitLab
- Deploytoken (Username, Passwort) to GSB&nbsp;11 GitLab
- [SSH key setup][gitlab-ssh-url] to communicate with GitLab
- Git remote address for your own tenant sitepackage git repository


## Installation

---
**NOTE**

We use Linux and macOS in our team, so the Windows setup may not work without errors.

If you are developing on Windows, use ddev in WSL2 and enter the following commands in the Linux shell.

If you notice an error, please [contribute](#contribute) your solution.

---

Follow the steps to set up a GSB&nbsp;11 website with this sitepackage as a composer root package.

1. **Authenticate with GSB&nbsp;11 GitLab**
   ```sh
   composer config -g gitlab-domains git.gsb-itzbund.de && \
   composer config -g repositories.63 composer https://git.gsb-itzbund.de/api/v4/group/63/-/packages/composer/
   ```
   Set user and password
   ```sh
   composer config -g gitlab-token.git.gsb-itzbund.de <USER> <PASSWORD>
   ```

1. **Create GSB&nbsp;11 project**
   ```sh
   composer create-project itzbund/gsb-sitepackage:dev-main gsb11-mandant && cd gsb11-mandant
   ```

1. **Start local development environment**
   ```sh
   ddev start
   ```

1. **Install GSB&nbsp;11**
   ```sh
   ddev exec cp .composer/vendor/typo3/cms-install/Resources/Private/FolderStructureTemplateFiles/root-htaccess .build/public/.htaccess && \
   ddev exec .composer/bin/typo3 setup --force \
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
    > NOTICE: Please use a secure passwort

1. **Install extensions**
   ```sh
   ddev exec .composer/bin/typo3 extension:setup
   ddev composer remove itzbund/gsb-distribution
   ```
   > NOTICE: You can remove the Distribution Extension. The dummy content (page tree and files) is already loaded. The extension is now obsolete.

1. **Launch project**
   ```sh
   ddev launch
   ```
1. **Loggin Beckend**

   visit https://gsb-sitepackage.ddev.site/typo3 in yout browser
   or use the
   ```sh
   ddev launch /typo3
   ```
   > NOTICE: You defined Username and Password in step 4.

1. **Initialize Git and add remote repository**
   ```sh
   git init --initial-branch=main
   git remote add origin https://git.gsb-itzbund.de/gsb11/sitepackages/<NAME OF YOUR TENANT SITEPACKAGE REPOSITORY>
   git add .
   git commit -m "Initial commit"
   git push --set-upstream origin main
   ``````

1. **Configure your GSB&nbsp;11 tenant** 🚀

<!--
1. **Login into the editor backend**
TBD
add Password
1. **Remove extensions you don't need**
TBD
1. **Configure your GSB**
TBD
-->

## Contribute
As with TYPO3, we encourage you to join the project by submitting changes. Development of the GSB&nbsp;11 happens mainly in the GSB&nbsp;11 TYPO3 extensions.

To get started, have a look at our [detailed contribution walkthrough](https://git.gsb-itzbund.de/gsb11/extensions/gitlab-profile/-/blob/main/CONTRIBUTING.md).


<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[composer-url]: https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos
[ddev-url]: https://ddev.readthedocs.io/en/stable/
[gitlab-ssh-url]: https://docs.gitlab.com/ee/user/ssh.html
