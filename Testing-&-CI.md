WIP

See #72 & #96.

A special project `tests/Spreads.Core.xUnit` is integrated with Travis. It tests embedded native libraries and .NET Core on Linux. Only small part of tests is there.

Later it will depend on all Spreads packages and link to test files from other projects (when test runner support for NUnit is stable, we will not migrate to xUnit, rather will migrate back in this CI project)