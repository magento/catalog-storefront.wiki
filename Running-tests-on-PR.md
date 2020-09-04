
:exclamation: Automated tests can be triggered manually with an appropriate comment:
- `@magento run all tests` - run or re-run all required tests against the PR changes
- `@magento run <test-build(s)>` - run or re-run specific test build(s)
For example: `@magento run Unit Tests`

`<test-build(s)>` is a comma-separated list of build names. Allowed build names are:

1. `Database Compare`
2. `Functional Tests CE`
3. `Functional Tests EE`,
4. `Functional Tests B2B`
5. `Integration Tests`
6. `Magento Health Index`
7. `Sample Data Tests CE`
8. `Sample Data Tests EE`
9. `Sample Data Tests B2B`
10. `Static Tests`
11. `Unit Tests`
12. `WebAPI Tests`
