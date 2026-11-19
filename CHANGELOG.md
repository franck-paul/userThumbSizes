# Changelog

## 6.1 — 2026-11-07

- Use Html/Form/Note rather than Para when it is applicable
- Enforces some verification before registering module

## 6.0 — 2026-08-03

- Avoid using magic methods for user preferences and blog settings (2.39+)
- Harmonize usage of App::blogWorkspace()::NS_... and App::userWorkspace()::WS_... (and use short version of constant name for types)

## 5.2 — 2026-02-23

- DA -&gt; DC

## 5.1 — 2025-09-22

- Use backend services rather than static calls

## 5.0 — 2025-09-07

- DC 2.36 compliance

## 4.5 — 2025-08-08

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.4 — 2025-05-05

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.3 — 2025-05-04

- Use direct components and attribute methods rather than extra() when possible form Html/Form/Component

## 4.2 — 2024-08-21

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.1 — 2023-10-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.0.1 — 2023-10-24

- No more need of public prepend (all is done in Prepend)

## 4.0 — 2023-10-24

- Use instanced item constants rather than interface ones
- 2.28 compliance

## 3.0 — 2023-08-26

- Dotclear 2.27 compliance, PHP 8.1+

## 2.5.1 — 2023-06-27

- Add local static $init variable

## 2.5 — 2023-06-20

- Use dcCore::app()-&gt;adminurl-&gt;redirect() rather than Http::redirect()

## 2.4.1 — 2023-05-18

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.4 — 2023-05-13

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.3 — 2023-05-10

- Add direct actions
- Remove unnecessary namespace before renaming old one
- Use My::checkContext()

## 2.2 — 2023-05-08

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.1 — 2023-05-01

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.0 — 2023-05-01

- Switch to namespace
- Prepare 2.26

## 1.1 — 2022-12-18

- 2.24 compliance

## 1.0 — 2022-11-30

- Dotclear 2.24 compliance

## 0.6 — 2022-08-10

- Update default branch in _define.php for alternative repository
- Add alternative repository
- Cleanup afert switching from hg
- short notation for array (array() → [])
- Increase to 4 digits the size's fields (so max is now 9999)

## 0.5 — 2018-03-09

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 0.4.2 — 2018-04-23

- Increase to 4 digits the size's fields (so max is now 9999)

## 0.4.1 — 2018-01-17

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 0.4 — 2016-07-07

- Add crop mode
- 2.9 compliance, string → array for orders setting, next release will be 0.4
- Using dcPage::cssLoad, dcPage::jsLoad and dcPage::getPF is a better way to load plugin resources
- Check $core-&gt;blog before accessing data

## 0.3 — 2013-10-04

- New icons
- new _define.php
- New notices system
- Cope with new breadcrumb
- No more $GLOBALS at top level, and various
- various
- Remove unecessary files
- 2.6 admin compliance
- Autres correctifs et améliorations.

## 0.2 — 2013-03-16

- Version 0.2
- Correction des droits
- harmonize &lt;label&gt;&lt;/label&gt; in forms
- Now uses core message function (dcPage::message)
- Add missing files
- Revert to original name and desc in define.php of plugins. Localized versions are not required here.

## 0.1 — 2011-08-12

- Version finale 0.1
