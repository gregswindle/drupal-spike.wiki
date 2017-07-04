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

Running the following command verifies Behat installation:

```bash
$ bin/behat -di
default | [Given|*] I am an anonymous user
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertAnonymousUser()`

default | [Given|*] I am not logged in
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertAnonymousUser()`

default | [Given|*] I am logged in as a user with the :role role(s)
        | Creates and authenticates a user with the given role(s).
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertAuthenticatedByRole()`

default | [Given|*] I am logged in as a/an :role
        | Creates and authenticates a user with the given role(s).
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertAuthenticatedByRole()`

default | [Given|*] I am logged in as a user with the :role role(s) and I have the following fields:
        | Creates and authenticates a user with the given role(s) and given fields.
        | | field_user_name     | John  |
        | | field_user_surname  | Smith |
        | | ...                 | ...   |
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertAuthenticatedByRoleWithGivenFields()`

default | [Given|*] I am logged in as :name
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertLoggedInByName()`

default | [Given|*] I am logged in as a user with the :permissions permission(s)
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertLoggedInWithPermissions()`

default | [Then|*] I should see (the text ):text in the :rowText row
        | Find text in a table row containing given text.
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertTextInTableRow()`

default | [Then|*] I should not see (the text ):text in the :rowText row
        | Asset text not in a table row containing given text.
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertTextNotInTableRow()`

default | [Given|*] I click :link in the :rowText row
        | Attempts to find a link in a table row containing giving text. This is for
        | administrative pages such as the administer content types screen found at
        | `admin/structure/types`.
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertClickInTableRow()`

default | [Then|*] I (should )see the :link in the :rowText row
        | Attempts to find a link in a table row containing giving text. This is for
        | administrative pages such as the administer content types screen found at
        | `admin/structure/types`.
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertClickInTableRow()`

default | [Given|*] the cache has been cleared
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertCacheClear()`

default | [Given|*] I run cron
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertCron()`

default | [Given|*] I am viewing a/an :type (content )with the title :title
        | Creates content of the given type.
        | at `Drupal\DrupalExtension\Context\DrupalContext::createNode()`

default | [Given|*] a/an :type (content )with the title :title
        | Creates content of the given type.
        | at `Drupal\DrupalExtension\Context\DrupalContext::createNode()`

default | [Given|*] I am viewing my :type (content )with the title :title
        | Creates content authored by the current user.
        | at `Drupal\DrupalExtension\Context\DrupalContext::createMyNode()`

default | [Given|*] :type content:
        | Creates content of a given type provided in the form:
        | | title    | author     | status | created           |
        | | My title | Joe Editor | 1      | 2014-10-17 8:00am |
        | | ...      | ...        | ...    | ...               |
        | at `Drupal\DrupalExtension\Context\DrupalContext::createNodes()`

default | [Given|*] I am viewing a/an :type( content):
        | Creates content of the given type, provided in the form:
        | | title     | My node        |
        | | Field One | My field value |
        | | author    | Joe Editor     |
        | | status    | 1              |
        | | ...       | ...            |
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertViewingNode()`

default | [Then|*] I should be able to edit a/an :type( content)
        | Asserts that a given content type is editable.
        | at `Drupal\DrupalExtension\Context\DrupalContext::assertEditNodeOfType()`

default | [Given|*] I am viewing a/an :vocabulary term with the name :name
        | Creates a term on an existing vocabulary.
        | at `Drupal\DrupalExtension\Context\DrupalContext::createTerm()`

default | [Given|*] a/an :vocabulary term with the name :name
        | Creates a term on an existing vocabulary.
        | at `Drupal\DrupalExtension\Context\DrupalContext::createTerm()`

default | [Given|*] users:
        | Creates multiple users.
        | Provide user data in the following format:
        | | name     | mail         | roles        |
        | | user foo | foo@bar.com  | role1, role2 |
        | at `Drupal\DrupalExtension\Context\DrupalContext::createUsers()`

default | [Given|*] :vocabulary terms:
        | Creates one or more terms on an existing vocabulary.
        | Provide term data in the following format:
        | | name  | parent | description | weight | taxonomy_field_image |
        | | Snook | Fish   | Marine fish | 10     | snook-123.jpg        |
        | | ...   | ...    | ...         | ...    | ...                  |
        | Only the 'name' field is required.
        | at `Drupal\DrupalExtension\Context\DrupalContext::createTerms()`

default | [Given|*] the/these (following )languages are available:
        | Creates one or more languages.
        | 
        | Provide language data in the following format:
        | | langcode |
        | | en       |
        | | fr       |
        | 
        |   The table listing languages by their ISO code.
        | at `Drupal\DrupalExtension\Context\DrupalContext::createLanguages()`

default | [Then|*] (I )break
        | Pauses the scenario until the user presses a key. Useful when debugging a scenario.
        | at `Drupal\DrupalExtension\Context\DrupalContext::iPutABreakpoint()`

default | [Given|*] I am at :path
        | Visit a given path, and additionally check for HTTP response code 200.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertAtPath()`

