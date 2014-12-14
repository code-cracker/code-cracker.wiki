# Diagnostic Ids

After discussions on issue [41](https://github.com/code-cracker/code-cracker/issues/41) we have decided on the format `CC0001` for the diagnostic ids.

| Analyzer                                        | ID     
| -------- 				                          | ------ 
| `AlwaysUseVarAnalyzer`                          | CC0001 
| `ArgumentExceptionAnalyzer`                     | CC0002 
| `CatchEmptyAnalyzer`                            | CC0003 
| `EmptyCatchBlockAnalyzer`                       | CC0004
| `EmptyObjectInitializerAnalyzer`                | CC0005
| `ForInArrayAnalyzer`                            | CC0006
| `IfReturnTrueAnalyzer`                          | CC0007
| `ObjectInitializerAnalyzer` (local declaration) | CC0008
| `ObjectInitializerAnalyzer` (assignment)        | CC0009
| `RegexAnalyzer`                                 | CC0010
| `RemoveWhereWhenItIsPossibleAnalyzer`           | CC0011
| `RethrowExceptionAnalyzer`                      | CC0012
| `TernaryOperatorAnalyzer` (return)              | CC0013
| `TernaryOperatorAnalyzer` (assignment)          | CC0014
| `UnnecessaryParenthesisAnalyzer`                | CC0015
| `CopyEventToVariableBeforeFireAnalyzer`         | CC0016
| `AutoPropertyAnalyzer`                          | CC0017
| `ExistenceOperatorAnalyzer`                     | CC0018
| `ConvertToSwitchAnalyzer`                       | CC0019
| `Convert Lambda to Method Group`                | CC0020 [#49](https://github.com/code-cracker/code-cracker/issues/49)
| `NameOfAnalyzer`                                | CC0021
| `IDisposable not assigned to a field is not being disposed` | CC0022 [#28](https://github.com/code-cracker/code-cracker/issues/28)
| `SealedAttributeAnalyzer`                       | CC0023
| `StaticConstructorExceptionAnalyzer`            | CC0024
| `EmptyFinalizerAnalyzer`                        | CC0025
| `Call extension method as an extension `        | CC0026 [#27] (https://github.com/code-cracker/code-cracker/issues/27)
| `Implement IEquatable<T> on Value Types`        | CC0027 [#60](https://github.com/code-cracker/code-cracker/issues/60)
| `Change from as operator to direct cast`        | CC0028 [#65](https://github.com/code-cracker/code-cracker/issues/65)
| `DisposablesShouldCallSuppressFinalizeAnalyzer` | CC0029
| `MakeLocalVariableConstWhenItIsPossibleAnalyzer`| CC0030
| `UseInvokeMethodToFireEventAnalyzer`            | CC0031
| `ShouldImplementIDisposable.Info`               | CC0032 [#30](https://github.com/code-cracker/code-cracker/issues/30)
| `ShouldImplementIDisposable.Warning`            | CC0033 [#30](https://github.com/code-cracker/code-cracker/issues/30)
| `Supress assignment of default value`           | CC0034 [#9](https://github.com/code-cracker/code-cracker/issues/9)
| `Reorder class`                                 | CC0035 [#76](https://github.com/code-cracker/code-cracker/issues/76)
| `Improve double/float comparisons`              | CC0036 [#25](https://github.com/code-cracker/code-cracker/issues/25)
| `Remove commented code`                         | CC0037 [#98](https://github.com/code-cracker/code-cracker/issues/98)
| `Convert method body to expression bodied member`| CC0038 [#101](https://github.com/code-cracker/code-cracker/issues/101)
| `use of stringbuilder when you have a while loop`                                              | CC0039 [#34](https://github.com/code-cracker/code-cracker/issues/34)
| `Warning potential null in fields, variables and arguments`                                              | CC0040 [#96](https://github.com/code-cracker/code-cracker/issues/96)
| `Align Equals on Variable Assignment statements`| CC0041 [#29](https://github.com/code-cracker/code-cracker/issues/29)
| `Invert loop for 0..n and n..0`                 | CC0042 [#87](https://github.com/code-cracker/code-cracker/issues/87)
| `"Not Any" to "All"`                            | CC0043 [#31](https://github.com/code-cracker/code-cracker/issues/31)
| `Excess parameters in methods`                  | CC0044 [#44](https://github.com/code-cracker/code-cracker/issues/44)
| `StringRepresentationRegularString`             | CC0045 [#93](https://github.com/code-cracker/code-cracker/pull/93)
| `StringRepresentationVerbatimString`            | CC0046 
| `PropertyPrivateSet`                            | CC0047 [#32](https://github.com/code-cracker/code-cracker/issues/32)
| `Change from string.Format to string interpolation` | CC0048 [#133](https://github.com/code-cracker/code-cracker/issues/133)
| `Simplify redundant Boolean comparisons` | CC0049 [#124](https://github.com/code-cracker/code-cracker/issues/124)
| `Convert Nullable<T> to T?` | CC0050
| `Remove async and return task directly` | CC0051 [#151](https://github.com/code-cracker/code-cracker/issues/151)
| `Detect read-only fields and fix adding the "readonly" modifier` | CC0052 [#86](https://github.com/code-cracker/code-cracker/issues/86)
| ``                                              | CC0053
| ``                                              | CC0054
| ``                                              | CC0055
| ``                                              | CC0056
| ``                                              | CC0057
| ``                                              | CC0058
| ``                                              | CC0059
| ``                                              | CC0060



Whenever an issue is ready to work and will produce an analyzer we should assign it a diagnostic id.