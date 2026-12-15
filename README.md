# expcomponents-workflow

The purpose of the Workflow component is to provide the core functionality of an activity-based workflow system including the definition and execution of workflow specifications.

This is the Exponential Components fork of [zetacomponents/Workflow](https://github.com/zetacomponents/Workflow),
maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else
who uses the Zeta Components Workflow component on current PHP versions. All credit for the
component goes to the Zeta Components authors listed in `composer.json` and `CREDITS`;
the upstream copyright notices (`NOTICE`) and the Apache License 2.0 (`LICENSE.txt`)
are kept unchanged.

## What is different from upstream

- The package is `se7enxweb/expcomponents-workflow` and replaces `zetacomponents/workflow`,
  so a project that requires the upstream package gets this one in its place.
- It requires the Exponential forks of the components it builds on (`se7enxweb/expcomponents-base`),
  which replace their upstream packages in the same way.
- The class names (`ezc*`) and the API are unchanged.
- Changes made in this fork are listed in `ChangeLog`.

## Installation

```bash
composer require se7enxweb/expcomponents-workflow
```

## Tests

```bash
composer update
vendor/bin/phpunit
```

The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4, 8.5 and 8.6.

## PHP 8.6 compatibility

### Why it runs on PHP 8.6

- The test suite was run on PHP 8.6 and 8.5 with `error_reporting=-1` and
  `display_errors=1`, and every deprecation was counted: none comes from this
  package's code.
- Every file under `src/` and `tests/` passes `php -l` on PHP 7.4 (the oldest
  version tested), 8.0 and 8.6.
- The suite also passes on PHP 7.4, so the changes keep the old versions
  working.
- The GitHub Actions workflow runs the suite on PHP 7.4 to 8.6.

### What changed for 8.6

- The visitor uses `SplObjectStorage::offsetExists()` and `offsetSet()`
  instead of `contains()` and `attach()`, which are deprecated since PHP 8.5.
  Every workflow visit raised these notices, many times per run.
- Optional object parameters are declared nullable (`?ezcWorkflowNode` and the
  like) in `ezcWorkflow::__construct()`, `ezcWorkflowExecution::cancel()` and
  `end()`, `ezcWorkflowNode::activate()` and the nodes that override it, and
  `ezcWorkflowNodeConditionalBranch::addConditionalOutNode()`. Implicitly
  nullable types are deprecated since PHP 8.4. Subclasses that keep the old
  `Type $x = null` signature stay compatible.
- The XML definition storage writes a condition value of `null` as an empty
  attribute explicitly, instead of passing `null` to
  `DOMElement::setAttribute()` (deprecated since PHP 8.1). The stored XML is
  unchanged.

### PHP 8.5 and 8.6 changes relevant to this package

- `SplObjectStorage::contains()`, `attach()` and `detach()` deprecated (8.5),
  implicitly nullable parameter types (8.4), `null` passed to built-in string
  parameters (8.1).

### Where problems could still come up

- Execution backends and definition storages outside this package (for
  example the database tie-in) have their own PHP 8.6 status.
- Service objects and variable handlers you write yourself run inside the
  workflow; deprecations in them show up while a workflow executes.
- Workflows are serialized between executions; values stored by an older PHP
  version are read back on 8.6, so test a resumed execution too.

### Finding a problem yourself

Run your code and the package tests with every notice shown, so that a
deprecation is not hidden:

```bash
composer update
php -d error_reporting=-1 -d display_errors=1 vendor/bin/phpunit
```

Any line starting with `Deprecated:` that names a file under `src/` of this
package is a problem in this package; lines naming `vendor/` come from the test
tools. In an application, set `error_reporting = E_ALL` and log or display
`E_DEPRECATED` while you test on PHP 8.6.

### Reporting an issue

Open an issue at https://github.com/se7enxweb/expcomponents-workflow/issues with the
PHP version (`php -v`), the operating system, the extensions involved
(the definition storage in use), the full message and a short script or image that reproduces it.

## License

Apache License 2.0, see `LICENSE.txt` and `NOTICE`.