default | [When|*] I visit :path
        | Visit a given path, and additionally check for HTTP response code 200.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertAtPath()`

default | [When|*] I click :link
        | at `Drupal\DrupalExtension\Context\MinkContext::assertClick()`

default | [Given|*] for :field I enter :value
        | at `Drupal\DrupalExtension\Context\MinkContext::assertEnterField()`

default | [Given|*] I enter :value for :field
        | at `Drupal\DrupalExtension\Context\MinkContext::assertEnterField()`

default | [Given|*] I wait for AJAX to finish
        | Wait for AJAX to finish.
        | at `Drupal\DrupalExtension\Context\MinkContext::iWaitForAjaxToFinish()`

default | [When|*] /^(?:|I )press "(?P<button>(?:[^"]|\\")*)"$/
        | Presses button with specified id|name|title|alt|value
        | Example: When I press "Log In"
        | Example: And I press "Log In"
        | at `Drupal\DrupalExtension\Context\MinkContext::pressButton()`

default | [When|*] I press the :button button
        | Presses button with specified id|name|title|alt|value.
        | at `Drupal\DrupalExtension\Context\MinkContext::pressButton()`

default | [Given|*] I press the :char key in the :field field
        | at `Drupal\DrupalExtension\Context\MinkContext::pressKey()`

default | [Then|*] I should see the link :link
        | at `Drupal\DrupalExtension\Context\MinkContext::assertLinkVisible()`

default | [Then|*] I should not see the link :link
        | Links are not loaded on the page.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotLinkVisible()`

default | [Then|*] I should not visibly see the link :link
        | Links are loaded but not visually visible (e.g they have display: hidden applied).
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotLinkVisuallyVisible()`

default | [Then|*] I (should )see the heading :heading
        | at `Drupal\DrupalExtension\Context\MinkContext::assertHeading()`

default | [Then|*] I (should )not see the heading :heading
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotHeading()`

default | [Then|*] I (should ) see the button :button
        | at `Drupal\DrupalExtension\Context\MinkContext::assertButton()`

default | [Then|*] I (should ) see the :button button
        | at `Drupal\DrupalExtension\Context\MinkContext::assertButton()`

default | [Then|*] I should not see the button :button
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotButton()`

default | [Then|*] I should not see the :button button
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotButton()`

default | [When|*] I follow/click :link in the :region( region)
        |   If region or link within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertRegionLinkFollow()`

default | [Given|*] I press :button in the :region( region)
        | Checks, if a button with id|name|title|alt|value exists or not and pressess the same
        | 
        | 
        |   string The id|name|title|alt|value of the button to be pressed
        | 
        |   string The region in which the button should be pressed
        | 
        |   If region or button within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertRegionPressButton()`

default | [Given|*] I fill in :value for :field in the :region( region)
        | Fills in a form field with id|name|title|alt|value in the specified region.
        | 
        | 
        | 
        |   If region cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::regionFillField()`

default | [Given|*] I fill in :field with :value in the :region( region)
        | Fills in a form field with id|name|title|alt|value in the specified region.
        | 
        | 
        | 
        |   If region cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::regionFillField()`

