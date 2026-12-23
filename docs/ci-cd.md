# CI/CD and Release Process

Qarin uses GitHub Actions to verify changes and a separate, owner-authorized workflow for production deployment.

## Pull-request checks

Pull requests targeting the main branch run automated checks.

The checks use a dedicated self-hosted Linux runner and include application validation such as:

- Python dependency verification.
- Source compilation.
- Unit and regression tests.
- Security-oriented checks.
- Additional frontend or integration checks when relevant files change.

## Deployment

Production deployment is separate from ordinary pull-request CI.

The deployment workflow is manually dispatched. It checks the selected release identity and requires explicit owner authorization for the specific reviewed release and workflow attempt.

The deployment process performs release validation, packages tracked application files, transfers the release, and runs service and health checks.

A successful pull-request check does not itself deploy production.

## Recovery and rollback

The deployment workflow includes guarded recovery behavior for failed releases.

Recovery checks the previous code and dependency state before attempting restoration. If safe recovery cannot be established, the process fails closed and requires operator intervention rather than assuming that restoring old code is always safe.

## Separation of responsibilities

- Pull-request CI verifies proposed changes.
- The deployment workflow handles a separately authorized release.
- Production state is verified independently of a green CI result.

This document describes the high-level process. It intentionally omits workflow definitions, credentials, host details and operational commands.
