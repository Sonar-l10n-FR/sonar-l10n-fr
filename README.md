<p align="center">
  <img src="assets/logo.svg" alt="French Pack for SonarQube" width="120" />
</p>

# French Pack for SonarQube

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=Sonar-l10n-FR_sonar-l10n-fr&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Sonar-l10n-FR_sonar-l10n-fr)
[![Build](https://github.com/Sonar-l10n-FR/sonar-l10n-fr/actions/workflows/build.yml/badge.svg)](https://github.com/Sonar-l10n-FR/sonar-l10n-fr/actions/workflows/build.yml)

This plugin offers a French language localization of [SonarQube](http://www.sonarqube.org/).

Since October 2026 the repository lives in the [Sonar-l10n-FR](https://github.com/Sonar-l10n-FR) organization. jycr, its previous maintainer, handed it over there ([#47](https://github.com/Sonar-l10n-FR/sonar-l10n-fr/issues/47)) so that maintenance no longer depends on a personal account, and can change hands without the project moving again. Links to `jycr/sonar-l10n-fr` redirect here.

## Releases

Releases can be [downloaded here](https://github.com/Sonar-l10n-FR/sonar-l10n-fr/releases), each with its release notes and the SHA-256 of the jar. Until the Marketplace points to this repository, its Update Center (Administration > Marketplace) still offers 10.0.0.

## Installation

The pack is a regular SonarQube plugin, the Marketplace does not offer the current version yet.

1. Pick the release that matches your SonarQube version (the plugin is tied to the SonarQube API, a mismatch can make the server refuse it or leave part of the UI in English):

   | SonarQube Community Build | Plugin |
   |---|---|
   | 26.11 and later | [26.11.0](https://github.com/Sonar-l10n-FR/sonar-l10n-fr/releases/tag/26.11.0) |
   | 26.10 | [26.10.0](https://github.com/Sonar-l10n-FR/sonar-l10n-fr/releases/tag/26.10.0) |

2. Download the jar and check it against the `.sha256` file published with the release:

   ```sh
   sha256sum -c sonar-l10n-fr-plugin-26.11.0.jar.sha256
   ```

3. Copy the jar into `extensions/plugins/` of your SonarQube installation (create the folder if needed), then restart SonarQube. The file must be readable by the user running SonarQube.

   With the official Docker image, `extensions/` must be a volume, otherwise the jar is lost when the container is recreated:

   ```yaml
   volumes:
     - ./data/sonarqube/extensions:/opt/sonarqube/extensions
   ```

   The image runs as uid 1000, so the `plugins/` folder and the jar should be owned by or readable by that user. Then recreate the container (`docker compose up -d`).

4. Check the server log for a line like `Deploy French Pack / 26.11.0`.

Each user then picks the language in **My Account > Language**. The server itself stays in English until they do.

To remove the pack, delete the jar from `extensions/plugins/` and restart.

## Contributing

### Have questions or feedback?

To provide feedback (request a feature, report a bug etc.), you can fill an [issue](https://github.com/Sonar-l10n-FR/sonar-l10n-fr/issues).

### Pull Request (PR)

To submit a contribution, create a pull request for this repository. Please make sure that you follow [code style](https://github.com/SonarSource/sonar-developer-toolset#code-style-configuration-for-intellij) and all tests are passing.

## Proposals for the translation of the main concepts

Localization follows the principle of [epicene writing](https://fr.wikipedia.org/wiki/Langage_%C3%A9pic%C3%A8ne "Open french Wikiepdia page for 'langage épicène'").

Below the list of the main concepts used in SonarQube, their description and their proposed French translation (sometimes with other proposals or synonyms).

### [Quality Profile](https://docs.sonarqube.org/latest/instance-administration/quality-profiles/)

> Define the set of [rules](https://docs.sonarqube.org/latest/user-guide/rules/overview/) to be applied during code analysis.

Translation proposed: _**:fr: Profil Qualité**_

### [Quality Gate](https://docs.sonarqube.org/latest/user-guide/quality-gates/)

> Quality gates enforce a quality policy in your organization by answering one question: is my project ready for release?
>
> To answer this question, you define a set of conditions against which projects are measured. For example:
> * No new blocker issues
> * Code coverage on new code greater than 80%

Translation proposed: _**:fr: Barrière Qualité**_

### [Issue](https://docs.sonarqube.org/latest/user-guide/issues/)

> While running an analysis, SonarQube raises an issue every time a piece of code breaks a coding rule.

Translation proposed: _**:fr: Problème**_

Other translation suggestions (to be discussed):
* _**:fr: Défaut**_
    * Can be confused with the term: _**:fr: Valeur par défaut**_ (_default value_)
* _**:fr: Vice**_

### [Security Hotspot](https://docs.sonarqube.org/latest/user-guide/security-hotspots/)

> A security hotspot highlights a security-sensitive piece of code that the developer needs to review. Upon review, you'll either find there is no threat or you need to apply a fix to secure the code.
>
> Another way of looking at hotspots can be the concept of [Defense in depth (computing)](https://en.wikipedia.org/wiki/Defense_in_depth_(computing)), in which several redundant protection layers are placed in an application so that it becomes more resilient in the event of an attack.

Translation proposed: _**:fr: Risque de sécurité**_

### [Portfolio](https://docs.sonarqube.org/latest/user-guide/portfolios/)

> The portfolio home page is the central place for managers and tech leads to keep an eye on the releasability of the projects under their supervision. Releasability is based on the portfolio's projects' [quality gates](https://docs.sonarqube.org/latest/user-guide/quality-gates/). Each portfolio home page offers an aggregate view of the releasability status of all projects in the portfolio.

Translation proposed: _**:fr: Portfolio**_

Other translation suggestions (to be discussed):
* _**:fr: Portefeuille**_

### [Tag](https://docs.sonarqube.org/latest/user-guide/rules/built-in-rule-tags/)

> Tags are a way to categorize rules and issues. Issues inherit the tags on the rules that raised them. Some tags are language-specific, but many more appear across languages. Users can add tags to rules and issues and most rules have some tags out of the box

Translation proposed: _**:fr: Étiquette**_

Other translation suggestions (to be discussed):
* _**:fr: Libellé**_

### [Marketplace](https://docs.sonarqube.org/latest/instance-administration/marketplace/)

> The Marketplace is the place for keeping the pieces of the SonarQube platform up to date. It lets you:

Translation proposed: _**:fr: Boutique d'application**_

### [Code smell](https://docs.sonarqube.org/latest/user-guide/concepts/#quality)

> A maintainability-related issue in the code. Leaving it as-is means that at best, developers maintaining the code will have a harder time than they should when making changes. At worst, they'll be so confused by the state of the code that they'll introduce additional errors as they make changes.

Translation proposed: _**:fr: Mauvaise pratique de programmation**_

### [Clean as You Code](https://docs.sonarqube.org/latest/user-guide/clean-as-you-code/)

> The Marketplace is the place for keeping the pieces of the SonarQube platform up to date. It lets you:

Translation proposed: _**:fr: Nettoyer en codant**_

### Pull-Request (PR) / Merge-Request (MR)

Translation proposed: _**:fr: Demande de Fusion**_

### [Token](https://docs.sonarqube.org/latest/user-guide/user-account/generating-and-using-tokens/)

> SonarQube users can generate tokens that can be used to run analyses or invoke web services without access to the user's actual credentials.

Translation proposed: _**:fr: Jeton d'accès**_

### SCM

Translation proposed: _**:fr: Gestionnaire de Sources**_

### [Webhook](https://docs.sonarqube.org/latest/project-administration/webhooks/)

> Webhooks notify external services when a project analysis is complete. An HTTP POST request including a JSON payload is sent to each URL.

Translation proposed: _**:fr: Notification Web**_

---

<sub>SonarQube™ and Sonar™ are registered trademarks of SonarSource SA. This project is not a Sonar™ product, and is neither affiliated with nor endorsed by SonarSource.</sub>