default | [Then|*] I should see the heading :heading in the :region( region)
        | Find a heading in a specific region.
        | 
        | 
        | 
        |   If region or header within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertRegionHeading()`

default | [Then|*] I should see the :heading heading in the :region( region)
        | Find a heading in a specific region.
        | 
        | 
        | 
        |   If region or header within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertRegionHeading()`

default | [Then|*] I should see the link :link in the :region( region)
        |   If region or link within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertLinkRegion()`

default | [Then|*] I should not see the link :link in the :region( region)
        |   If region or link within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotLinkRegion()`

default | [Then|*] I should see( the text) :text in the :region( region)
        |   If region or text within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertRegionText()`

default | [Then|*] I should not see( the text) :text in the :region( region)
        |   If region or text within it cannot be found.
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotRegionText()`

default | [Then|*] I (should )see the text :text
        | at `Drupal\DrupalExtension\Context\MinkContext::assertTextVisible()`

default | [Then|*] I should not see the text :text
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotTextVisible()`

default | [Then|*] I should get a :code HTTP response
        | at `Drupal\DrupalExtension\Context\MinkContext::assertHttpResponse()`

default | [Then|*] I should not get a :code HTTP response
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNotHttpResponse()`

default | [Given|*] I check the box :checkbox
        | at `Drupal\DrupalExtension\Context\MinkContext::assertCheckBox()`

default | [Given|*] I uncheck the box :checkbox
        | at `Drupal\DrupalExtension\Context\MinkContext::assertUncheckBox()`

default | [When|*] I select the radio button :label with the id :id
        | at `Drupal\DrupalExtension\Context\MinkContext::assertSelectRadioById()`

default | [When|*] I select the radio button :label
        | at `Drupal\DrupalExtension\Context\MinkContext::assertSelectRadioById()`

default | [Given|*] /^(?:|I )am on (?:|the )homepage$/
        | Opens homepage
        | Example: Given I am on "/"
        | Example: When I go to "/"
        | Example: And I go to "/"
        | at `Drupal\DrupalExtension\Context\MinkContext::iAmOnHomepage()`

default | [When|*] /^(?:|I )go to (?:|the )homepage$/
        | Opens homepage
        | Example: Given I am on "/"
        | Example: When I go to "/"
        | Example: And I go to "/"
        | at `Drupal\DrupalExtension\Context\MinkContext::iAmOnHomepage()`

default | [Given|*] /^(?:|I )am on "(?P<page>[^"]+)"$/
        | Opens specified page
        | Example: Given I am on "http://batman.com"
        | Example: And I am on "/articles/isBatmanBruceWayne"
        | Example: When I go to "/articles/isBatmanBruceWayne"
        | at `Drupal\DrupalExtension\Context\MinkContext::visit()`

default | [When|*] /^(?:|I )go to "(?P<page>[^"]+)"$/
        | Opens specified page
        | Example: Given I am on "http://batman.com"
        | Example: And I am on "/articles/isBatmanBruceWayne"
        | Example: When I go to "/articles/isBatmanBruceWayne"
        | at `Drupal\DrupalExtension\Context\MinkContext::visit()`

default | [When|*] /^(?:|I )reload the page$/
        | Reloads current page
        | Example: When I reload the page
        | Example: And I reload the page
        | at `Drupal\DrupalExtension\Context\MinkContext::reload()`

default | [When|*] /^(?:|I )move backward one page$/
        | Moves backward one page in history
        | Example: When I move backward one page
        | at `Drupal\DrupalExtension\Context\MinkContext::back()`

default | [When|*] /^(?:|I )move forward one page$/
        | Moves forward one page in history
        | Example: And I move forward one page
        | at `Drupal\DrupalExtension\Context\MinkContext::forward()`

default | [When|*] /^(?:|I )follow "(?P<link>(?:[^"]|\\")*)"$/
        | Clicks link with specified id|title|alt|text
        | Example: When I follow "Log In"
        | Example: And I follow "Log In"
        | at `Drupal\DrupalExtension\Context\MinkContext::clickLink()`

default | [When|*] /^(?:|I )fill in "(?P<field>(?:[^"]|\\")*)" with "(?P<value>(?:[^"]|\\")*)"$/
        | Fills in form field with specified id|name|label|value
        | Example: When I fill in "username" with: "bwayne"
        | Example: And I fill in "bwayne" for "username"
        | at `Drupal\DrupalExtension\Context\MinkContext::fillField()`

