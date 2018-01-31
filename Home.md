# transwarp wiki

## New features

- Use the Conan package manager and possibly deploy a package 
- Investigate if the scheduling of tasks can be improved in terms of runtime and memory
- Improve error reporting at compile time when the parent results do not fit the child's functor
- Add a means of displaying the output type name of each node in the dot graph 

## New bugs and code improvements

- Running the test target many times in release mode crashes on the Mac
- Upgrade catch unit test framework to latest version
- disable parallel build for continuous integration to prevent random build errors
- constexpr variables shouldn’t use const as that is implicit