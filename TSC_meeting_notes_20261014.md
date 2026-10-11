# Technical Steering Committee meeting 2026-10-14
* Date: **Wednesday, October 14 at 5:00 PM CEST**
* Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/96793436134?password=f0051d26-b21c-4a3f-b091-bd54fef2c03d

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

* Spack: define variants in generated modulefiles based on package variants
  * Pull request series reduced to [#52701](https://github.com/spack/spack/pull/52701), [#52702](https://github.com/spack/spack/pull/52702), [#52704](https://github.com/spack/spack/pull/52704) and [#52705](https://github.com/spack/spack/pull/52705) ([#52703](https://github.com/spack/spack/pull/52703) folded into #52701 to ease the review)
  * Review of #52701 in progress with Spack maintainers

* Security: [Command injection in Bash completion via malicious module names containing shell meta-characters](https://github.com/envmodules/modules/security/advisories/GHSA-8hrw-p88g-qhmg) (CVE-2026-85013)
  * Fixed in 5.7.0 and backported in 5.6.2, 5.3.2 and 4.5.4 releases published on September 7

Issues done since last TSC meeting (all part of 5.7.0):
* [Improve performance when loading a given module with numerous alternative versions or non-modulefile](https://github.com/envmodules/modules/issues/561)
* [Improve cache mechanism when modulepath contains a large amount of non-modulefiles](https://github.com/envmodules/modules/issues/562)
* [Ignoring cache for a given list of sub-command](https://github.com/envmodules/modules/issues/563)
* [Silent purge fails when super-sticky module prerequisite isn't super-sticky](https://github.com/envmodules/modules/issues/582)
* [Stable hook API for modulefile/modulerc evaluation](https://github.com/envmodules/modules/issues/607)
* [Add user guide to demonstrate not well known features](https://github.com/envmodules/modules/issues/610)
* [Protect Tcl sub-interpreters with quarantine mechanism](https://github.com/envmodules/modules/issues/623)
* [A better ways to set modules clearly and safely on Windows platform](https://github.com/envmodules/modules/issues/634)
* [Install Python module `env_modules` in a specific directory](https://github.com/envmodules/modules/issues/643)
* [domainname(1) is not available distros using Inetutils like ArchLinux causing various breakages](https://github.com/envmodules/modules/issues/645)
* [Install scripts will violate system environment variable `PATH` in VS Developer Command Prompt/PowerShell](https://github.com/envmodules/modules/issues/654)
* [Allow major-version upper bounds in version ranges](https://github.com/envmodules/modules/issues/698)

Other notable changes (no related issue):
* [Preserve genuine path duplicates in source-sh/sh-to-mod output](https://github.com/envmodules/modules/pull/652)
* [Fix relative modulepath resolution during modulefile evaluation](https://github.com/envmodules/modules/pull/700)
* [Restore dependent reload list when an evaluation is rolled back](https://github.com/envmodules/modules/pull/704)
* Testsuite: [completion testsuite covering bash, zsh, fish and tcsh](https://github.com/envmodules/modules/pull/670), [cookbook testsuite to validate documented recipes](https://github.com/envmodules/modules/pull/671), [close remaining coverage gaps in tcl/](https://github.com/envmodules/modules/pull/672)
* [ClusterFuzzLite fuzzing for lib/envmodules.c](https://github.com/envmodules/modules/pull/662)
* [Adopt Linux kernel policy on AI coding assistants](https://github.com/envmodules/modules/pull/653) and [add AGENTS.md](https://github.com/envmodules/modules/pull/655)

Features or bug fixes created after last TSC meeting:
* [Ability to set umask](https://github.com/envmodules/modules/issues/649)
* [Follow-up of not well known features in the user guide](https://github.com/envmodules/modules/issues/692)

### Work ahead

### Q&A


## Next meeting

Wednesday, December 16 at 5:00 PM CET (Central European Time)