default | [When|*] /^(?:|I )fill in "(?P<field>(?:[^"]|\\")*)" with:$/
        | Fills in form field with specified id|name|label|value
        | Example: When I fill in "username" with: "bwayne"
        | Example: And I fill in "bwayne" for "username"
        | at `Drupal\DrupalExtension\Context\MinkContext::fillField()`

default | [When|*] /^(?:|I )fill in "(?P<value>(?:[^"]|\\")*)" for "(?P<field>(?:[^"]|\\")*)"$/
        | Fills in form field with specified id|name|label|value
        | Example: When I fill in "username" with: "bwayne"
        | Example: And I fill in "bwayne" for "username"
        | at `Drupal\DrupalExtension\Context\MinkContext::fillField()`

default | [When|*] /^(?:|I )fill in the following:$/
        | Fills in form fields with provided table
        | Example: When I fill in the following"
        |              | username | bruceWayne |
        |              | password | iLoveBats123 |
        | Example: And I fill in the following"
        |              | username | bruceWayne |
        |              | password | iLoveBats123 |
        | at `Drupal\DrupalExtension\Context\MinkContext::fillFields()`

default | [When|*] /^(?:|I )select "(?P<option>(?:[^"]|\\")*)" from "(?P<select>(?:[^"]|\\")*)"$/
        | Selects option in select field with specified id|name|label|value
        | Example: When I select "Bats" from "user_fears"
        | Example: And I select "Bats" from "user_fears"
        | at `Drupal\DrupalExtension\Context\MinkContext::selectOption()`

default | [When|*] /^(?:|I )additionally select "(?P<option>(?:[^"]|\\")*)" from "(?P<select>(?:[^"]|\\")*)"$/
        | Selects additional option in select field with specified id|name|label|value
        | Example: When I additionally select "Deceased" from "parents_alive_status"
        | Example: And I additionally select "Deceased" from "parents_alive_status"
        | at `Drupal\DrupalExtension\Context\MinkContext::additionallySelectOption()`

default | [When|*] /^(?:|I )check "(?P<option>(?:[^"]|\\")*)"$/
        | Checks checkbox with specified id|name|label|value
        | Example: When I check "Pearl Necklace" from "itemsClaimed"
        | Example: And I check "Pearl Necklace" from "itemsClaimed"
        | at `Drupal\DrupalExtension\Context\MinkContext::checkOption()`

default | [When|*] /^(?:|I )uncheck "(?P<option>(?:[^"]|\\")*)"$/
        | Unchecks checkbox with specified id|name|label|value
        | Example: When I uncheck "Broadway Plays" from "hobbies"
        | Example: And I uncheck "Broadway Plays" from "hobbies"
        | at `Drupal\DrupalExtension\Context\MinkContext::uncheckOption()`

default | [When|*] /^(?:|I )attach the file "(?P<path>[^"]*)" to "(?P<field>(?:[^"]|\\")*)"$/
        | Attaches file to field with specified id|name|label|value
        | Example: When I attach "bwayne_profile.png" to "profileImageUpload"
        | Example: And I attach "bwayne_profile.png" to "profileImageUpload"
        | at `Drupal\DrupalExtension\Context\MinkContext::attachFileToField()`

default | [Then|*] /^(?:|I )should be on "(?P<page>[^"]+)"$/
        | Checks, that current page PATH is equal to specified
        | Example: Then I should be on "/"
        | Example: And I should be on "/bats"
        | Example: And I should be on "http://google.com"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertPageAddress()`

default | [Then|*] /^(?:|I )should be on (?:|the )homepage$/
        | Checks, that current page is the homepage
        | Example: Then I should be on the homepage
        | Example: And I should be on the homepage
        | at `Drupal\DrupalExtension\Context\MinkContext::assertHomepage()`

default | [Then|*] /^the (?i)url(?-i) should match (?P<pattern>"(?:[^"]|\\")*")$/
        | Checks, that current page PATH matches regular expression
        | Example: Then the url should match "superman is dead"
        | Example: Then the uri should match "log in"
        | Example: And the url should match "log in"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertUrlRegExp()`

