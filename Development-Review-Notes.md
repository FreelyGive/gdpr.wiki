## Motivation

We (Freelygive) want to allow Brainsum (and others) to be able to understand the structure and functionality of our changes to the GDPR module and help them to review features in order that they may be merged back into the 8.x-1.x branch.

## Process

All the work to date by Freelygive is in the [develop branch](https://github.com/FreelyGive/gdpr/tree/develop).

_The process for review is TBC._

## Module structure

### Parent Module (GDPR)

* Provides _checklist module_ integration
* Provides UI for user to see their own data without exporting it


### Child Modules

**GDPR Dump**

* Provides Drush command for anonymised database dump
* Provides sanitizer plugins (used by _Tasks module_ as well)

**GDPR Fields**

* Provides UI for editing GDPR fields
* Provides ctools relationships for enhanced data traversal of user related entities

**GDPR Tasks**

* Provides Task entities and UI for requestion data export and data removal
* Provides logging for Task progression

**GDPR Consent**

* Provides Consent entity for different types of consent.
* Provides Field type and widget for giving consent on forms

** GDPR View Export Log **

* Integration with Views Data Export
* Records each time someone exports specified views to CSV
* Provides a list of the exports that have been done, and the users that are in them, and the ability to remove entries once the exported file has been deleted.
