## Cylc recommendations

See the [Cylc: Workflow Design Guide](https://cylc.github.io/cylc-doc/stable/html/workflow-design-guide/index.html).

## Run the tests locally

* Run the workflow tests; navigate to the directory containing the user workflow:
  ```
  cd <path_to>/CMEW/CMEW
  ```
  then run:
  ```
  export CYLC_VERSION=8
  cylc vip -O metoffice -O test
  ```

## Build the documentation locally

* Build the documentation:
  ```
  cd <path_to>/CMEW/doc
  make html
  ```
* View the documentation:
  ```
  gio open build/html/index.html
  ```

## Validate the workflow locally

* Change to the workflow directory:
  ```
  cd <path_to>/CMEW/CMEW

* [Validate the Cylc workflow](https://cylc.github.io/cylc-doc/stable/html/user-guide/writing-workflows/configuration.html#validation):
  ```
  cylc validate .
  ```
  Note: `cylc validate` only works after pre-processing Jinja2 branches.
* Run the [Cylc configuration linter](https://cylc.github.io/cylc-doc/stable/html/user-guide/writing-workflows/configuration.html#module-cylc.flow.scripts.lint) to help spot issues in unprocessed files:
  ```
  cylc lint
  ```
* [Validate the format of Rose configuration files](https://metomi.github.io/rose/doc/html/api/command-reference.html#rose-config-dump), and commit any changes:
  ```
  rose config-dump
  ```
* [Validate the Rose configuration metadata](https://metomi.github.io/rose/doc/html/api/command-reference.html#command-rose-metadata-check):
  ```
  rose metadata-check -C meta/
  ```