default | [Then|*] /^the response status code should be (?P<code>\d+)$/
        | Checks, that current page response status is equal to specified
        | Example: Then the response status code should be 200
        | Example: And the response status code should be 400
        | at `Drupal\DrupalExtension\Context\MinkContext::assertResponseStatus()`

default | [Then|*] /^the response status code should not be (?P<code>\d+)$/
        | Checks, that current page response status is not equal to specified
        | Example: Then the response status code should not be 501
        | Example: And the response status code should not be 404
        | at `Drupal\DrupalExtension\Context\MinkContext::assertResponseStatusIsNot()`

default | [Then|*] /^(?:|I )should see "(?P<text>(?:[^"]|\\")*)"$/
        | Checks, that page contains specified text
        | Example: Then I should see "Who is the Batman?"
        | Example: And I should see "Who is the Batman?"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertPageContainsText()`

default | [Then|*] /^(?:|I )should not see "(?P<text>(?:[^"]|\\")*)"$/
        | Checks, that page doesn't contain specified text
        | Example: Then I should not see "Batman is Bruce Wayne"
        | Example: And I should not see "Batman is Bruce Wayne"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertPageNotContainsText()`

default | [Then|*] /^(?:|I )should see text matching (?P<pattern>"(?:[^"]|\\")*")$/
        | Checks, that page contains text matching specified pattern
        | Example: Then I should see text matching "Batman, the vigilante"
        | Example: And I should not see "Batman, the vigilante"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertPageMatchesText()`

default | [Then|*] /^(?:|I )should not see text matching (?P<pattern>"(?:[^"]|\\")*")$/
        | Checks, that page doesn't contain text matching specified pattern
        | Example: Then I should see text matching "Bruce Wayne, the vigilante"
        | Example: And I should not see "Bruce Wayne, the vigilante"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertPageNotMatchesText()`

default | [Then|*] /^the response should contain "(?P<text>(?:[^"]|\\")*)"$/
        | Checks, that HTML response contains specified string
        | Example: Then the response should contain "Batman is the hero Gotham deserves."
        | Example: And the response should contain "Batman is the hero Gotham deserves."
        | at `Drupal\DrupalExtension\Context\MinkContext::assertResponseContains()`

default | [Then|*] /^the response should not contain "(?P<text>(?:[^"]|\\")*)"$/
        | Checks, that HTML response doesn't contain specified string
        | Example: Then the response should not contain "Bruce Wayne is a billionaire, play-boy, vigilante."
        | Example: And the response should not contain "Bruce Wayne is a billionaire, play-boy, vigilante."
        | at `Drupal\DrupalExtension\Context\MinkContext::assertResponseNotContains()`

default | [Then|*] /^(?:|I )should see "(?P<text>(?:[^"]|\\")*)" in the "(?P<element>[^"]*)" element$/
        | Checks, that element with specified CSS contains specified text
        | Example: Then I should see "Batman" in the "heroes_list" element
        | Example: And I should see "Batman" in the "heroes_list" element
        | at `Drupal\DrupalExtension\Context\MinkContext::assertElementContainsText()`

default | [Then|*] /^(?:|I )should not see "(?P<text>(?:[^"]|\\")*)" in the "(?P<element>[^"]*)" element$/
        | Checks, that element with specified CSS doesn't contain specified text
        | Example: Then I should not see "Bruce Wayne" in the "heroes_alter_egos" element
        | Example: And I should not see "Bruce Wayne" in the "heroes_alter_egos" element
        | at `Drupal\DrupalExtension\Context\MinkContext::assertElementNotContainsText()`

