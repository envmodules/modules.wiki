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
Attendees: 4 (maintainers: 2/2)

### Project news
* [Modules 5.7.0](https://github.com/envmodules/modules/releases/tag/v5.7.0) released on September 21
* Security: [Command injection in Bash completion via malicious module names containing shell meta-characters](https://github.com/envmodules/modules/security/advisories/GHSA-8hrw-p88g-qhmg) (CVE-2026-85013)
  * Fixed in 5.7.0 and backported in 5.6.2, 5.3.2 and 4.5.4 releases published on September 7
* [Linux kernel policy on AI coding assistants adopted](https://github.com/envmodules/modules/pull/653) (see [Contributing guide](https://modules.readthedocs.io/en/latest/CONTRIBUTING.html#ai-coding-assistants))
  * Contributions may be made with AI assistance, disclosed with an `Assisted-by:` trailer; only the human contributor signs off (DCO)
  * [AGENTS.md](https://github.com/envmodules/modules/pull/655) added to guide AI coding assistants working on the repository
* [HPSF Conference 2027](https://hpsf.io/blog/2026/call-for-proposals-now-open-speak-at-the-hpsf-conference-2027/), April 12-16, 2027 in Montreal, Quebec
  * We plan to have a Modules project session there
  * CFP for general sessions is open (deadline: January 17, 2027)
  * CFP for project sessions will soon be opened (same deadline)
* Webinar [The HPSF: Building the Future of High-Performance Software, Together](https://ideas-productivity.org/events/hpcbp-101-hpsf), October 28 at 1:00 PM EDT (IDEAS HPC Best Practices series)
  * Presents HPSF and the support it offers to hosted projects, then focuses on two projects that joined the foundation: Environment Modules and WarpX
  * Xavier presents how Modules integration into the foundation was managed and the concrete benefits realized

### Recent developments

* Spack: define variants in generated modulefiles based on package variants
  * Pull request series reduced to [#52701](https://github.com/spack/spack/pull/52701), [#52702](https://github.com/spack/spack/pull/52702), [#52704](https://github.com/spack/spack/pull/52704) and [#52705](https://github.com/spack/spack/pull/52705) ([#52703](https://github.com/spack/spack/pull/52703) folded into #52701 to ease the review)
  * Review of #52701 in progress with Spack maintainers

* Spack: other pull requests submitted to improve Environment Modules support
  * [Add `defaults_format` option to define default versions in modulerc](https://github.com/spack/spack/pull/52945)
  * [Add option to keep tcl module cache updated](https://github.com/spack/spack/pull/52962)
  * [Add tcl `conflict_on_name` option](https://github.com/spack/spack/pull/52971) (reflexive conflict)
  * [Add `alias` option to define module aliases in modulerc](https://github.com/spack/spack/pull/52981)

* OpenHPC: [add Environment Modules as an alternative to Lmod](https://github.com/openhpc/ohpc/pull/2743) (closes [component submission #2470](https://github.com/openhpc/ohpc/issues/2470))
  * New `environment-modules-ohpc` package (Modules 5.7.0), installable side by side with `lmod-ohpc`, the active tool being selected through alternatives
  * Preparatory work already merged: [generic module tool requirement in packages](https://github.com/openhpc/ohpc/pull/2679), [Lua modulefiles translated to Tcl with default version defined by `.version` file](https://github.com/openhpc/ohpc/pull/2680), [default login environment packages independent of the module tool](https://github.com/openhpc/ohpc/pull/2681), [alternatives in Lmod package for startup scripts and modulecmd](https://github.com/openhpc/ohpc/pull/2695), plus CI and package build fixes
  * Review in progress with OpenHPC maintainers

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

### Work ahead

* Priority for next version (5.8): [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
  * #1 feature asked by the community at HPSFcon 2026
  * Goal is maximum compatibility with Lmod: support the Lua modulefile functions defined by Lmod and the same precedence rules between Tcl and Lua modulefiles, so no specific syntax to learn
  * Related: [Convert Lua modulefile to Tcl modulefile](https://github.com/envmodules/modules/issues/574) (through `sh-to-mod` with an `lmod` shell kind)

* [EESSI](https://www.eessi.io/) integration
  * Add support for Environment Modules as `module` tool of the EESSI software stack, like done for OpenHPC

* [Pmodules](https://github.com/Pmodules/Pmodules) features integration
  * Achim Gsell proposes to integrate Pmodules features into Modules, design notes available at https://github.com/Pmodules/Pmodules/wiki

* Spack and OpenHPC pull requests listed in Recent developments still need to be reviewed and merged

Features or bug fixes created after last TSC meeting:
* [Ability to set umask](https://github.com/envmodules/modules/issues/649)
* [Follow-up of not well known features in the user guide](https://github.com/envmodules/modules/issues/692)
* [Provide a script and cookbook recipe to convert a Lua modulefile tree into Tcl modulefiles](https://github.com/envmodules/modules/issues/711)
* [Let users and sites define their own sub-command aliases](https://github.com/envmodules/modules/issues/712)
* [Add a module-info sub-command returning the version of the evaluating modulefile](https://github.com/envmodules/modules/issues/713)
* [Ability to hide a module variant](https://github.com/envmodules/modules/issues/714)
* [Load the dependencies of a module without loading the module itself](https://github.com/envmodules/modules/issues/715)
* [Cookbook recipe on integrating licensed software with license servers and Slurm license management](https://github.com/envmodules/modules/issues/716)
* [Derive the Tcl interpreter shell from --with-tcl when --with-tclsh is not set](https://github.com/envmodules/modules/issues/717)
* [Give unprivileged users a way to access the module events logged for them](https://github.com/envmodules/modules/issues/718)
* [Add a module shell sub-command to open an interactive shell in a temporary module environment](https://github.com/envmodules/modules/issues/719)
* [Improve whatis and search output readability: wrap to terminal width and stop repeating the module name](https://github.com/envmodules/modules/issues/720)

Features or bug fixes proposed for next version (5.8):
* [Improve whatis and search output readability: wrap to terminal width and stop repeating the module name](https://github.com/envmodules/modules/issues/720)
* [Derive the Tcl interpreter shell from --with-tcl when --with-tclsh is not set](https://github.com/envmodules/modules/issues/717)
* [Let users and sites define their own sub-command aliases](https://github.com/envmodules/modules/issues/712)
* [Follow-up of not well known features in the user guide](https://github.com/envmodules/modules/issues/692)
* [Ability to set umask](https://github.com/envmodules/modules/issues/649)
* [Add date-stamp to json output](https://github.com/envmodules/modules/issues/615)
* [Lua modulefile support](https://github.com/envmodules/modules/issues/573)
* [Implement a `command-not-found`-like feature](https://github.com/envmodules/modules/issues/541)
* [Assigning priority weight on values to add to path-like variables](https://github.com/envmodules/modules/issues/185)
* [add completion on fish shell for `ml` command](https://github.com/envmodules/modules/issues/417)
* [add completion on zsh shell for `ml` command](https://github.com/envmodules/modules/issues/418)
* [Add a module-info sub-command returning the version of the evaluating modulefile](https://github.com/envmodules/modules/issues/713)

### Q&A
Other feature ideas that we got at HPSFcon26:
* add support for verbosity option on envml tool (-v, -s, -vv, -D, -DD)
* be able to configure a list of initrc file (like with MODULERCFILE environment variable for global rc file)
* let user specify their default value for variant

## Next meeting

Wednesday, December 16 at 5:00 PM CET (Central European Time)