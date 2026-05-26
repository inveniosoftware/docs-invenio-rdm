# Release management

**Intended audience**

This guide is intended for maintainers and developers of InvenioRDM itself.

**Scope**

The guide covers how to release a new version of InvenioRDM.

## Overview

We follow [semantic versioning](https://semver.org/). In particular:

- `0.y.z` is for initial development - anything may change at any time.

InvenioRDM consists of:

- a CLI tool, [invenio-cli](https://github.com/inveniosoftware/invenio-cli)
- an instance template, [cookiecutter-invenio-rdm](https://github.com/inveniosoftware/cookiecutter-invenio-rdm)
- an application: the combination of an instance template,
  [cookiecutter-invenio-rdm](https://github.com/inveniosoftware/cookiecutter-invenio-rdm)
  and the main module
  [invenio-app-rdm](https://github.com/inveniosoftware/invenio-app-rdm)
  collecting and configuring the others
- [many modules](../modules.md)

### Tool versioning

The `invenio-cli` tool is intended to be able to work with many different application versions, and multiple products (RDM, ILS, ...), and is therefore independently versioned.

### Application versioning

The instance template (cookiecutter-invenio-rdm) and the application (invenio-app-rdm) are together considered the application and therefore versioned together.

More precisely, each major release of invenio-app-rdm gets a matching branch in
cookiecutter-invenio-rdm. For example, when invenio-app-rdm v14.0.0 is released,
a v14.0 branch is created in cookiecutter-invenio-rdm. Running invenio-cli init
rdm -c v14.0 uses this branch to set up a new InvenioRDM instance.

A new major version of invenio-app-rdm is released once a year (see the
[maintenance-policy](../../releases/maintenance-policy.md)). Because
invenio-app-rdm is the product package for InvenioRDM, its major versions follow
InvenioRDM's major releases, and its versioning differs slightly from other
packages.

Development happens on master through beta releases (betaXX.devXX tags).
Semantic versioning is applied at the beta level: during development, a breaking
change bumps the beta version, not the major version. The major version is only
bumped at the end of the release cycle, when the new InvenioRDM version is
released.

Bumps to the minor and patch versions of a major InvenioRDM version are applied
on its corresponding maintenance branch in invenio-app-rdm. For example, for
InvenioRDM v14, we use the branch `maint-v14.x`. Commits are typically
backported from the `master` branch onto that maintenance branch and release
commits are submitted to that branch directly.

The application locks each dependent module to their major-level versions so that patches can be distributed without breaking compatibility.

### Module versioning

Each module (e.g. invenio-rdm-records, invenio-records, ...) is versioned independently. Each module MUST follow semantic versioning, so that the application can lock the module version to the major-level release.

### Module releases

This section covers releases of individual modules made outside an official
InvenioRDM release. Product releases follow a separate process, described in
[Product release](#product-release).

The release policy for Invenio modules rests on four rules:

    1.) Follow semver as closely as possible.
    2.) Never introduce breaking changes into a currently released InvenioRDM version.
    3.) Treat a dependency update that leaves the package’s API unchanged as a minor bump.
    4.) Trigger a major bump release chain after a feature freeze.

Rules (1) and (2) are axioms. Rule (3) follows from (1), and rule (4) follows
from (2).

(1) Breaking changes are introduced only by releasing a new major version. For
more information about semver, see semver.org.

(2) To keep breaking changes out of a currently released InvenioRDM version,
major versions are released and major bump chains are started. The chains
continue until they reach packages whose version already lies outside the range
of the current InvenioRDM version.

(3) A major version is released only when the public API of the package itself
breaks. Such a break can originate in the package’s own code or in one of its
dependencies. If a dependency receives a major bump but the package’s public API
stays the same, only a minor version is released.

(4) A major bump release chain starts at invenio-i18n and includes every package
that depends on it. This makes the hard cut easier to communicate: the packages
used by one major InvenioRDM release are clearly separated from those used by
the next. The approach also removes the need to explain to everyone how a major
version should be handled after the feature freeze, and it simplifies follow-up
releases after the freeze.

## Product release

The product is InvenioRDM, represented by the `invenio-app-rdm` package. Its
major version is the InvenioRDM major version. Several `inveniosoftware`
packages are tightly coupled to InvenioRDM and follow its release cycle.

### Release cycle

The release cycle starts right after a major release and runs for one year:
| When                   | Phase                                                                                                                                                             |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------    |
| August – March         | Development and feature discussions                                                                                                                               |
| April                  | RFCs and discussions are finalized. Features started after this point are moved to the next major release, since there would not be enough time to complete them. |
| June (first two weeks) | Feature freeze; the translation window opens                                                                                                                      |
| July (first two weeks) | Major release                                                                                                                                                     |
|                        |                                                                                                                                                                   |

### Feature freeze

At the feature freeze:

1. Every package with a translations directory is released as a new major
   version, along with every package that depends on it. This creates a clear
   boundary in all packages between one InvenioRDM major version and the next.
2. Each of these packages gets a `maint-vX.0` branch from that release. This
   branch holds the version that will ship with the upcoming InvenioRDM release.
3. The translatable strings are pushed to Transifex from the `maint-vX.0`
   branches. This opens the translation window, which closes at the major
   release.

!!! warning

    After the feature freeze, the next release from `master/main` of these packages
    is always a new major version, even if it contains no changes at all. This
    is done directly after the feature freeze. This intentionally departs from
    SemVer and acts as a failsafe: development on `master/main` can continue,
    including breaking changes, without any new feature, fix or breaking change
    reaching the InvenioRDM version being released. Changes for that version go
    through the `maint-vX.0` branches.

### Steps

TODO: this has to be updated

- [feature freeze] create maint branch
    - invenio-vocabularies [GitHub](https://github.com/inveniosoftware/invenio-vocabularies)
    - invenio-requests [GitHub](https://github.com/inveniosoftware/invenio-requests)
    - invenio-administration [GitHub](https://github.com/inveniosoftware/invenio-administration)
    - invenio-communities [GitHub](https://github.com/inveniosoftware/invenio-communities)
    - invenio-rdm-records [GitHub](https://github.com/inveniosoftware/invenio-rdm-records)
    - invenio-app-rdm [GitHub](https://github.com/inveniosoftware/invenio-app-rdm)

- [feature freeze] release on master new major version
    - invenio-vocabularies [GitHub](https://github.com/inveniosoftware/invenio-vocabularies)
    - invenio-requests [GitHub](https://github.com/inveniosoftware/invenio-requests)
    - invenio-administration [GitHub](https://github.com/inveniosoftware/invenio-administration)
    - invenio-communities [GitHub](https://github.com/inveniosoftware/invenio-communities)
    - invenio-rdm-records [GitHub](https://github.com/inveniosoftware/invenio-rdm-records)

- [feature freeze] release bX.devY
    - invenio-app-rdm [GitHub](https://github.com/inveniosoftware/invenio-app-rdm)

- [feature freeze] release release candidate
    - invenio-app-rdm [GitHub](https://github.com/inveniosoftware/invenio-app-rdm)

- [release] cookiecutter-invenio-rdm
    - create next major branch

- [release] invenio-cli:
    - Update default cookiecutter branch [here](https://github.com/inveniosoftware/invenio-cli/blob/master/invenio_cli/helpers/cookiecutter_wrapper.py#L69))

- [release] invenio-app-rdm
    - release vX.0.0 on maint-vX.0 branch


### Post-release

- [Deploy InvenioRDM](demosite.md) to QA and PROD (demo website AND docs).
- Write a blog post for <https://inveniosoftware.org/blog/>.
- Website update
    - Update [public roadmap](https://inveniosoftware.org/products/rdm/roadmap/).
    - Review project information.
    - Subtitle under <https://inveniosoftware.org/products/rdm/> title.
- Project tracking:
    - GitHub: Update [internal product roadmap](https://github.com/inveniosoftware/product-rdm/milestones?direction=asc&sort=due_date&state=open).
- Create maintenance branches of supported modules. See [branch management](branch-management.md).

## Release a Python or JavaScript package

- Ensure all appropriate PR's are merged onto the `master` branch on GitHub.
- Create a PR with commit message "release: vX.Y.Z" and the following content:
    - a list of changes added to the `CHANGES.md` file
    - a bump to the version number:
        - python: `<package>/__init__.py`
        - Javascript: `package.json`, update `package-lock.json`
- Create the tag

```bash
git remote update
git checkout upstream/master
```

for the version number [see above](#overview) about semantic versioning

```bash
git tag vX.Y.Z
git push upstream vX.Y.Z
```

## Maintenance workflow

Bugfixes and features are developed from and merged into the master branch.
Then, they are backported to the `maint-vX.Y` branch.

Maintenance releases follow the same workflow as a new version release. You
only need to replace `master` with `maint-vX.Y` branches.

!!! warning PyPI releases are immediately picked up

    Be aware that when the independent modules are released, they will be
    picked up immediately by new InvenioRDM installations. This should not be
    an issues since the releases MUST be backward compatible and invenio-app-rdm
    constrains its dependencies below the next untested major versions.

Details about branch workflows are covered in the next section: [Branch management](branch-management.md)
