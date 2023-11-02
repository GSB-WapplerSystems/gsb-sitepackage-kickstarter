## Installation

The following steps set up a TYPO3 website using this package as a composer root package.

1. **Authenticate**
   ```sh
   composer config -g gitlab-domains git.gsb-itzbund.de
   composer config -g repositories.6 composer https://git.gsb-itzbund.de/api/v4/group/6/-/packages/composer/
   composer config -g gitlab-token.git.gsb-itzbund.de <user> <password>
   ```

1. **Get source code**
   ```sh
   composer create-project itzbund/gsb-sitepackage gsb11-01 && cd gsb11-01
   ```

1. **Start local ddev**
   ```sh
   ddev start
   composer update
   ```

1. **Setup TYPO3**
   ```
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

1. **Setup extensions**
   ```
   ddev exec .build/bin/typo3 extension:setup
   ddev composer remove itzbund/gsb-distribution
   ```
   > NOTE: We remove the distribution since the page tree and assets have been loaded by setting up the extensions.

1. **Copy `htaccess`**
   ```
   ddev exec cp .build/vendor/typo3/cms-install/Resources/Private/FolderStructureTemplateFiles/root-htaccess .build/public/.htaccess
   ```

1. **Activate the Frontend**
   ```sh
   ddev npm --prefix .build/vendor/itzbund/gsb-frontend/Build install && \
   ddev npm --prefix .build/vendor/itzbund/gsb-frontend/Build run build && \
   ddev exec rm -R .build/public/_assets && \ 
   ddev composer install
   ```
