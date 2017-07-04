> #### :warning: This article is FYI-only
>
> **Don't follow these directions manually!** Installation and configuration happens automatically when you run `composer install` or `composer update`.

## 1. Table of contents
<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [1. Table of contents](#1-table-of-contents)
- [2. TL,DR; all you need is three commands](#2-tldr-all-you-need-is-three-commands)
	- [2.1. Install and configure all quality gates](#21-install-and-configure-all-quality-gates)
	- [2.2. Update and configure all quality gates](#22-update-and-configure-all-quality-gates)
	- [2.3. Run all quality gates](#23-run-all-quality-gates)
- [3. Goals: enforce Drupal coding standards and execute e2e tests](#3-goals-enforce-drupal-coding-standards-and-execute-e2e-tests)
- [4. Installing `drupal-coder` and the (Behat) `drupal/drupal-extension`](#4-installing-drupal-coder-and-the-behat-drupaldrupal-extension)
- [5. Running everything with a single command](#5-running-everything-with-a-single-command)
	- [5.1. Drupal coding standards verification](#51-drupal-coding-standards-verification)
	- [5.2. E2E spec execution](#52-e2e-spec-execution)
	- [5.3. Javascript linting and unit test execution](#53-javascript-linting-and-unit-test-execution)
- [6. Initial results](#6-initial-results)
	- [6.1. Fixing the character limit warning](#61-fixing-the-character-limit-warning)
	- [6.2. Drupal "gotchas!" Fixing false positives](#62-drupal-gotchas-fixing-false-positives)
- [7. Results after coding standards fixes](#7-results-after-coding-standards-fixes)

<!-- /TOC -->

## 2. TL,DR; all you need is three commands

To execute all current (and future) quality gates, you only need three commands.

### 2.1. Install and configure all quality gates

```bash

$ composer run install
```

### 2.2. Update and configure all quality gates

```bash

$ composer run update
```

### 2.3. Run all quality gates

```bash

$ composer run test
```


## 3. Goals: enforce Drupal coding standards and execute e2e tests

We want to ensure all custom custom Drupal code meets Drupal Coding Standards, and we want to execute e2e (end-to-end) tests using Gherkin-style specs. Therefore we need:

* [`PHP_CodeSniffer`][phpcs-url] configured to detect code smells with the
    * `Drupal` sniffer for Drupal core, and
    * `DrupalPractice` for custom modules
* [Behat][behat-url] for functional and integration tests.

Luckily, there are some shortcuts we can take with Composer.

## 4. Installing `drupal-coder` and the (Behat) `drupal/drupal-extension`

Since Composer handles transitive dependencies, we can simply install [`drupal-coder`][drupal-coder-url] to enforce `Drupal` coding standards, and [`drupal-extension`][drupal-extension-url] for Behat and its dependencies, customized for Drupal.

```bash

$ composer require drupal/coder drupal/drupal-extension --dev
Using version ^8.2 for drupal/coder
Using version ^3.3 for drupal/drupal-extension
./composer.json has been updated
Loading composer repositories with package information
Updating dependencies (including require-dev)
Package operations: 35 installs, 0 updates, 0 removals
  - Installing symfony/event-dispatcher (v3.3.2): Loading from cache
  - Installing psr/container (1.0.0): Loading from cache
  - Installing symfony/dependency-injection (v3.3.2): Loading from cache
  - Installing symfony/process (v3.3.2): Loading from cache
  - Installing drupal/drupal-driver (v1.2.1): Loading from cache
  - Installing symfony/filesystem (v3.3.2): Loading from cache
  - Installing symfony/config (v3.3.2): Loading from cache
  - Installing symfony/css-selector (v3.3.2): Loading from cache
  - Installing behat/mink (v1.7.1): Loading from cache
  - Installing symfony/yaml (v3.3.2): Loading from cache
  - Installing symfony/polyfill-mbstring (v1.4.0): Loading from cache
  - Installing symfony/translation (v3.3.2): Loading from cache
  - Installing psr/log (1.0.2): Loading from cache
  - Installing symfony/debug (v3.3.2): Loading from cache
  - Installing symfony/console (v3.3.2): Loading from cache
  - Installing symfony/class-loader (v3.3.2): Loading from cache
  - Installing container-interop/container-interop (1.2.0): Loading from cache
  - Installing behat/transliterator (v1.2.0): Loading from cache
  - Installing behat/gherkin (v4.4.5): Loading from cache
  - Installing behat/behat (v3.3.1): Loading from cache
  - Installing behat/mink-extension (v2.2): Loading from cache
  - Installing instaclick/php-webdriver (1.4.5): Loading from cache
  - Installing behat/mink-selenium2-driver (v1.3.1): Loading from cache
  - Installing guzzlehttp/promises (v1.3.1): Loading from cache
  - Installing psr/http-message (1.0.1): Loading from cache
  - Installing guzzlehttp/psr7 (1.4.2): Loading from cache
  - Installing guzzlehttp/guzzle (6.3.0): Loading from cache
  - Installing symfony/dom-crawler (v3.3.2): Loading from cache
  - Installing symfony/browser-kit (v3.3.2): Loading from cache
  - Installing fabpot/goutte (v3.2.1): Loading from cache
  - Installing behat/mink-browserkit-driver (v1.3.2): Loading from cache
  - Installing behat/mink-goutte-driver (v1.2.1): Loading from cache
  - Installing drupal/drupal-extension (v3.3.0): Loading from cache
  - Installing squizlabs/php_codesniffer (2.9.1): Loading from cache
  - Installing drupal/coder (8.2.12): Loading from cache
symfony/event-dispatcher suggests installing symfony/http-kernel ()
symfony/dependency-injection suggests installing symfony/finder (For using double-star glob patterns or when GLOB_BRACE portability is required)
symfony/dependency-injection suggests installing symfony/expression-language (For using expressions in service container configuration)
symfony/dependency-injection suggests installing symfony/proxy-manager-bridge (Generate service proxies to lazy load them)
behat/mink suggests installing behat/mink-zombie-driver (fast and JS-enabled headless driver for any app (requires node.js))
symfony/class-loader suggests installing symfony/polyfill-apcu (For using ApcClassLoader on HHVM)
behat/behat suggests installing behat/symfony2-extension (for integration with Symfony2 web framework)
behat/behat suggests installing behat/yii-extension (for integration with Yii web framework)
Writing lock file
Generating autoload files

```

## 5. Running everything with a single command

```bash

$ composer run test
```

### 5.1. Drupal coding standards verification

That single command recursively traverses the `./sites/` directory and lints files with the following extensions against the Drupal coding standards:

1. `php`
2. `module`
3. `inc`
4. `install`
5. `test`
6. `profile`
7. `theme`
8. `css`
9. `info`
10. `txt`
11. `md`

### 5.2. E2E spec execution

It also executes all Behat specs in the `featues` directory.

### 5.3. Javascript linting and unit test execution

Finally, it lints custom Javascript with ESLint, and runs all `jest` tests.

## 6. Initial results

`composer run test` returns the following:

```bash

$ composer run test
> bin/phpcs --standard=Drupal --extensions=php,module,inc,install,test,profile,theme,css,info,txt,md ./sites

FILE: ...ers/v128477/Projects/github/drupal-spike/sites/example.sites.php
----------------------------------------------------------------------
FOUND 2 ERRORS AND 1 WARNING AFFECTING 3 LINES
----------------------------------------------------------------------
  7 | WARNING | Line exceeds 80 characters; contains 81 characters
 38 | ERROR   | Tags must be grouped together in a doc comment
 50 | ERROR   | Tags must be grouped together in a doc comment
----------------------------------------------------------------------

Time: 64ms; Memory: 6.25Mb

Script bin/phpcs --standard=Drupal --extensions=php,module,inc,install,test,profile,theme,css,info,txt,md ./sites handling the php-sniff event returned with error code 1

```

Event though `sites/example.sites.php` isn't "our" source code, let's fix it anyway to gain some experience.

### 6.1. Fixing the character limit warning

```php

// Shorten line 7 to 80 characters: replace "allows" with "lets"
7  * This file lets you to define a set of aliases that map hostnames, ports, and
```

### 6.2. Drupal "gotchas!" Fixing false positives
> #### :information_source: Ignoring rules selectively, inline
>
> Wrap code (and comments) with `@codingStandardsIgnoreStart` and `@codingStandardsIgnoreEnd`.

Drupal has custom API documentation annotations, so some will generate know errors. We can suppress those like this:

```php

38 * @codingStandardsIgnoreStart
39 * @code
40 * URL: http://dev.drupal.org
41 * $sites['dev.drupal.org'] = 'example.com';
42 *
43 * URL: http://localhost/example
44 * $sites['localhost.example'] = 'example.com';
45 *
46 * URL: http://localhost:8080/example
47 * $sites['8080.localhost.example'] = 'example.com';
48 *
49 * URL: http://www.drupal.org:8080/mysite/test/
50 * $sites['8080.www.drupal.org.mysite.test'] = 'example.com';
51 * @endcode
52 * @codingStandardsIgnoreEnd
```

## 7. Results after coding standards fixes

When we re-run our quality gates, we get the following:

```bash

$ composer run test
> bin/phpcs --standard=Drupal --colors --extensions=php,module,inc,install,test,profile,theme,css,info,txt,md ./sites
> bin/behat
No scenarios
No steps
0m0.06s (15.70Mb)
> npm test

> drupal-spike@1.0.0 pretest /Users/v128477/Projects/github/drupal-spike
> eslint . --fix


> drupal-spike@1.0.0 test /Users/v128477/Projects/github/drupal-spike
> jest --config=jest.config.json

No tests found
In /Users/v128477/Projects/github/drupal-spike
  73 files checked.
  testMatch: **/__tests__/**/*.js?(x),**/?(*.)(spec|test).js?(x) - 0 matches
  testPathIgnorePatterns: /node_modules/ - 73 matches
Pattern: "" - 0 matches
```

Success!

[behat-url]: http://behat.org/en/latest/
[drupal-coder-url]: https://www.drupal.org/project/coder
[drupal-extension-url]: http://behat-drupal-extension.readthedocs.io/en/3.1/
[phpcs-url]: https://github.com/squizlabs/PHP_CodeSniffer
