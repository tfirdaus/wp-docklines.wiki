You can use Docker images from **WP-Docklines** collection in your Gitlab CI configuration. Below is an example of a Gitlab CI configuration to test your plugin or theme on PHP 7.3 and PHP 7.4 using PHPUnit and validate the code standard using PHP Code Sniffer (PHPCS) combined with the [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards).

```yml
## .gitlab-ci.yml

stages:
  - test

variables:
  GIT_SUBMODULE_STRATEGY: recursive
  MYSQL_DATABASE: 'wordpress_tests'
  MYSQL_USER: 'wp'
  MYSQL_PASSWORD: 'wp'
  MYSQL_ROOT_PASSWORD: 'root'

# Cache libraries in between jobs
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - vendor/

# Test Stage

test:php73:
  stage: PHP 7.3
  image: tfirdaus/wp-docklines:php7.3-fpm-alpine
  services:
    - mysql:5.6
  before_script:
    - composer install
  script:
    ## Run PHPCS
    - vendor/bin/phpcs

    ## Setup WordPress installation and test library
    - bash bin/install-wp-tests.sh wordpress_tests root root 127.0.0.1 latest true

    ## Run PHPUnit
    - vendor/bin/phpunit
  only:
    - merge_requests

# Test Stage
test:php74:
  stage: PHP 7.4
  image: tfirdaus/wp-docklines:php7.4-fpm-alpine
  services:
    - mysql:5.6
  before_script:
    - composer install
  script:
    ## Run PHPCS
    - vendor/bin/phpcs
          
    ## Setup WordPress installation and test library
    - bash bin/install-wp-tests.sh wordpress_tests root root 127.0.0.1 latest true

    ## Run PHPUnit
    - vendor/bin/phpunit
  only:
    - merge_requests
```

## References

- [Getting Started with Gitlab CI](https://docs.gitlab.com/ee/ci/quick_start/)
- [Gitlab CI Templates & Examples](https://gitlab.com/gitlab-org/gitlab/tree/master/lib/gitlab/ci/templates)
