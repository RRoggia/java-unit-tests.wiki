### Add example for mock
commit 3263393

* Add tests that mocks database
* make use of `Stubber` to avoid calling a database: `doAnswer`, `doCallRealMethod`, `doNothing`, `doReturn`, `doThrow`
* make usage of `Matchers` to make test more generic: `any`, `anyBoolean`, `anyList` and so on ...

### Verify mock interactions
commit 64c0e00

* `verify` if the mock had its methods executed
* it can also be used with a `VerificationMode`: `times`, `only`, `never`, `atMost`, `atLeastOnce`, `atLeast`

### Add Stubber to throw exception when persisting
commit e33b8ee

* Use `doThrow` to mimic exception in database

### References
[Mockito javadoc](https://static.javadoc.io/org.mockito/mockito-core/2.18.3/org/mockito/Mockito.html)