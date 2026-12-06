# Hi, I'm Szobonya Csaba 👋

Full-stack developer and open-source contributor with a focus on framework internals, database integration, software reliability, and developer tooling.

I enjoy solving complex technical problems, improving existing software, and contributing to the tools developers depend on.

## Technical Focus

- **Backend:** PHP, Laravel
- **Databases:** Oracle, PostgreSQL, MySQL, MariaDB, SQL
- **Frontend:** Vue.js, Inertia.js, JavaScript, TypeScript
- **Infrastructure:** Docker, Linux, KVM, libvirt
- **Testing & CI/CD:** PHPUnit, PHPStan, Larastan, GitHub Actions, Bitbucket Pipelines
- **Engineering:** Framework internals, backward compatibility, memory efficiency, automated testing

## Selected Open-Source Contributions

### Mozilla Firefox

Contributed a fix to Firefox's native HTML date input handling.

- [Bugzilla #1613280](https://bugzilla.mozilla.org/1613280)
- Officially acknowledged in the [Firefox 124.0 release notes](https://www.firefox.com/en-US/firefox/124.0/releasenotes/).

### Laravel-OCI8

Contributing to Oracle database integration for Laravel, improving compatibility with the framework's query builder, schema builder, and Eloquent ORM.

- [Dependency-aware JOIN reordering](https://github.com/yajra/laravel-oci8/pull/970) — stable topological sorting of SQL JOIN dependencies.
- [Oracle schema builder improvements](https://github.com/yajra/laravel-oci8/pull/1021) — expanded schema compatibility and database-specific functionality.
- [Multi-column distinct counts](https://github.com/yajra/laravel-oci8/pull/1034) — Oracle-compatible query compilation.
- [Laravel 13 compatibility](https://github.com/yajra/laravel-oci8/pull/975).
- [Schema and query builder compatibility documentation](https://github.com/yajra/laravel-oci8/pull/1037).

### PDO-via-OCI8

Contributing to an Oracle database driver for PHP, with a focus on memory-efficient binary data handling and cross-version compatibility.

- [Streaming BLOB bindings](https://github.com/yajra/pdo-via-oci8/pull/167) — chunked binary streaming with integration tests covering 512 MiB BLOBs under a 128 MiB PHP memory limit.
- [Cross-version CI improvements](https://github.com/yajra/pdo-via-oci8/pull/166) — expanded automated testing across multiple PHP and Oracle versions.
- [Code coverage integration](https://github.com/yajra/pdo-via-oci8/pull/169).

### Other Contributions

- **Laravel Homestead:** [Restored libvirt/KVM provider support](https://github.com/laravel/homestead/pull/1845).
- **PrimeVue:** [Improved InputNumber keyboard handling](https://github.com/primefaces/primevue/pull/5578).

## Personal Projects

| Project | Description |
|---|---|
| [Laravel-MNB](https://github.com/csaba215/laravel-mnb) | Laravel package for Hungarian National Bank exchange rates, featuring SOAP integration and configurable caching. |

## Open-Source Activity

[Browse my merged pull requests →](https://github.com/pulls?q=is%3Apr+author%3Acsaba215+is%3Amerged+is%3Apublic)