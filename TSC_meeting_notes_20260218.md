# Technical Steering Committee meeting 2026-02-18
* Date: **Wednesday, February 18 at 5:00 PM CET**
* Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/99574628270?password=a922b10d-f715-4de7-bcc3-bfc6ae82435c

## Agenda
* Project news
* Recent developments
* Discuss feature set for next version (5.7)
* Q&A

## Meeting notes
### Project news

### Recent developments

### Discuss feature set for next version (5.7)
Next version is 5.7. It is expected to be released somewhere in Q3 2026.

Following developments have already been landed in `main` branch for next version:
* [Update order of entries in path environment variable](https://github.com/envmodules/modules/issues/595) ✅
* [Add abbreviated option for --no-pager](https://github.com/envmodules/modules/issues/606) ✅
* [Add configuration option to enable pagination](https://github.com/envmodules/modules/issues/594) ✅
* [Add abbreviated option for --paginate](https://github.com/envmodules/modules/issues/593) ✅
* [Add installation option not to compress ChangeLog file](https://github.com/envmodules/modules/issues/592) ✅
* [Give access to getenv in modulerc evaluation context](https://github.com/envmodules/modules/issues/588) ✅
* [better code to pass all arguments of cmake function to execute_process](https://github.com/envmodules/modules/issues/419) ✅
* [Improve performance when loading large amount of modules](https://github.com/envmodules/modules/issues/603) ✅
* [module-info usergroups returns error if gid cannot be mapped](https://github.com/envmodules/modules/issues/604) ✅
* [Add configuration to list module tags that should not be exported](https://github.com/envmodules/modules/issues/608) ✅

Proposed initial feature set for 5.7:
* [Add user guide to demonstrate not well known features](https://github.com/envmodules/modules/issues/610)
* [Bind an environment variable on another](https://github.com/envmodules/modules/issues/609)
* [Stable hook API for modulefile/modulerc evaluation](https://github.com/envmodules/modules/issues/607)
* [Report full via path](https://github.com/envmodules/modules/issues/586)
* [Consider module extension only as informational purpose](https://github.com/envmodules/modules/issues/585)
* [Silent purge fails when super-sticky module prerequisite isn't super-sticky](https://github.com/envmodules/modules/issues/582)
* [Initialize path-like env variable to a configured value when first time set](https://github.com/envmodules/modules/issues/572)
* [Improve cache mechanism when modulepath contains a large amount of non-modulefiles](https://github.com/envmodules/modules/issues/562)
* [Improve performance when loading a given module with numerous alternative versions or non-modulefile](https://github.com/envmodules/modules/issues/561)
* [Make Python init more language native](https://github.com/envmodules/modules/pull/600)

This will be reviewed at next TSC meeting (during Q2) to determine if other additions are possible.

### Q&A