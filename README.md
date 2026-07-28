Taipan is an improved Python, a lot of things people think Python should have are in Taipan: actual constants, readonly variables, enforced typing, cleaner enums and null-safety operators along with a path to native-speed compilation when your code is fully typed

- `const NAME = value` -- actual constants, you can never change these once they are set
- `readonly NAME = value` -- read-only variables/containers, it's in the name, you can only 'read' these variables 
- Forced static typing on annotated functions, e.g. `def add(a: int, b: int) -> int:`, if the function is set to only take integers it will only take integers
- `enum Name: ...` -- cleaner enum syntax, no imports or classes, it's a lot easier to use enum's now.
- `user?.name` and `value ?? default` -- null-safety operators, no crashes when you use None for anything
- Useful error messages: what happened, why didn't it work and where it happened. You can just look at the error and it tells you exactly what went wrong
- Two working backends: compile to plain Python (works everywhere, full library compatibility), or compile a restricted numeric subset straight to a native executable via C