default | [Then|*] /^the "(?P<element>[^"]*)" element should contain "(?P<value>(?:[^"]|\\")*)"$/
        | Checks, that element with specified CSS contains specified HTML
        | Example: Then the "body" element should contain "style=\"color:black;\""
        | Example: And the "body" element should contain "style=\"color:black;\""
        | at `Drupal\DrupalExtension\Context\MinkContext::assertElementContains()`

default | [Then|*] /^the "(?P<element>[^"]*)" element should not contain "(?P<value>(?:[^"]|\\")*)"$/
        | Checks, that element with specified CSS doesn't contain specified HTML
        | Example: Then the "body" element should not contain "style=\"color:black;\""
        | Example: And the "body" element should not contain "style=\"color:black;\""
        | at `Drupal\DrupalExtension\Context\MinkContext::assertElementNotContains()`

default | [Then|*] /^(?:|I )should see an? "(?P<element>[^"]*)" element$/
        | Checks, that element with specified CSS exists on page
        | Example: Then I should see a "body" element
        | Example: And I should see a "body" element
        | at `Drupal\DrupalExtension\Context\MinkContext::assertElementOnPage()`

default | [Then|*] /^(?:|I )should not see an? "(?P<element>[^"]*)" element$/
        | Checks, that element with specified CSS doesn't exist on page
        | Example: Then I should not see a "canvas" element
        | Example: And I should not see a "canvas" element
        | at `Drupal\DrupalExtension\Context\MinkContext::assertElementNotOnPage()`

default | [Then|*] /^the "(?P<field>(?:[^"]|\\")*)" field should contain "(?P<value>(?:[^"]|\\")*)"$/
        | Checks, that form field with specified id|name|label|value has specified value
        | Example: Then the "username" field should contain "bwayne"
        | Example: And the "username" field should contain "bwayne"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertFieldContains()`

default | [Then|*] /^the "(?P<field>(?:[^"]|\\")*)" field should not contain "(?P<value>(?:[^"]|\\")*)"$/
        | Checks, that form field with specified id|name|label|value doesn't have specified value
        | Example: Then the "username" field should not contain "batman"
        | Example: And the "username" field should not contain "batman"
        | at `Drupal\DrupalExtension\Context\MinkContext::assertFieldNotContains()`

default | [Then|*] /^(?:|I )should see (?P<num>\d+) "(?P<element>[^"]*)" elements?$/
        | Checks, that (?P<num>\d+) CSS elements exist on the page
        | Example: Then I should see 5 "div" elements
        | Example: And I should see 5 "div" elements
        | at `Drupal\DrupalExtension\Context\MinkContext::assertNumElements()`

default | [Then|*] /^the "(?P<checkbox>(?:[^"]|\\")*)" checkbox should be checked$/
        | Checks, that checkbox with specified in|name|label|value is checked
        | Example: Then the "remember_me" checkbox should be checked
        | Example: And the "remember_me" checkbox is checked
        | at `Drupal\DrupalExtension\Context\MinkContext::assertCheckboxChecked()`

default | [Then|*] /^the checkbox "(?P<checkbox>(?:[^"]|\\")*)" (?:is|should be) checked$/
        | Checks, that checkbox with specified in|name|label|value is checked
        | Example: Then the "remember_me" checkbox should be checked
        | Example: And the "remember_me" checkbox is checked
        | at `Drupal\DrupalExtension\Context\MinkContext::assertCheckboxChecked()`

default | [Then|*] /^the "(?P<checkbox>(?:[^"]|\\")*)" checkbox should not be checked$/
        | Checks, that checkbox with specified in|name|label|value is unchecked
        | Example: Then the "newsletter" checkbox should be unchecked
        | Example: Then the "newsletter" checkbox should not be checked
        | Example: And the "newsletter" checkbox is unchecked
        | at `Drupal\DrupalExtension\Context\MinkContext::assertCheckboxNotChecked()`

default | [Then|*] /^the checkbox "(?P<checkbox>(?:[^"]|\\")*)" should (?:be unchecked|not be checked)$/
        | Checks, that checkbox with specified in|name|label|value is unchecked
        | Example: Then the "newsletter" checkbox should be unchecked
        | Example: Then the "newsletter" checkbox should not be checked
        | Example: And the "newsletter" checkbox is unchecked
        | at `Drupal\DrupalExtension\Context\MinkContext::assertCheckboxNotChecked()`

default | [Then|*] /^the checkbox "(?P<checkbox>(?:[^"]|\\")*)" is (?:unchecked|not checked)$/
        | Checks, that checkbox with specified in|name|label|value is unchecked
        | Example: Then the "newsletter" checkbox should be unchecked
        | Example: Then the "newsletter" checkbox should not be checked
        | Example: And the "newsletter" checkbox is unchecked
        | at `Drupal\DrupalExtension\Context\MinkContext::assertCheckboxNotChecked()`

default | [Then|*] /^print current URL$/
        | Prints current URL to console.
        | Example: Then print current URL
        | Example: And print current URL
        | at `Drupal\DrupalExtension\Context\MinkContext::printCurrentUrl()`

default | [Then|*] /^print last response$/
        | Prints last response to console
        | Example: Then print current response
        | Example: And print current response
        | at `Drupal\DrupalExtension\Context\MinkContext::printLastResponse()`

default | [Then|*] /^show last response$/
        | Opens last response content in browser
        | Example: Then show last response
        | Example: And show last response
        | at `Drupal\DrupalExtension\Context\MinkContext::showLastResponse()`

default | [Then|*] I should see the error message( containing) :message
        | Checks if the current page contains the given error message
        | 
        |   string The text to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertErrorVisible()`

