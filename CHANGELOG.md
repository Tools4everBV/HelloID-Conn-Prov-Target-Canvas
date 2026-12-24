# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [2.0.2] - 24-12-2026

### Added

- GitHub Actions workflows for changelog verification and automated release creation.

## [2.0.1] - 08-12-2026

### Added

- added setting enable_sis_reactivation on the _create_ ; When true, Canvas will first try to re-activate a deleted user with matching sis_user_id if possible.

## [2.0.0] - 27-07-2026

### Added

- Resource creation for student groups.
- Granting and revoking group permissions.
- Granting and revoking (dynamic) group subpermissions
- Importscripts for accounts and permissions

### Changed

- Fixed fieldmapping by adding missing fields _id_ and _sis_user_id_
- Fixed correlation by using _login_id_ instead of _email_
- Fixed audit and error logging

### Deprecated

### Removed

## [1.0.0] - 10-03-2025

This is the first official release of the V2 version of _HelloID-Conn-Prov-Target-Canvas_. This release is based on template version _v2.0.1_.

### Added

### Changed

### Deprecated

### Removed
