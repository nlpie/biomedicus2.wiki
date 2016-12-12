Spacing and formatting should use defaults for IntelliJ idea, except with optionally putting field annotations on the same line if you want to.

### Methods
Should ideally...
- take 0 or 1 arguments, and try to minimize, and if they're taking 5+ arguments consider creating a class.
- not modify the values of their arguments, unless necessary. If they do it needs to be well documented. If a method is returning something it needs to be the return value of the method.
- fit with in a single screen, but more importantly they should 

### Performance
- Use primitive types rather than their wrapped type: int instead of Integer
- Avoid string manipulation whenever possible, see if you can do you analysis without copying or editing strings. Avoid toLowerCase() instead adjust your algorithms to ignore case.
- **Don't repeat yourself** - Do not repeat work.
    - Don't create identical objects multiple times.
    - If two processors both need something as a prerequisite make that prerequisite into its own type and store it before the two processors that need it. For example if the processors A and B both perform task C conditionally, split your pipeline into the processors A1, B1 -> C -> A2, B2
    - Example to avoid: using String::matches or Pattern.compile on a static string inside a commonly-used work method, this will recompile that pattern every time the method is called, instead store the compiled Pattern as a field or a static.

### Testing and Maintainability
- **Don't repeat yourself** - any fragment of code longer than a few lines that accomplishes the same theoretical task should not appear in more than one place, it should be refactored into a method and the method called from both places.
- Keep methods and classes succinct, the goal should be code with "Obviously no deficiencies." This will make testing easier.
- Methods should have a minimum number of control flow routes through them, ideally 1. Keep branching via if and switch statements to a minimum and keep methods that control this branching and methods that do work separate. Again makes testing easier.
- use [Preconditions](https://github.com/google/guava/wiki/PreconditionsExplained) and @Nullable annotations to make parameter contracts explicit and fail-fast.
- avoid methods that return null, use the Optional type instead.
- Debug statements, and dead code should be removed before being pushed to a production branch.

### Logging

- Use the slf4j framework, do not use System.out.println in anything except for main() methods.
- Log relevant system information but be careful not to leak any document data in logs.

