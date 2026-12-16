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
Attendees: 2 (maintainers: 2/2)

### Project news
* HPSF conference 2027 : April 12-16 2027, Montreal (Canada)
  * https://hpsf.io/event/hpsf-conference-2027/
  * Project session for Modules project on Wednesday 14 afternoon
  * Call for Proposal open until January 17th : https://events.linuxfoundation.org/hpsf-conference/program/cfp/
  * Come share your experience using, deploying or extending Modules

* Modules talk accepted at FOSDEM2027 in HPC devroom:
  * https://fosdem.org/2027/schedule/event/fosdem-2027-12874-doing-more-with-the-module-command-in-2027/

### Recent developments

* Lmod compatibility, preparing [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
  * [Add `--regexp` option to `module-forbid`, `module-hide`, `module-tag` and `module-warn` commands and `module-forbid-regex` and `module-hide-regex` modulerc commands](https://github.com/envmodules/modules/pull/741)
  * [Set family version environment variables on `family` command](https://github.com/envmodules/modules/pull/739) (`MODULES_FAMILY_<NAME>_VERSION` and `LMOD_FAMILY_<NAME>_VERSION`)
  * [Add `--enable-like-lmod` configure option](https://github.com/envmodules/modules/pull/744) to enable all the options making `module` behave similarly to Lmod

* Spack: define variants in generated modulefiles based on package variants
  * [`variants` configuration option](https://github.com/spack/spack/pull/52701) merged in `develop` on November 3
  * Rest of the series ([#52702](https://github.com/spack/spack/pull/52702), [#52704](https://github.com/spack/spack/pull/52704), [#52705](https://github.com/spack/spack/pull/52705)) and other pull requests ([#52945](https://github.com/spack/spack/pull/52945), [#52962](https://github.com/spack/spack/pull/52962), [#52971](https://github.com/spack/spack/pull/52971), [#52981](https://github.com/spack/spack/pull/52981)) still wait for review

* OpenHPC: [Environment Modules as an alternative to Lmod](https://github.com/openhpc/ohpc/pull/2743) merged in `4.x` branch

Issues done since last TSC meeting (all landed in `main` branch for 5.8):
* [Assigning priority weight on values to add to path-like variables](https://github.com/envmodules/modules/issues/185)
  * New `--priority` option on `prepend-path`, `append-path` and `use`
* [add `--ignore` option to `sh-to-mod` sub-command](https://github.com/envmodules/modules/issues/532)
  * Feature added to 5.8 after last TSC meeting: withdraw some kinds of environment change made by the evaluated shell script, like the `--ignore` option of `source-sh` modulefile command does
* [Add date-stamp to json output](https://github.com/envmodules/modules/issues/615)
  * New `avail_json_output`, `list_json_output` and `spider_json_output` configuration options, `--output` switch accepted on `--json` output mode and new `mtime` element
* [Ability to set umask](https://github.com/envmodules/modules/issues/649)
  * New `umask` modulefile command and extra specifier, umask change made by script tracked in `source-sh` and `sh-to-mod`
* [Let users and sites define their own sub-command aliases](https://github.com/envmodules/modules/issues/712)
  * New `subcmd_alias` configuration option (e.g., `find=avail:loaded=list`), aliases are reported on usage message and handled by shell completion
  * [Design notes](https://modules.readthedocs.io/en/latest/design/subcmd-alias.html) and [cookbook recipe](https://modules.readthedocs.io/en/latest/cookbook/spack-like-sub-command-names.html) mapping the command names of Spack
* [Add a module-info sub-command returning the version of the evaluating modulefile](https://github.com/envmodules/modules/issues/713)
  * New `module-info modulename` and `module-info moduleversion` modulefile commands
* [Derive the Tcl interpreter shell from --with-tcl when --with-tclsh is not set](https://github.com/envmodules/modules/issues/717)
* [Improve whatis and search output readability: wrap to terminal width and stop repeating the module name](https://github.com/envmodules/modules/issues/720)
  * `--terse` option supported on `whatis` and `search` to get one line per `module-whatis` entry
* [Error when implicit_requirement is set to 0 in initrc](https://github.com/envmodules/modules/issues/740)
* [The second alternative of a prereq list does not load its requirements](https://github.com/envmodules/modules/issues/749)
  * Regression of 5.7.0: requirements loaded then withdrawn by a failed load attempt were considered still loaded (fix contributed by Alexis Couture)

Other notable changes (no related issue):
* [Give an empty standard input to shell run by source-sh and sh-to-mod](https://github.com/envmodules/modules/commit/1e369b74cc06bfb8d820bce301caec4454db0c1e)
* Testsuite: [run testsuite files in parallel](https://github.com/envmodules/modules/pull/726) (`make test JOBS=8` or `script/mt -j`, also enabled on CI jobs)
* Doc: [guide to contribute a new command line switch](https://github.com/envmodules/modules/pull/728)
* [Attribute file copyright to Modules Contributors](https://github.com/envmodules/modules/pull/748)
  * File headers now carry a single collective `Copyright (C) Modules Contributors` notice, without years, like already done for the documentation
* [Fix inconsistencies left by a failed module evaluation](https://github.com/envmodules/modules/pull/751)
  * Follow-up of issue [#749](https://github.com/envmodules/modules/issues/749): extra tags, enabled modulepaths, sourced shell scripts and states of `module` modulefile command are restored when an evaluation is rolled back
* [Fix `avail` and `spider` error when a symbolic version is set in a directory that only contains hidden modules](https://github.com/envmodules/modules/pull/757) (was breaking module name completion)
* [Fix and speed up record of elements defined by modulefiles](https://github.com/envmodules/modules/pull/761)
  * Extra specifier search was missing modules when several of them define an element named `name` or `mod`
  * Scan evaluation time was growing with the square of the number of modulefiles: `spider` on 963 modulefiles goes from 704 ms to 185 ms
* Install: [allow building from git worktree or submodule](https://github.com/envmodules/modules/pull/756)
* [Factorize similar code in Tcl source files](https://github.com/envmodules/modules/pull/752) (net reduction of 541 lines, no behavior change)

### Work ahead

* Priority for next version (5.8): [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
  * [Design notes](https://github.com/envmodules/modules/pull/742) submitted for review

Features or bug fixes created after last TSC meeting:
* [Add verbosity options to envml](https://github.com/envmodules/modules/issues/721)
* [Allow a configurable list of initrc files](https://github.com/envmodules/modules/issues/722)
* [Let users define their own default value for module variants](https://github.com/envmodules/modules/issues/723)
* [Improve compatibility of variant values with Spack spec syntax](https://github.com/envmodules/modules/issues/737)
* [Error when implicit_requirement is set to 0 in initrc](https://github.com/envmodules/modules/issues/740)
* [The second alternative of a prereq list does not load its requirements](https://github.com/envmodules/modules/issues/749)
* [Add support for Nushell shell](https://github.com/envmodules/modules/issues/758)
* [Add support for Xonsh shell](https://github.com/envmodules/modules/issues/759)
* [Add support for Elvish shell](https://github.com/envmodules/modules/issues/760)
* [Add shell list argument to set-alias and set-function modulefile commands](https://github.com/envmodules/modules/issues/762)
* [Record in cache the modulepaths enabled by modulefiles](https://github.com/envmodules/modules/issues/763)
* [Allow Markdown syntax in module help and whatis texts](https://github.com/envmodules/modules/issues/764)

Features or bug fixes proposed for next version (5.8), see [`candidate-for-next-release`](https://github.com/envmodules/modules/labels/candidate-for-next-release) label:
* [Allow Markdown syntax in module help and whatis texts](https://github.com/envmodules/modules/issues/764)
* [Record in cache the modulepaths enabled by modulefiles](https://github.com/envmodules/modules/issues/763)
* [Add shell list argument to set-alias and set-function modulefile commands](https://github.com/envmodules/modules/issues/762)
* [Add support for Elvish shell](https://github.com/envmodules/modules/issues/760)
* [Add support for Xonsh shell](https://github.com/envmodules/modules/issues/759)
* [Add support for Nushell shell](https://github.com/envmodules/modules/issues/758)
* [Improve compatibility of variant values with Spack spec syntax](https://github.com/envmodules/modules/issues/737)
* [Let users define their own default value for module variants](https://github.com/envmodules/modules/issues/723)
* [Allow a configurable list of initrc files](https://github.com/envmodules/modules/issues/722)
* [Add verbosity options to envml](https://github.com/envmodules/modules/issues/721)
* [Add a module shell sub-command to open an interactive shell in a temporary module environment](https://github.com/envmodules/modules/issues/719)
* [Give unprivileged users a way to access the module events logged for them](https://github.com/envmodules/modules/issues/718)
* [Cookbook recipe on integrating licensed software with license servers and Slurm license management](https://github.com/envmodules/modules/issues/716)
* [Load the dependencies of a module without loading the module itself](https://github.com/envmodules/modules/issues/715)
* [Ability to hide a module variant](https://github.com/envmodules/modules/issues/714)
* [Support for Groovy](https://github.com/envmodules/modules/issues/446)

This `candidate-for-next-release` list is accepted into the v5.8 roadmap

Features or bug fixes set for next version (5.8) that still need to be developed:
* [Follow-up of not well known features in the user guide](https://github.com/envmodules/modules/issues/692)
* [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
* [Implement a `command-not-found`-like feature](https://github.com/envmodules/modules/issues/541)
* [add completion on fish shell for `ml` command](https://github.com/envmodules/modules/issues/417) (pull request [#657](https://github.com/envmodules/modules/pull/657))
* [add completion on zsh shell for `ml` command](https://github.com/envmodules/modules/issues/418) (pull request [#656](https://github.com/envmodules/modules/pull/656))

### Q&A
No specific subject raised

## Next meeting
Wednesday, February 17 at 5:00 PM CET (Central European Time)