default | [Then|*] I should see the following error message(s):
        | Checks if the current page contains the given set of error messages
        | 
        |   array An array of texts to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertMultipleErrors()`

default | [Given|*] I should not see the error message( containing) :message
        | Checks if the current page does not contain the given error message
        | 
        |   string The text to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertNotErrorVisible()`

default | [Then|*] I should not see the following error messages:
        | Checks if the current page does not contain the given set error messages
        | 
        |   array An array of texts to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertNotMultipleErrors()`

default | [Then|*] I should see the success message( containing) :message
        | Checks if the current page contains the given success message
        | 
        |   string The text to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertSuccessMessage()`

default | [Then|*] I should see the following success messages:
        | Checks if the current page contains the given set of success messages
        | 
        |   array An array of texts to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertMultipleSuccessMessage()`

default | [Given|*] I should not see the success message( containing) :message
        | Checks if the current page does not contain the given set of success message
        | 
        |   string The text to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertNotSuccessMessage()`

default | [Then|*] I should not see the following success messages:
        | Checks if the current page does not contain the given set of success messages
        | 
        |   array An array of texts to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertNotMultipleSuccessMessage()`

default | [Then|*] I should see the warning message( containing) :message
        | Checks if the current page contains the given warning message
        | 
        |   string The text to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertWarningMessage()`

default | [Then|*] I should see the following warning messages:
        | Checks if the current page contains the given set of warning messages
        | 
        |   array An array of texts to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertMultipleWarningMessage()`

default | [Given|*] I should not see the warning message( containing) :message
        | Checks if the current page does not contain the given set of warning message
        | 
        |   string The text to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertNotWarningMessage()`

default | [Then|*] I should not see the following warning messages:
        | Checks if the current page does not contain the given set of warning messages
        | 
        |   array An array of texts to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertNotMultipleWarningMessage()`

default | [Then|*] I should see the message( containing) :message
        | Checks if the current page contain the given message
        | 
        |   string The message to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertMessage()`

default | [Then|*] I should not see the message( containing) :message
        | Checks if the current page does not contain the given message
        | 
        |   string The message to be checked
        | at `Drupal\DrupalExtension\Context\MessageContext::assertNotMessage()`

default | [Given|*] I run drush :command
        | at `Drupal\DrupalExtension\Context\DrushContext::assertDrushCommand()`

default | [Given|*] I run drush :command :arguments
        | at `Drupal\DrupalExtension\Context\DrushContext::assertDrushCommandWithArgument()`

default | [Then|*] drush output should contain :output
        | at `Drupal\DrupalExtension\Context\DrushContext::assertDrushOutput()`

default | [Then|*] drush output should match :regex
        | at `Drupal\DrupalExtension\Context\DrushContext::assertDrushOutputMatches()`

default | [Then|*] drush output should not contain :output
        | at `Drupal\DrupalExtension\Context\DrushContext::drushOutputShouldNotContain()`

default | [Then|*] print last drush output
        | at `Drupal\DrupalExtension\Context\DrushContext::printLastDrushOutput()`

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
