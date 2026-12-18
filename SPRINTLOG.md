<!-- Add a row at the bottom of this file when you make a new PR. This is not needed if the PR only contains tests. Follow the format of previous rows. If the PR is the first in a new sprint, add a new sprint header row; Follow the format of previous sprints. -->

# Sprintlog

Please add a _short_ line describing the PR you make, if the PR implements a specific feature or functionality, or refactor. Not needed if you add very small and unnoticable changes. Not needed when PR includes _only_ tests for already existing feature.

## 2021-08-11 - 2021-08-25

- Progress bar glitch fixed by creating console object in utils.py ([#130](https://github.com/ScilifelabDataCentre/dds_cli/pull/130))
- Log messages about successful checksum verification ([#131](https://github.com/ScilifelabDataCentre/dds_cli/pull/131))
- Removed reduntant message in `dds ls` ([#132](https://github.com/ScilifelabDataCentre/dds_cli/pull/132))
- Pagination of tables if too long ([#133](https://github.com/ScilifelabDataCentre/dds_cli/pull/133))
- Warning about non existent files when using `--source-path-file` option in `dds put` ([#134](https://github.com/ScilifelabDataCentre/dds_cli/pull/134))
- `--tree` option for `dds ls` - display whole file tree ([#136](https://github.com/ScilifelabDataCentre/dds_cli/pull/136))

## 2021-08-25 - 2021-09-08

- Custom exceptions and code cleanup ([#143](https://github.com/ScilifelabDataCentre/dds_cli/pull/143))

## 2021-09-08 - 2021-09-22

- Install `pytest` in github action ([#151](https://github.com/ScilifelabDataCentre/dds_cli/pull/151))
- `method` moved to base class ([#152](https://github.com/ScilifelabDataCentre/dds_cli/pull/152))
- Module used in testing ([#154](https://github.com/ScilifelabDataCentre/dds_cli/pull/154))
- Make error message readable ([#155](https://github.com/ScilifelabDataCentre/dds_cli/pull/155))
- Changed CLI to match the new authentication in the API ([#156](https://github.com/ScilifelabDataCentre/dds_cli/pull/156))

## 2021-09-22 - 2021-10-06

- Added detection of Windows legacy versions ([#159](https://github.com/ScilifelabDataCentre/dds_cli/pull/159))
- Removed tests involving requests ([#166](https://github.com/ScilifelabDataCentre/dds_cli/pull/166))

## 2021-10-06 - 2021-10-20

- Tests removed ([#169](https://github.com/ScilifelabDataCentre/dds_cli/pull/169))
- Project creation functionality ([#167](https://github.com/ScilifelabDataCentre/dds_cli/pull/167))
- `--is-sensitive` option added to project creation ([#171](https://github.com/ScilifelabDataCentre/dds_cli/pull/171))
- Changes to match the web changes regarding user inheritance and roles: [#627](https://github.com/ScilifelabDataCentre/dds_web/pull/627) ([#172](https://github.com/ScilifelabDataCentre/dds_cli/pull/172))
- Errors during upload logged directly instead of waiting for clean up at the end ([#173](https://github.com/ScilifelabDataCentre/dds_cli/pull/173))
- Changed from `resolve` to `abspath` ([#175](https://github.com/ScilifelabDataCentre/dds_cli/pull/175))
- Option to display users involved in projects: `dds ls --users` ([#174](https://github.com/ScilifelabDataCentre/dds_cli/pull/174))
- `invite` command ([#158](https://github.com/ScilifelabDataCentre/dds_cli/pull/158))

## 2021-10-20 - 2021-11-03

- Refactoring of `dds rm` ([#179](https://github.com/ScilifelabDataCentre/dds_cli/pull/179))
- Formatting of the project lists moved to the CLI ([#184](https://github.com/ScilifelabDataCentre/dds_cli/pull/184))
- Removed the update of the project size after upload ([#185](https://github.com/ScilifelabDataCentre/dds_cli/pull/185))

## 2021-11-03 - 2021-11-17

- Bug fix regarding usage values ([#189](https://github.com/ScilifelabDataCentre/dds_cli/pull/189))
- Functionality to associate users with projects ([#186](https://github.com/ScilifelabDataCentre/dds_cli/pull/186))
- Config option removed ([#190](https://github.com/ScilifelabDataCentre/dds_cli/pull/190))
- `expanduser` added since `os.path.abspath` does not expand the `~` symbol ([#191](https://github.com/ScilifelabDataCentre/dds_cli/pull/191))
- Save encrypted token after authentication and use for subsequent commands([#193](https://github.com/ScilifelabDataCentre/dds_cli/pull/193))

## 2021-11-17 - 2021-12-01

- Username not required since sessions used ([#195](https://github.com/ScilifelabDataCentre/dds_cli/pull/195))
- Color in `pytest` ([#197](https://github.com/ScilifelabDataCentre/dds_cli/pull/197))
- Filename displayed in bucket replaced by UUID ([#196](https://github.com/ScilifelabDataCentre/dds_cli/pull/196))
- `--no-prompt` flag, `Session`->`Auth`, new `auth` subcommands: `login`, `logout`, `info` ([#198](https://github.com/ScilifelabDataCentre/dds_cli/pull/198))
- Tests for adding users and listing projects/files ([#199](https://github.com/ScilifelabDataCentre/dds_cli/pull/199))
- `--json` flag to `dds ls` to output list of project as json format ([#201](https://github.com/ScilifelabDataCentre/dds_cli/pull/201))

## 2021-12-01 - 2021-12-15

- `sphinx` for automatic generation of documentation ([#202](https://github.com/ScilifelabDataCentre/dds_cli/pull/202))
- `status` command ([#204](https://github.com/ScilifelabDataCentre/dds_cli/pull/204))
- Removed all occurrences of `os.umask` ([#206](https://github.com/ScilifelabDataCentre/dds_cli/pull/206))
- Changed logging level back to `INFO` and output progress bars to stderr ([#207](https://github.com/ScilifelabDataCentre/dds_cli/pull/209))
- Changed download procedure from `boto3` to `requests` to handle presigned urls ([#203](https://github.com/ScilifelabDataCentre/dds_cli/pull/203))

## 2021-12-15 - 2021-12-29: _Christmas_

- Updated token expiration information ([#209](https://github.com/ScilifelabDataCentre/dds_cli/pull/209))
- Group command `user` ([#200](https://github.com/ScilifelabDataCentre/dds_cli/pull/200))
- `project` command and subcommands `grant`&`revoke` ([#210](https://github.com/ScilifelabDataCentre/dds_cli/pull/210))

## 2021-12-29 - 2022-01-12

- Grouped commands into `auth`, `user`, `project` and `data`. Created common options and arguments. ([#213](https://github.com/ScilifelabDataCentre/dds_cli/pull/213))
- Command for displaying user info ([#214](https://github.com/ScilifelabDataCentre/dds_cli/pull/214))

## 2022-01-12 - 2022-01-26

- Timestamps converted to local timezone when displaying ([#217](https://github.com/ScilifelabDataCentre/dds_cli/pull/217))
- Project ID always sent in request as `param` - consistency changes ([#220](https://github.com/ScilifelabDataCentre/dds_cli/pull/220))

## 2022-01-26 - 2022-02-09

- File paths replaced by UUID to prevent sensitive information in Safespring storage ([#225](https://github.com/ScilifelabDataCentre/dds_cli/pull/225))
- Commands to activate and deactivate users ([#226](https://github.com/ScilifelabDataCentre/dds_cli/pull/226))
- Authentication with HOTP ([#222](https://github.com/ScilifelabDataCentre/dds_cli/pull/222))
- Handling of `ApiResponseError` to avoid huge error printout ([#228](https://github.com/ScilifelabDataCentre/dds_cli/pull/228))

## 2022-02-09 - 2022-02-23

- Add `dds project access fix` command for reseting user access when reset password ([#236](https://github.com/ScilifelabDataCentre/dds_cli/pull/236))
- Save failed files to log and print out help message after ([#237](https://github.com/ScilifelabDataCentre/dds_cli/pull/237))
- Change `--is_sensitive` to `--non-sensitive` ([#246](https://github.com/ScilifelabDataCentre/dds_cli/pull/246))
- Display logged in user in header ([#244](https://github.com/ScilifelabDataCentre/dds_cli/pull/244))
- Updated token expiration information ([#245](https://github.com/scilifelabdatacentre/dds_cli/issues/245))

## 2022-02-23 - 2022-03-09

- Introduced a `--no-mail` flag in the CLI respectively a `send_email: True/False` json parameter to fix [issue 924](https://github.com/scilifelabdatacentre/dds_web/issues/924) ([#253](https://github.com/ScilifelabDataCentre/dds_cli/pull/253))
- Added documentation and test protocol ([#252](https://github.com/ScilifelabDataCentre/dds_cli/pull/252))
- Temporary unit option when adding user ([#261](https://github.com/ScilifelabDataCentre/dds_cli/pull/261))
- Added windows docs (by Matthias Zepper) ([#276](https://github.com/ScilifelabDataCentre/dds_cli/pull/276))
- Removed pinned package versions and bumped rick-click, should work for Python 3.7 up to 3.10 ([#288](https://github.com/ScilifelabDataCentre/dds_cli/pull/288))
- Remove local token when requesting deletion of own account ([297](https://github.com/ScilifelabDataCentre/dds_cli/pull/297)/[303](https://github.com/ScilifelabDataCentre/dds_cli/pull/303))
- Add Role when listing project users ([#316](https://github.com/ScilifelabDataCentre/dds_cli/pull/316))
- Pin rich-click `>=1.2.1` to solve exception handling errors ([#327](https://github.com/ScilifelabDataCentre/dds_cli/pull/327))
- Add a `--token-path` argument to tell where the token should be saved and which token to be used. ([#329](https://github.com/ScilifelabDataCentre/dds_cli/pull/329))
- Remove `--username` option ([#331](https://github.com/ScilifelabDataCentre/dds_cli/pull/331))
- Add support for the zero-conf environment in dds_web ([#337](https://github.com/ScilifelabDataCentre/dds_cli/pull/337))
- Increase request timeout to 30 ([#344](https://github.com/ScilifelabDataCentre/dds_cli/pull/344))
- Make sure "already uploaded" does not give an error output ([#341](https://github.com/ScilifelabDataCentre/dds_cli/pull/341))
- URL in the logo changing with DDS_CLI_ENV ([#349](https://github.com/ScilifelabDataCentre/dds_cli/pull/349))
- Show message "Any users with errors were not added to the project" when emails failed to validate during project creation ([#356](https://github.com/ScilifelabDataCentre/dds_cli/pull/356))
- Ask user confirmation for project abort, archive and delete([#357](https://github.com/ScilifelabDataCentre/dds_cli/pull/357))
- Replaced the default help messages of Click for the `--version` and `--help` options as requested in [issue 338](https://github.com/scilifelabdatacentre/dds_web/issues/338).
- Explicit error message for `--destination` when the path exists ([#371](https://github.com/ScilifelabDataCentre/dds_cli/pull/371))
- Escape variables that are printed in the cli (avoiding e.g. hidden text and bad coloring) ([#364](https://github.com/ScilifelabDataCentre/dds_cli/pull/364))

## 2022-03-09 - 2022-03-23

- New `dds user ls` command for listing unit users ([#384](https://github.com/ScilifelabDataCentre/dds_cli/pull/384))
- When using `dds project access fix`, list the projects which where not possible to update access in ([#379](https://github.com/ScilifelabDataCentre/dds_cli/pull/379))
- Add `Access` column to show user if they have access or not ([#383](https://github.com/ScilifelabDataCentre/dds_cli/pull/383))
- New `--mount-dir` option for `dds data put` where the `DataDelivery...` folders will be created if specified ([#393](https://github.com/ScilifelabDataCentre/dds_cli/pull/393))
- File permission fixing for the token on Windows ([#395](https://github.com/ScilifelabDataCentre/dds_cli/pull/395))
- New unit group command unit module ([#398](https://github.com/ScilifelabDataCentre/dds_cli/pull/398))
- `--unit` option for Super Admins to list unit users ([#397](https://github.com/ScilifelabDataCentre/dds_cli/pull/397))
- Removed `dds project status abort` and added `--abort` flag to `dds project status archive` ([#404](https://github.com/ScilifelabDataCentre/dds_cli/pull/404))
- Delete temporary folder before `DownloadError` and `UploadError` ([#407](https://github.com/ScilifelabDataCentre/dds_cli/pull/407)).
- Allow delete of both folder and files ([#411](https://github.com/ScilifelabDataCentre/dds_cli/pull/411))
- Report number of files deleted for "rm folder" ([#408](https://github.com/ScilifelabDataCentre/dds_cli/pull/408))
- Change log to correct json ([#426](https://github.com/ScilifelabDataCentre/dds_cli/pull/426))
- `--is-invite` option in `dds user delete` to allow delete of invites (temporary) ([#415](https://github.com/ScilifelabDataCentre/dds_cli/pull/415))
- Github Action to automatically build the executables (with help from @zishanmirza) and the documentations with Sphinx.([#419](https://github.com/ScilifelabDataCentre/dds_cli/pull/419),[#423](https://github.com/ScilifelabDataCentre/dds_cli/pull/423))
- Github Action to automatically deploy the documentation to Github Pages. ([#436](https://github.com/ScilifelabDataCentre/dds_cli/pull/436))
- Refactor version handling to allow PyInstaller builds. ([#439](https://github.com/ScilifelabDataCentre/dds_cli/pull/439))

## 2022-03-23 - 2022-04-06

- Patch: Add a message when the project access would be fixed for a user. ([#446](https://github.com/ScilifelabDataCentre/dds_cli/pull/446))

## 2022-04-06 - 2022-04-20

- `motd` command to add new message of the day via new endpoint ([#449](https://github.com/ScilifelabDataCentre/dds_cli/pull/449))
- Patch: Message in docstrings to urge users to reauthenticate before upload and download ([#450](https://github.com/ScilifelabDataCentre/dds_cli/pull/450))
- Pin versions in `requirements-dev.txt`: New version of `sphinx-click` makes `:nested: full` not work anymore (direct commit: https://github.com/ScilifelabDataCentre/dds_cli/commit/b91332b43e9cdee40a8132eab15e2fea3201bab6)

## 2022-04-20 - 2022-05-04

- Patch: Update help message about `--principal-investigator` option ([#465](https://github.com/ScilifelabDataCentre/dds_cli/pull/465))
- Removed all CLI tests because needs redo ([#469](https://github.com/ScilifelabDataCentre/dds_cli/pull/469))
- (Re)Added parsing of project specific errors for `dds project access fix` and `dds user add -p` ([#491](https://github.com/ScilifelabDataCentre/dds_cli/pull/491))

## 2022-05-04 - 2022-05-18

- Enable use of app for second factor authentication instead of email. ([#259](https://github.com/ScilifelabDataCentre/dds_cli/pull/259))

## 2022-06-15 - 2022-06-29

- Display message of the day at top before output ([#498](https://github.com/ScilifelabDataCentre/dds_cli/pull/498))
- Change token check message for Windows to more user friendly ([#500](https://github.com/ScilifelabDataCentre/dds_cli/pull/500))
- New command: List all users as Super Admin and find existing users ([#504](https://github.com/ScilifelabDataCentre/dds_cli/pull/504))
- Add possibility of allowing group access to authenticated session ([#502](https://github.com/ScilifelabDataCentre/dds_cli/pull/502))

## Summer 2022

- Check for DDS_CLI_ENV = "test-instance" in order to allow testing of features before production ([#506](https://github.com/ScilifelabDataCentre/dds_cli/pull/506))
- List all active motds instead of latest and new command for deactivating motds ([#505](https://github.com/ScilifelabDataCentre/dds_cli/pull/505))
- New spinner when getting project private ([#510](https://github.com/ScilifelabDataCentre/dds_cli/pull/510))

## 2022-08-18 - 2022-09-02

- Change in command: twofactor - activate and deactivate ([#519](https://github.com/ScilifelabDataCentre/dds_cli/pull/519))

## 2022-09-02 - 2022-09-16

- Add storage usage information in the Units listing table for Super Admin ([#523](https://github.com/ScilifelabDataCentre/dds_cli/pull/523))
- Set project as busy / not busy when starting / finishing a upload ([#525](https://github.com/ScilifelabDataCentre/dds_cli/pull/525))
- Set project as busy / not busy when starting / finishing a download ([#526](https://github.com/ScilifelabDataCentre/dds_cli/pull/526))
- Set project as busy / not busy when starting / finishing a deletion ([#527](https://github.com/ScilifelabDataCentre/dds_cli/pull/527))

## 2022-09-16 - 2022-09-30

- New command: `dds motd send [id]` to send MOTds to users ([#532](https://github.com/ScilifelabDataCentre/dds_cli/pull/532))
- Add project public_id to the temporary DDS directory to allow deliveries initiated at the same time ([#533](https://github.com/ScilifelabDataCentre/dds_cli/pull/533))
- New command: `dds maintenance [setting]` to set maintenance mode ([#535](https://github.com/ScilifelabDataCentre/dds_cli/pull/535))
- New command: `dds project status busy [OPTIONS]` to check for / list busy projects as Super Admin ([#536](https://github.com/ScilifelabDataCentre/dds_cli/pull/536))

## 2022-09-30 - 2022-10-14

- Improved message displayed to user when data already uploaded ([#541](https://github.com/ScilifelabDataCentre/dds_cli/pull/541))
- New message displayed when KeyboardInterrupt used during upload / download ([#542](https://github.com/ScilifelabDataCentre/dds_cli/pull/542))
- Do not set projects as busy when uploading/downloading/deleting ([#549](https://github.com/ScilifelabDataCentre/dds_cli/pull/549))
- Command for listing invites ([#547](https://github.com/ScilifelabDataCentre/dds_cli/pull/547))

## 2022-10-14 - 2022-10-28

- Limit projects listing to active projects only; a `--show-all` flag can be used for listing all projects, active and inactive ([#556](https://github.com/ScilifelabDataCentre/dds_cli/pull/556))
- Display name of creator when listing projects ([#557](https://github.com/ScilifelabDataCentre/dds_cli/pull/557))
- New command: `dds project info [OPTIONS]` to display information about specific project ([#561](https://github.com/ScilifelabDataCentre/dds_cli/pull/561))
- New option for `dds data put`: `--destination` - allow upload to existing or new directory ([#559](https://github.com/ScilifelabDataCentre/dds_cli/pull/559))

## 2022-10-28 - 2022-11-11

- Bug: Catch Timeout exception for when requests are too slow ([#563](https://github.com/ScilifelabDataCentre/dds_cli/pull/563))
- Check that `dds data get` is used with either `--get-all` or `--source`/`--source-path-fail` and display appropriate message ([#564](https://github.com/ScilifelabDataCentre/dds_cli/pull/564))

## 2022-11-25 - 2022-12-09

- Bug: Switch from using `os.path` to `pathlib` in order to facilitate cross-OS uploads-/downloads- and listing operations ([#573](https://github.com/ScilifelabDataCentre/dds_cli/pull/573))

## 2022-12-09 - 2023-01-06: Longer sprint due to Christmas

- Dependency: Bump `jwcrypto` due to CVE-2022-3102 ([#557](https://github.com/ScilifelabDataCentre/dds_cli/pull/577))
- New command: `dds project info change [OPTIONS]` to change project information ([#575](https://github.com/ScilifelabDataCentre/dds_cli/pull/575))
- Documentation: Structure changes and examples ([#585](https://github.com/ScilifelabDataCentre/dds_cli/pull/585))
- Workflow: Python-setup action v1 bumped to v2 ([#588](https://github.com/ScilifelabDataCentre/dds_cli/pull/588))

## 2023-01-09 - 2023-01-20

- Workflow: Scan with Trivy on PR and schedule ([#591](https://github.com/ScilifelabDataCentre/dds_cli/pull/591))
- Workflow: Publish to TestPyPi on PR and release ([#592](https://github.com/ScilifelabDataCentre/dds_cli/pull/592))
- Workflow: Scan with Snyk on PR and schedule ([#593](https://github.com/ScilifelabDataCentre/dds_cli/pull/593))
- Documentation: Important testing instructions and instructions on how to install from TestPyPi ([#597](https://github.com/ScilifelabDataCentre/dds_cli/pull/597))

## 2023-01-20 - 2023-02-03

- Documentation: Instructions on how to verify PyPI package integrity ([#598](https://github.com/ScilifelabDataCentre/dds_cli/pull/598))
- Version: 2.2.6 ([#601](https://github.com/ScilifelabDataCentre/dds_cli/pull/601))

## 2023-02-03 - 2023-02-17

- Workflow: Lint yaml files ([#605](https://github.com/ScilifelabDataCentre/dds_cli/pull/605))
- Logging: Reduce debug level logging and remove logging from root ([#606](https://github.com/ScilifelabDataCentre/dds_cli/pull/606))
- Add separate executables for Ubuntu latest (currently 22.04) and Ubuntu 20.04 ([#604](https://github.com/ScilifelabDataCentre/dds_cli/pull/604))
- Bug: PyInstaller command not valid for Linux and macOS ([#612](https://github.com/ScilifelabDataCentre/dds_cli/pull/612))

## 2023-02-17 - 2023-03-03

_Nothing merged in CLI during this sprint_

## 2023-03-03 - 2023-03-17

- Bug: Return error code 1 if error during upload ([#615](https://github.com/ScilifelabDataCentre/dds_cli/pull/615))
- Clarification: Users should check that the error-file has been generated, and keep it in case we need it for debugging purposes ([#616](https://github.com/ScilifelabDataCentre/dds_cli/pull/616))
- Bug: Catch UnicodeEncodeError during API request to avoid unclear error message upon usage of non-latin1 characters in username and password ([#617](https://github.com/ScilifelabDataCentre/dds_cli/pull/617))
- Workflow: Restructure and clarify PR template ([#618](https://github.com/ScilifelabDataCentre/dds_cli/pull/618))
- Workflow: Changelog changed to Sprintlog and CHANGELOG.rst created for version changes ([#621](https://github.com/ScilifelabDataCentre/dds_cli/pull/620))

## 2023-03-17 - 2023-03-31

- New command: `dds stats` to get project and data statistics ([#624](https://github.com/ScilifelabDataCentre/dds_cli/pull/624))
- Logging: Removed debug level logs ([#625](https://github.com/ScilifelabDataCentre/dds_cli/pull/625))

## 2023-03-31 - 2023-04-14

_Nothing merged in CLI during this sprint_

## 2023-04-14 - 2023-04-28

- Documentation: How to set environment variables in Windows ([#626](https://github.com/ScilifelabDataCentre/dds_cli/pull/626))
- Documentation: Password management recommendations ([#627](https://github.com/ScilifelabDataCentre/dds_cli/pull/627))

## 2023-04-28 - 2023-05-12

- Workflow: Added Pylint to scan code ([#630](https://github.com/ScilifelabDataCentre/dds_cli/pull/630))

## 2023-05-12 - 2023-05-26

- Url to testing instance updated after move to new cluster ([#631](https://github.com/ScilifelabDataCentre/dds_cli/pull/631))
- Dependency: Bump `cryptography` due to CVE-2023-0286 and dependabot ([#635](https://github.com/ScilifelabDataCentre/dds_cli/pull/635))

## 2023-06-26 - 2023-08-04

- Dependency: Bump `cryptography` to 41.0.3 due to security vulnerability alerts(s) ([#639](https://github.com/ScilifelabDataCentre/dds_cli/pull/639))

## 2023-08-07 - 2023-08-18

- Dependency: Bump `PyYAML` to 6.0.1 due to docker issues ([#642](https://github.com/ScilifelabDataCentre/dds_cli/pull/642))

## 2023-08-21 - 2023-09-01

- Print understandable message when request response doesn't contain json ([#638](https://github.com/ScilifelabDataCentre/dds_cli/pull/638))
- New option in `dds user ls`: `--save-emails` for Super Admins to save emails to file ([#641](https://github.com/ScilifelabDataCentre/dds_cli/pull/641))
- New version: 2.5.0 ([#646](https://github.com/ScilifelabDataCentre/dds_cli/pull/646))
- New command `dds maintenance status` for Super Admins to check current Maintenance mode status ([#644](https://github.com/ScilifelabDataCentre/dds_cli/pull/644))
- Workflow: Github Pages action fixed by bumping versions ([#648](https://github.com/ScilifelabDataCentre/dds_cli/pull/648))

## 2023-09-04 - 2023-09-15

- Updated command: `dds stats` prints tables with stats collected from API ([#643](https://github.com/ScilifelabDataCentre/dds_cli/pull/643))
- Dependency: Bump `requests` to 2.31.0 ([#649](https://github.com/ScilifelabDataCentre/dds_cli/pull/649))

## 2023-09-18 - 2023-09-29

- GitHub Actions to generate the documentation fixed ([#650](https://github.com/ScilifelabDataCentre/dds_cli/pull/650))
- Print project information and ask user for confirmation when deleting or archiving projects ([#655](https://github.com/ScilifelabDataCentre/dds_cli/pull/655))

## 2023-10-02 - 2023-10-13

_Empty sprint_

## 2023-10-16 - 2023-11-03 (Longer sprint due to OKR prep and höstlov)

- Change "Checksum verification successful. File integrity verified." logging level from INFO to DEBUG in order to not print for all files ([#662](https://github.com/ScilifelabDataCentre/dds_cli/pull/662))
- New command `dds project status extend` to allow extension of project deadline ([#661](https://github.com/ScilifelabDataCentre/dds_cli/pull/661))
- New version: 2.5.2 ([#660](https://github.com/ScilifelabDataCentre/dds_cli/pull/660))
- Catch `ApiRequestError` in `update_db` in order to get more error information ([#663](https://github.com/ScilifelabDataCentre/dds_cli/pull/663))
- Make a single last request to update the database in the case of failed files during upload ([#656](https://github.com/ScilifelabDataCentre/dds_cli/pull/656)

## 2023-11-06 - 2023-11-17

- New version: 2.6.0 ([#666](https://github.com/ScilifelabDataCentre/dds_cli/pull/666))

## 2023-12-4 - 2023-12-15

- Patch update crypthography package to address cve ([#668](https://github.com/ScilifelabDataCentre/dds_cli/pull/668))
- New version: 2.6.1 ([#669](https://github.com/ScilifelabDataCentre/dds_cli/pull/669))

## 2023-12-15 - 2024-01-12

- Minor update jwcrypto package to address cve ([#674](https://github.com/ScilifelabDataCentre/dds_cli/pull/674))

## 2024-02-12 - 2024-03-08

- Criptography update to address cve ([#676](https://github.com/ScilifelabDataCentre/dds_cli/pull/676))
- Use of a fix version of black and linted files to 24.1.1 ([#675](https://github.com/ScilifelabDataCentre/dds_cli/pull/675))

## 2024-02-12 - 2024-03-08

- Update sphinx package to be able to make a new release ([#680](https://github.com/ScilifelabDataCentre/dds_cli/pull/680))
- New version: 2.6.2 ([#670](https://github.com/ScilifelabDataCentre/dds_cli/pull/670))

## 2024-02-26 - 2024-03-08

- New extra release, outside maintenance window, version 2.6.3 ([#682](https://github.com/ScilifelabDataCentre/dds_cli/pull/682))

## 2024-03-25 - 2024-04-5

- Update jwcrypto package to address cve ([#1523](https://github.com/ScilifelabDataCentre/dds_web/pull/1523))

## 2024-04-8 - 2024-04-19

- New version: 2.6.4 ([#687](https://github.com/ScilifelabDataCentre/dds_cli/pull/687))

## 2024-05-20 - 2024-05-31

- Update requests to solve CVE ([#690](https://github.com/ScilifelabDataCentre/dds_cli/pull/690))
- Update docs for Testing instance migration, including removing use of 'dev' ([#691](https://github.com/ScilifelabDataCentre/dds_cli/pull/691))
- Fix GitHub Pages action, that broke due to update in the action's image ([#695](https://github.com/ScilifelabDataCentre/dds_cli/pull/695))
- Fix Action that builds the executable files due to update in MacOs default architecture ([#700](https://github.com/ScilifelabDataCentre/dds_cli/pull/700)

## 2024-06-17 - 2024-06-28

- Update documentation to have correct executable name ([#702](https://github.com/ScilifelabDataCentre/dds_cli/pull/702))

## 2024-07-29 - 2024-08-09

- Improve docs related to the testing instance ([#705](https://github.com/ScilifelabDataCentre/dds_cli/pull/705))

## 2024-08-12 - 2024-08-23

_Empty sprint_

## 2024-08-26 - 2024-09-06

- Remove pinned version in requirements-dev.txt to resolve CVE ([#706](https://github.com/ScilifelabDataCentre/dds_cli/pull/706))
- Add CODEOWNERS file in order to define Team Hermes as owners of all files in repository ([#707](https://github.com/ScilifelabDataCentre/dds_cli/pull/707))
- Update documentation and related libraries for pyton 3.12, dropped support for python 3.7 ([#709](https://github.com/ScilifelabDataCentre/dds_cli/pull/709))

## 2024-09-09 - 2024-09-20

- Added new dev instance url to cli config ([#712](https://github.com/ScilifelabDataCentre/dds_cli/pull/712))
- Clarify documentation about password managers ([#711](https://github.com/ScilifelabDataCentre/dds_cli/pull/711))

## 2024-09-24 - 2024-10-04

- New version and changelog([#714](https://github.com/ScilifelabDataCentre/dds_cli/pull/714))
- Added a new option to the motd send command to allow sending to unit personnel only ([#717](https://github.com/ScilifelabDataCentre/dds_cli/pull/717))

## 2024-10-07 - 2024-10-18

- Update MOTD command according to post merge review ([#720](https://github.com/ScilifelabDataCentre/dds_cli/pull/720))
- New version: 2.8.1 ([#719](https://github.com/ScilifelabDataCentre/dds_cli/pull/719))

## 2024-12-02 - 2024-12-13

- 'Upload' or 'Download' added to end of delivery directory name depending on command ([#726](https://github.com/ScilifelabDataCentre/dds_cli/pull/726))

## 2024-12-16 - 2024-12-20

- New version: 2.9.0 ([#728](https://github.com/ScilifelabDataCentre/dds_cli/pull/728))
- Include legacy packages (removed in Python 3.13) in development requirements to fix documentation on GitHub Pages ([#730](https://github.com/ScilifelabDataCentre/dds_cli/pull/730))

## 2025-01-20 - 2025-01-31

- Make release template ([#732](https://github.com/ScilifelabDataCentre/dds_cli/pull/732))
- Fix codecov action ([#731](https://github.com/ScilifelabDataCentre/dds_cli/pull/731))

## 2025-02-17 – 2025-02-28

- Remove executable for Ubuntu 20.04 and add one for Ubuntu 22.04 ([#733](https://github.com/ScilifelabDataCentre/dds_cli/pull/733)).

## 2025-03-17 – 2025-03-28

- Inform users that data deletion has started when `dds data rm` is run ([#738](https://github.com/ScilifelabDataCentre/dds_cli/pull/738)).

## 2025-03-31 - 2025-04-11

- New version: 2.10.0 ([#742](https://github.com/ScilifelabDataCentre/dds_cli/pull/742))
- Re-introduce executable for ubuntu-20.04 ([#744](https://github.com/ScilifelabDataCentre/dds_cli/pull/744))
- Update upload-artifact action to v4 ([#743](https://github.com/ScilifelabDataCentre/dds_cli/pull/743))
- New version: 2.10.1 ([#746](https://github.com/ScilifelabDataCentre/dds_cli/pull/746))

## 2025-04-14 - 2025-04-25

- Generate log file by default for put and get ([#737](https://github.com/ScilifelabDataCentre/dds_cli/pull/737))

## 2025-04-28 - 2025-05-09

- Release Drafter configuration ([#749](https://github.com/ScilifelabDataCentre/dds_cli/pull/749))
- New Github Action for automatically creating release draft: Release Drafter ([#750](https://github.com/ScilifelabDataCentre/dds_cli/pull/750))
- Remove "Changes" title from release-drafter template ([#751](https://github.com/ScilifelabDataCentre/dds_cli/pull/751))
- Edit structure of release template ([#752](https://github.com/ScilifelabDataCentre/dds_cli/pull/752))
- New version: 2.10.2 ([#754](https://github.com/ScilifelabDataCentre/dds_cli/pull/754))
- Update instructions regarding release procedure ([#755](https://github.com/ScilifelabDataCentre/dds_cli/pull/755))
- Update PR template and remove duplicates in release procedure ([#756](https://github.com/ScilifelabDataCentre/dds_cli/pull/756))

## 2025-05-26 - 2025-06-05

- Proof of concept for new GUI ([#739](https://github.com/ScilifelabDataCentre/dds_cli/pull/739))
- Improve client logging ([#758](https://github.com/ScilifelabDataCentre/dds_cli/pull/758))

## Summer 2025

- Refactoring the authentication code to work for both the cli and the gui ([#762](https://github.com/ScilifelabDataCentre/dds_cli/pull/762))

## 2025-08-04 - 2025-08-15

- Add ARD's for GUI
- Refactor MOTD to work for both the CLI and the GUI ([#771](https://github.com/ScilifelabDataCentre/dds_cli/pull/771))

## 2025-08-18 - 2025-08-29

- Implement MOTD for GUI ([#772](https://github.com/ScilifelabDataCentre/dds_cli/pull/772))
- Bug: Add missing f-string to logging when cancelling file with KeyboardInterrupt ([#777](https://github.com/ScilifelabDataCentre/dds_cli/pull/777))
- Fix text when extending deadline ([#802](https://github.com/ScilifelabDataCentre/dds_cli/pull/802))
- Verify file size after download and decryption ([#775](https://github.com/ScilifelabDataCentre/dds_cli/pull/775))
- New version: 2.12.0 ([#824](https://github.com/ScilifelabDataCentre/dds_cli/pull/824))
- New PR template and moved all instructions to other files ([#832](https://github.com/ScilifelabDataCentre/dds_cli/pull/832))

## 2025-09-01 - 2025-09-12

- Workflow: Add action to run pytest on Windows ([#734](https://github.com/ScilifelabDataCentre/dds_cli/pull/734))
- Add Dardel-related information to the documentation ([#774](https://github.com/ScilifelabDataCentre/dds_cli/pull/774))
- Implement Project Info in GUI ([#838](https://github.com/ScilifelabDataCentre/dds_cli/pull/838))
- Fix error handling bug in GUI authentication ([#839](https://github.com/ScilifelabDataCentre/dds_cli/pull/839))
- Specify upload timeouts to avoid s3 errors ([#840](https://github.com/ScilifelabDataCentre/dds_cli/pull/840))
- Bump requests library from 2.32.2 to 2.32.4 to solve vulnerabities ([#842](https://github.com/ScilifelabDataCentre/dds_cli/pull/842))
- Specify download timeouts to avoid s3 errors ([#846](https://github.com/ScilifelabDataCentre/dds_cli/pull/846))
- Prompt for username and password if either of them are empty ([#847](https://github.com/ScilifelabDataCentre/dds_cli/pull/847))

## 2025-09-15 - 2025-09-26

- Bump cryptography library from 42.0.4 to 44.0.1 to solve vulnerabities ([#845](https://github.com/ScilifelabDataCentre/dds_cli/pull/845))
- Add loading to GUI project listing ([#850](https://github.com/ScilifelabDataCentre/dds_cli/pull/850))

## 2025-09-29 - 2025-10-10

- Revert Windows version to 2022 in pytest workflow ([#853](https://github.com/ScilifelabDataCentre/dds_cli/pull/853))
- Update Textual version to 6.2.1 ([#852](https://github.com/ScilifelabDataCentre/dds_cli/pull/852))
- Fix style according to guidelines and drop support for python 3.8 and 3.9 due to CVE, added new tests ([#843](https://github.com/ScilifelabDataCentre/dds_cli/pull/843))

## 2025-10-13 - 2025-10-24

- Remove custom button styling ([#854](https://github.com/ScilifelabDataCentre/dds_cli/pull/854))

## 2025-10-27 - 2025-11-07

- Latex action for documentation failing due to emojis ([#855](https://github.com/ScilifelabDataCentre/dds_cli/pull/855))
- Add project download to the GUI ([#851](https://github.com/ScilifelabDataCentre/dds_cli/pull/851))
- Display project access in the GUI ([#856](https://github.com/ScilifelabDataCentre/dds_cli/pull/856))

## 2025-11-10 - 2025-11-21

- Add legacy-cgi dependency ([#857](https://github.com/ScilifelabDataCentre/dds_cli/pull/857))
- Fix combine --size and --tree bug([#858](https://github.com/ScilifelabDataCentre/dds_cli/pull/858))

## 2025-11-24 - 2025-12-05

- Bump Python from 3.9 to 3.12 in workflows ([#860](https://github.com/ScilifelabDataCentre/dds_cli/pull/860))
- Solve error when uploading same file/dir twice ([#861](https://github.com/ScilifelabDataCentre/dds_cli/pull/861))

## 2025-12-8 - 2025-12-19

- Update questionary package ([#862](https://github.com/ScilifelabDataCentre/dds_cli/pull/862))
- Fix bug: Return correct error message for deactivated use ([#864](https://github.com/ScilifelabDataCentre/dds_cli/pull/864))

## 2026-13-1 - 2026-16-1

- Add non positive deadline validation ([#865](https://github.com/ScilifelabDataCentre/dds_cli/pull/865))

## 2026-01-19 - 2026-02-02

- Remove GUI code ([#866](https://github.com/ScilifelabDataCentre/dds_cli/pull/866))
- Bump black from 24.1.1 to 24.3.0 ([#867](https://github.com/ScilifelabDataCentre/dds_cli/pull/867))
- Bump pynacl from 1.5.0 to 1.6.2 ([#869](https://github.com/ScilifelabDataCentre/dds_cli/pull/869))

## 2026-02-02 - 2026-02-13

- New version 2.14.0 ([#871](https://github.com/ScilifelabDataCentre/dds_cli/pull/871))

## 2026-02-16 - 2026-02-27

- Bump cryptography from 44.0.1 to 46.0.5 ([#875](https://github.com/ScilifelabDataCentre/dds_cli/pull/875))
- Add retry with exponential backoff for downloads ([#877](https://github.com/ScilifelabDataCentre/dds_cli/pull/877))
- Configure Renovate ([#876](https://github.com/ScilifelabDataCentre/dds_cli/pull/876))
- replace click-pathlib dependency with `click.Path(path_type=pathlib.Path)`([#926](https://github.com/ScilifelabDataCentre/dds_cli/pull/926))
- Switch from pylint+black to ruff([#927](https://github.com/ScilifelabDataCentre/dds_cli/pull/927))

## 2026-03-30 - 2026-04-10

- Update dependency Flask to v3 ([#940](https://github.com/ScilifelabDataCentre/dds_cli/pull/940))
- Bump requests to v2.33.0 ([#937](https://github.com/ScilifelabDataCentre/dds_cli/pull/937))
- Update cryptography to v46.0.6 ([#941](https://github.com/ScilifelabDataCentre/dds_cli/pull/941))
- Update codecov/codecov-action action to v6 ([#939](https://github.com/ScilifelabDataCentre/dds_cli/pull/939))
- Update dependency pytz to v2026 ([#933](https://github.com/ScilifelabDataCentre/dds_cli/pull/933))
- Update dependency rich to v14 ([#918](https://github.com/ScilifelabDataCentre/dds_cli/pull/918))
- New version 2.14.2 ([#944](https://github.com/ScilifelabDataCentre/dds_cli/pull/944))

## 2026-04-27 - 2026-05-08

- HMS-2655 fix assets names ([#954](https://github.com/ScilifelabDataCentre/dds_cli/pull/954))
- Update dependency cryptography to v46.0.7 [SECURITY] ([#947](https://github.com/ScilifelabDataCentre/dds_cli/pull/947))
- Update dependency cryptography to v48 [SECURITY] ([#957](https://github.com/ScilifelabDataCentre/dds_cli/pull/957))
- Drop deprecated backend= argument from HKDF ([#958](https://github.com/ScilifelabDataCentre/dds_cli/pull/958))
- Update dependency pytz to v2026.2 ([#956](https://github.com/ScilifelabDataCentre/dds_cli/pull/956))
- Update dependency pytest to v9 [SECURITY] ([#950](https://github.com/ScilifelabDataCentre/dds_cli/pull/950))
- Update dependency simplejson to v4 ([#951](https://github.com/ScilifelabDataCentre/dds_cli/pull/951))
- Update dependency rich to v15 ([#949](https://github.com/ScilifelabDataCentre/dds_cli/pull/949))
- Update dependency jwcrypto to v1.5.7 ([#943](https://github.com/ScilifelabDataCentre/dds_cli/pull/943))
- New version v2.14.3 ([#960](https://github.com/ScilifelabDataCentre/dds_cli/pull/960))

## 2026-06-08 - 2026-06-19

- Fix silent download truncation being misreported as crypto failure ([#962](https://github.com/ScilifelabDataCentre/dds_cli/pull/962))
- Update dependency sphinx-click to v4.4.0 ([#901](https://github.com/ScilifelabDataCentre/dds_cli/pull/901))
- Skip publish and guard SARIF upload on fork PRs ([#969](https://github.com/ScilifelabDataCentre/dds_cli/pull/969))
- Add MANIFEST.in to include requirements.txt in sdist, fixing Bioconda build ([#966](https://github.com/ScilifelabDataCentre/dds_cli/pull/966))

## 2026-06-22 - 2026-07-03

- Update dependency cryptography to v48.0.1 [SECURITY] ([#972](https://github.com/ScilifelabDataCentre/dds_cli/pull/972))
- Update dependency jwcrypto to v1.5.8 ([#973](https://github.com/ScilifelabDataCentre/dds_cli/pull/973))

## 2026-08-03 - 2026-08-14

- Update dependency tzlocal to v4.3.1 ([#904](https://github.com/ScilifelabDataCentre/dds_cli/pull/904))
- Update dependency cryptography to v50 [SECURITY] ([#979](https://github.com/ScilifelabDataCentre/dds_cli/pull/979))
- Update dependency pytz to v2026.3.post1 ([#977](https://github.com/ScilifelabDataCentre/dds_cli/pull/977))

## 2026-08-17 - 2026-08-28

- Add a call to project updating endpoind at the end of an upload ([#942](https://github.com/ScilifelabDataCentre/dds_cli/pull/942))
- New vesrion v2.15.0 ([#981](https://github.com/ScilifelabDataCentre/dds_cli/pull/981))
- Detect upload-complete 404 by HTTP status for timestamp refresh warning ([#983](https://github.com/ScilifelabDataCentre/dds_cli/pull/983))
- Update dependency cryptography to v50.0.1 ([#984](https://github.com/ScilifelabDataCentre/dds_cli/pull/984))

## 2026-09-14 - 2026-09-25

- Edit New release procedure documentation ([#988](https://github.com/ScilifelabDataCentre/dds_cli/pull/988))
- Update dependency rich-click to v1.9.9 ([#898](https://github.com/ScilifelabDataCentre/dds_cli/pull/898))
- Update dependency requests-mock to v1.12.1 ([#896](https://github.com/ScilifelabDataCentre/dds_cli/pull/896))
- Update dependency PyYAML to v6.0.3 ([#884](https://github.com/ScilifelabDataCentre/dds_cli/pull/884))
- Update dependency prompt-toolkit to v3.0.53 ([#881](https://github.com/ScilifelabDataCentre/dds_cli/pull/881))
- Update dependency immutabledict to v4 ([#912](https://github.com/ScilifelabDataCentre/dds_cli/pull/912))
- Update dependency click to v8.5.0 ([#890](https://github.com/ScilifelabDataCentre/dds_cli/pull/890))
- Update dependency prettytable to v3.18.0 ([#891](https://github.com/ScilifelabDataCentre/dds_cli/pull/891))
- Update dependency simplejson to v4.1.2 ([#986](https://github.com/ScilifelabDataCentre/dds_cli/pull/986))
- Update dependency jwcrypto to v1.6.0 ([#985](https://github.com/ScilifelabDataCentre/dds_cli/pull/985))
- Update dependency zstandard to v0.25.0 ([#905](https://github.com/ScilifelabDataCentre/dds_cli/pull/905))
- Update dependency pytest to v9.1.1 ([#968](https://github.com/ScilifelabDataCentre/dds_cli/pull/968))
- Update dependency pyfakefs to v6 ([#913](https://github.com/ScilifelabDataCentre/dds_cli/pull/913))
- Update dependency pytest-asyncio to v1.4.0 ([#963](https://github.com/ScilifelabDataCentre/dds_cli/pull/963))
- New version 2.15.1 ([#991](https://github.com/ScilifelabDataCentre/dds_cli/pull/991))

## 2026-10-12 - 2026-10-23

- Update dependency simplejson to v4.2.0 ([#995](https://github.com/ScilifelabDataCentre/dds_cli/pull/995))
- Update dependency cryptography to v50.0.2 ([#994](https://github.com/ScilifelabDataCentre/dds_cli/pull/994))
- Update dependency jwcrypto to v1.6.1 ([#987](https://github.com/ScilifelabDataCentre/dds_cli/pull/987))
- Update dependency pytz to v2026.5 ([#993](https://github.com/ScilifelabDataCentre/dds_cli/pull/993))
- Update codecov/codecov-action to v7 ([#964](https://github.com/ScilifelabDataCentre/dds_cli/pull/964))
- Update setup-node action to v7 ([#975](https://github.com/ScilifelabDataCentre/dds_cli/pull/975))
- Update actions/checkout to v7 ([#971](https://github.com/ScilifelabDataCentre/dds_cli/pull/971))
- Update actions/setup-python to v7 ([#974](https://github.com/ScilifelabDataCentre/dds_cli/pull/976))

## 2026-10-26 - 2026-11-06

- Fix outdated CLI version in executable install screenshot ([#1003](https://github.com/ScilifelabDataCentre/dds_cli/pull/1003))
- Updated dependency pytest-asyncio to 1.4.1 ([997](https://github.com/ScilifelabDataCentre/dds_cli/pull/997))
- Updated dependency sphinx to 9.2.0 ([919](https://github.com/ScilifelabDataCentre/dds_cli/pull/919))
- Updated dependency sphinxcontrib-svg2pdfconverter to 2.1.0 ([922](https://github.com/ScilifelabDataCentre/dds_cli/pull/922))
- Updated dependency sphinx-rtd-theme to 3.1.0 ([921](https://github.com/ScilifelabDataCentre/dds_cli/pull/921))
- Updated dependency sphinx-click to 6.2.0 ([920](https://github.com/ScilifelabDataCentre/dds_cli/pull/920))
- Updated dependency sphinx-copybutton to 0.5.2 ([886](https://github.com/ScilifelabDataCentre/dds_cli/pull/886/))

## 2026-11-09 - 2026-11-20

- Fix --no-prompt silently skipping user activation and deactivation ([#1008](https://github.com/ScilifelabDataCentre/dds_cli/pull/1008))
- Remove resolved entries from dds_failed_delivery.json after retry ([#999](https://github.com/ScilifelabDataCentre/dds_cli/pull/999))
- Retry API calls once on a 502/503 from the proxy, and stop uploads/downloads during maintenance ([#1009](https://github.com/ScilifelabDataCentre/dds_cli/pull/1009))
- Improved documentation of installation instructions ([#1013](https://github.com/ScilifelabDataCentre/dds_cli/pull/1013))
- Update dependency pytest to 9.2.0 ([#998](https://github.com/ScilifelabDataCentre/dds_cli/pull/998))
- Update style guide for Ruff linting and formatting ([#1011](https://github.com/ScilifelabDataCentre/dds_cli/pull/1011))

## 2026-11-23 - 2026-12-04

- Bug: Implement download range resume ([#1010](https://github.com/ScilifelabDataCentre/dds_cli/pull/1010))
- Feature: Add --sync-interval and --decrypt-threads for slow destination disks ([#1016](https://github.com/ScilifelabDataCentre/dds_cli/pull/1016))

## 2026-12-07 - 2026-12-18

- Bug: Fix crash on Windows when the destination path has a drive letter (e.g. `-d D:\data`) ([#1018](https://github.com/ScilifelabDataCentre/dds_cli/pull/1018))
- Bug: Report TLS/SSL certificate errors clearly instead of "The database seems to be down" ([#1020](https://github.com/ScilifelabDataCentre/dds_cli/pull/1020))
- Update dependency cryptography to v51 ([#1017](https://github.com/ScilifelabDataCentre/dds_cli/pull/1017))
