# Technical Steering Committee meeting 2026-12-16
* Date: **Wednesday, December 16 at 5:00 PM CET**
* Link: https://app.lfx.dev/meetings/92552545375?password=77cebcbc-2e6f-4136-839d-1018e591aedc

## Agenda
* Project news
* Recent developments
* Work ahead
* Q&A
* Next meeting

## Meeting notes
Attendees: ? (maintainers: ?/2)

### Project news

### Recent developments

* Lmod compatibility, preparing [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
  * [Add `--regexp` option to `module-forbid`, `module-hide`, `module-tag` and `module-warn` commands and `module-forbid-regex` and `module-hide-regex` modulerc commands](https://github.com/envmodules/modules/pull/741)
  * [Set family version environment variables on `family` command](https://github.com/envmodules/modules/pull/739) (`MODULES_FAMILY_<NAME>_VERSION` and `LMOD_FAMILY_<NAME>_VERSION`)
  * [Add `--enable-like-lmod` configure option](https://github.com/envmodules/modules/pull/744) to enable all the options making `module` behave similarly to Lmod

Issues done since last TSC meeting (all landed in `main` branch for 5.8):
* [Assigning priority weight on values to add to path-like variables](https://github.com/envmodules/modules/issues/185)
  * New `--priority` option on `prepend-path`, `append-path` and `use`
* [add `--ignore` option to `sh-to-mod` sub-command](https://github.com/envmodules/modules/issues/532)
  * Feature added to 5.8 after last TSC meeting: withdraw some kinds of environment change made by the evaluated shell script, like the `--ignore` option of `source-sh` modulefile command does
* [Add date-stamp to json output](https://github.com/envmodules/modules/issues/615)
  * New `avail_json_output`, `list_json_output` and `spider_json_output` configuration options, `--output` switch accepted on `--json` output mode and new `mtime` element
* [Ability to set umask](https://github.com/envmodules/modules/issues/649)
  * New `umask` modulefile command and extra specifier, umask change made by script tracked in `source-sh` and `sh-to-mod`
* [Add a module-info sub-command returning the version of the evaluating modulefile](https://github.com/envmodules/modules/issues/713)
  * New `module-info modulename` and `module-info moduleversion` modulefile commands
* [Derive the Tcl interpreter shell from --with-tcl when --with-tclsh is not set](https://github.com/envmodules/modules/issues/717)
* [Improve whatis and search output readability: wrap to terminal width and stop repeating the module name](https://github.com/envmodules/modules/issues/720)
  * `--terse` option supported on `whatis` and `search` to get one line per `module-whatis` entry
* [Error when implicit_requirement is set to 0 in initrc](https://github.com/envmodules/modules/issues/740)

Other notable changes (no related issue):
* [Give an empty standard input to shell run by source-sh and sh-to-mod](https://github.com/envmodules/modules/commit/1e369b74cc06bfb8d820bce301caec4454db0c1e)
* Testsuite: [run testsuite files in parallel](https://github.com/envmodules/modules/pull/726) (`make test JOBS=8` or `script/mt -j`, also enabled on CI jobs)
* Doc: [guide to contribute a new command line switch](https://github.com/envmodules/modules/pull/728)
* [Attribute file copyright to Modules Contributors](https://github.com/envmodules/modules/pull/748)
  * File headers now carry a single collective `Copyright (C) Modules Contributors` notice, without years, like already done for the documentation
  * Replaces the notices naming individual authors or their employer, as contributors retain the copyright on their contributions (project charter, section 7.a)
  * `add.modules` and `mkroot` scripts and third-party files keep their existing notice

### Work ahead

* Priority for next version (5.8): [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
  * [Design notes](https://github.com/envmodules/modules/pull/742) submitted for review

Features or bug fixes created after last TSC meeting:
* [Add verbosity options to envml](https://github.com/envmodules/modules/issues/721)
* [Allow a configurable list of initrc files](https://github.com/envmodules/modules/issues/722)
* [Let users define their own default value for module variants](https://github.com/envmodules/modules/issues/723)
* [Improve compatibility of variant values with Spack spec syntax](https://github.com/envmodules/modules/issues/737)
* [Error when implicit_requirement is set to 0 in initrc](https://github.com/envmodules/modules/issues/740)

Features or bug fixes set for next version (5.8) that still need to be developed:
* [Let users and sites define their own sub-command aliases](https://github.com/envmodules/modules/issues/712)
* [Follow-up of not well known features in the user guide](https://github.com/envmodules/modules/issues/692)
* [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
* [Implement a `command-not-found`-like feature](https://github.com/envmodules/modules/issues/541)
* [add completion on fish shell for `ml` command](https://github.com/envmodules/modules/issues/417) (pull request [#657](https://github.com/envmodules/modules/pull/657))
* [add completion on zsh shell for `ml` command](https://github.com/envmodules/modules/issues/418) (pull request [#656](https://github.com/envmodules/modules/pull/656))

### Q&A

## Next meeting
