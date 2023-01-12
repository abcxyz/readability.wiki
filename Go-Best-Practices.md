# Go Best Practices

We desire a consistent Go style in our code base. Even though the [Google Go style guide](https://google.github.io/styleguide/go/) and already provide many fundamental style decisions and best practices, there is still wiggle room for minor style inconsistency. It's more about keeping a _consistent_ preference rather than right or wrong.

The list here won't repeat what's already in the [Google Go style guide](https://google.github.io/styleguide/go/). Please reference that first. This list is also by no means thorough. If you find a style worth documenting, please reach out to one of the Go readability approver to add your practices to this page.

## Go Repo Structure

The folder structure should mostly follow: https://github.com/golang-standards/project-layout. In our projects, we often need a couple of more things. Here is an example:

```
.
├── apis            // All public APIs
│   └── v1alpha1    // APIs should be versioned
├── sdk             // Sometimes we need sdk/client libs for different languages
│   ├── go          // DO NOT have a separate Go modeul
│   └── java
├── cmd
│   ├── my-cli
│   └── my-service
├── docs
├── pkg
├── protos          // Often we define public APIs in protos and generate them to the apis folder
│   └── v1alpha1    // APIs should be versioned; generated Go code should go to apis/v1alpha1
├── scripts
├── terraform       // For terraform modules
└── test            // For integration/e2e tests
```

**IMPORTANT:** `./terraform` should only contain terraform modules related to the project. To check in terraform code that uses such modules to provision cloud resources (where you actually run `terraform apply`), checkout the https://github.com/abcxyz/infra repo.

## OSS Dependencies

We should use the following OSS dependencies for the corresponding tasks.

* https://github.com/sethvargo/go-envconfig for loading env config. Prefer using the wrapper https://github.com/abcxyz/pkg/tree/main/cfgloader.
* https://github.com/sethvargo/go-retry for generic retry logic
* https://github.com/lestrrat-go/jwx/v2 for all JWT operations; see usage example in https://github.com/abcxyzabcxyz/jvs.
* https://go.uber.org/zap for structured logging. Prefer initialization with https://github.com/abcxyz/pkg/tree/main/logging.
* https://github.com/spf13/cobra for building CLI
* https://github.com/spf13/viper for advanced config loading
* https://github.com/hashicorp/go-multierror for chaining errors

**NOTE:** Also check out https://github.com/abcxyz/pkg for commonly used utils we own.

## Testing

### Naming

Name the test in the format of Test[<Struct>_]<Function>[_<details>].

### Test Helper

* Test helper functions should be prefixed with test to differentiate from non-test functions, e.g. `testToken(testing.TB)`
* Pass `testing.TB` whenever possible instead of `*testing.T`

### Table-driven

[Table-driven tests](https://dave.cheney.net/2019/05/07/prefer-table-driven-tests) make it easier to write exhaustive test cases, especially for unit tests.

* Each test case should have a unique test name.
* Each test case should be an _inline struct_ with a name field (do not use a map).
* Test case names must be only lowercase letters and underscores (this makes targeted testing with -run easier).

```go
func TestPerson_GetName(t *testing.T) {
    t.Parallel()

    cases := []struct {
        name  string
        input string
    }{
        {
            name:  "with_an_apple",
            input: "...",
        },

        // github.com/abcxyz/pkg#5
        {
            name:  "with_a_banana",
            input: "...",
        },
    }

    for _, tc := range cases {
        tc := tc

        t.Run(tc.name, func(t *testing.T) {
            t.Parallel()

            // ...test...
        })
    }
}
```

### Parallelizable

As much as possible tests should be capable of running in parallel with all other tests. This includes sub-tests and table driven tests. Tests are marked as parallelizable with `t.Parallel()`. If a test cannot be parallelized, that is likely a bad encapsulation. Dependencies on the environment should be abstracted into an interface to maximize parallelization.

```go
func TestPerson_GetName(t *testing.T) {
    t.Parallel()

    cases := []struct {
        name  string
    }{
        // ...
    }

    for _, tc := range cases {
        tc := tc // IMPORTANT: don't shadow the test case

        t.Run(tc.name, func(t *testing.T) {
            t.Parallel()

            // ...test...
        })
    }
}
```

If a test cannot be parallelized, it must be documented inline as to why it
cannot be parallelized, and the conditions under which it could be parallelized
in the future.

```go
// This test cannot be parallelized because the pizza service is not threadsafe.
func TestSendPizza(t *testing.T) {
    // ...test...
}
```

### 
