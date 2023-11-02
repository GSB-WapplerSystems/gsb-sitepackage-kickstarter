## Installation

The following steps set up a TYPO3 website using this package as a composer root package.

1. **Authenticate**
   ```sh
   composer config -g gitlab-domains git.gsb-itzbund.de
   composer config -g repositories.6 composer https://git.gsb-itzbund.de/api/v4/group/6/-/packages/composer/
   composer config -g gitlab-token.git.gsb-itzbund.de <user> <password>
   ```

1. **Get source code**
   ```
   composer create-project itzbund/gsb-sitepackage gsb11-01 && cd gsb11-01 && composer update
   ```

