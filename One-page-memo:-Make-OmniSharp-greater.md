## Scenario Enhancement: Restore -> Build -> Test -> Debug (RBTD)

**Restore**

_Restore scenario is supported today in OmniSharp. When it is enabled, a project is restored automatically when unresolved dependencies is found. However the experience is not perfect today. Frequent and duplicate restore happens especially to large project. Restore is commonly expensive given the network and disk operations. In addition the frequent restore make UI very noisy in VS Code._
* Avoid duplicate restore. The work can be done together with _Restore throttle_ after `dotnet-projectmodel-server` integration.
* Restore throttle. The idea is to put restore request in a queue to slow down the operations. During the process duplicate requests can be combined and operation can be arranged in proper order based on it's dependency graph. Plus throttle to smooth the process.
* Progress indicator - provide endpoint to indicate the restore process to enable progress UI represent in editor.
* Dependency diagnostic information - for unresolved dependency, mismatch (both downgrade and upgrade) provide detailed structured diagnostic information to editor to enable readable editor error notification.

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