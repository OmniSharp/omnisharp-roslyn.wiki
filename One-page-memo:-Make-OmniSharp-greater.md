# Make OmniSharp Greater

## Scenario Enhancement: Restore -> Build -> Test -> Debug (RBTD)

**Restore**
* Avoid duplicate restore
* Restore throttle
* Progress indicator
* Dependency diagnostic information

**Build**
* Support out of command line / terminal build scenario - Dynamically generate build command to editor to launch correct build action.
* Enhance the intellisense and code action by adding roslyn analyzer support.
* Improve design time performance

**Test**
* Support out of command line / terminal test scenario - provide test launch command dynamically to editor.
* Support extensible test system provider.
* Test results collection and marking

**Debug**
* Integrate with debugger, together with build and test enhancement support out of command line break into test and debug scenario.
* Add endpoint to provider debugger launch information to editor.

## Engineering
* Agile and slimmer build
* Fast build options 
* Stabilize CI
* Better tests, decouple tests from common libraries and unskip tests
* Better tests, cleaner test organization and better readability

## Plugin system
* Out of process plugins to support pure portable plugins.
* Integrate `dotnet-projectmodel-server` with .NET project system, support side by side sdk and unify VS experience.
* Portable ScriptCS plugin