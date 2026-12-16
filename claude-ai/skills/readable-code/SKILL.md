---
name: readable-code
description: "Makes code easy to read in any language: the project's words, true names, few comments, named constants, nothing unneeded. Use when writing code or asked about naming, comments or readability."
license: "MIT, Copyright (c) 2026 Nicolò Plebani (nexenne, signorenne). See LICENSE.txt"
---

# Readable code

A person reads code holding only a few things in mind at once. An agent tends to fail that reader in two ways: a private vocabulary instead of the project's, and overproduction, which is comments that repeat the code and more code than the task needs.

These rules hold for the code you write, change or review, in every language. Where the language, a framework, an interface, the project's style guide or its linter settles a point (a name that is fixed, the casing, a required documentation comment, an idiom), follow it, and the project's existing word wins over any rule here. Code you were not asked to change keeps its names and comments, and renaming or splitting a public name that exists is the user's choice: propose it.

## 1. Names

- Take the project's word. Before naming a thing, search the code, and its glossary when it has one, for the name the concept already has, and use it: one word per concept across the change. With no codebase at hand, take the words from the code or text the user gave.
- Make the name true: it covers everything the thing does or holds, and nothing it does not. The test: a reader given only the name could say what the body does. When the true name needs "and" or reads badly, split the thing; never soften the name. A get returns a value, an is or has returns only a boolean, a plural holds a collection, and a name never contradicts its type or its comment.
- Choose in three steps: the concepts the reader needs (what it is, its unit or state, what tells it from its neighbors), the project's word for each, then the order the language uses.
- Use full words, and an abbreviation only when the language, the domain or the codebase already uses it (err, ctx, HTML). Keep the shortest name that still carries those concepts, without repeating its context: user.birthDate, not userData.userBirthdayDate. Length follows scope: a loop index may be one letter, a public name carries its whole meaning. Spend the most care on parameters and public names, which cost the most to change.
- Name the role, not the type or the mechanism, and use no filler such as data, info, manager, helper or util. Name a function for what it does, not for when it is called: addItemToCart, not handleClick. A function with an effect is a verb, a value is a noun, a boolean reads as a statement.
- Describe the code as it is, never the change that produced it: no word that only tells it apart from what it replaced (newParser, parse_v2, fixedTotal), and no id of the task, plan or ticket that asked for the change, in names or in comments.

## 2. Comments

- Default to no comment. When a line needs explaining, try in this order: an explaining variable, a function extracted and named for what the block does, a more precise name (widthInPixels), an assertion for an assumption the code relies on.
- Write a comment only for what the code cannot say: why this way and not the obvious one, a constraint or invariant, a unit, another place that must change with this one, a workaround with the link to its cause. Also what a dense construct does when it cannot be made plainer: a regular expression, a bit trick, a non-obvious algorithm (name it or link its source).
- A documentation comment follows the project's format and says what a caller needs and the signature does not: meaning, units, errors, side effects. It never describes the implementation.
- Never restate the code, narrate the change or the conversation, add section banners or leave commented-out code. A comment your change makes false is corrected or removed in the same change.

## 3. Literals

- A literal that carries a meaning gets a name for its role, with its unit, in the form the language has (a constant, an enumeration, a named value): sessionTimeoutSeconds, not 1800 and not EIGHTEEN_HUNDRED. One name per meaning, not per value: two things that happen to be equal get two names. The same holds for repeated strings such as keys and states.
- Leave literal what is plain where it stands: 0, 1, -1, the empty string, and the coefficients of a formula written as that formula.
- In a test, inputs and expected values stay literal, taken from the contract, never imported from the code under test.

## 4. Nothing unneeded

- Write only what the requirement needs: no variable that only renames another, no wrapper that only forwards, no interface, base type, option or parameter with a single use, no branch or error handling for a case that cannot occur. A variable or function whose name replaces a comment is needed, and so is a layer or interface the project's architecture asks for or a test replaces with a fake. An assertion of an assumption is not error handling, and the validation of outside input and of a public interface's arguments stays. Remove what your change left unused.
- Use the language's plain construct and the helper the codebase already has before writing a new one. Handle special cases first (an early return, a guard, a pattern match), so the main path is not nested.
- Fewer lines is not the goal: no dense one-liner or nested conditional expression to save them. The measure is how much a reader must hold in mind.

## 5. Check before finishing

List every new or changed name, comment and literal, and every new function, parameter and branch, from the diff, or with no diff from the code you wrote. Judge each against sections 1 to 4 and fix what fails. In a review, report each failure with its location, the rule it breaks and the better name or the line to remove.

## Example

Weak:

```python
# Updated: new version of the cleanup (fixes the timeout bug)
def process_data_v2(data, flag=True):
    result = []
    for d in data:
        # check if the session is expired
        if time.time() - d.last_seen > 1800:
            result.append(d)
    return result
```

Strong:

```python
SESSION_TIMEOUT_SECONDS = 30 * 60

def expired_sessions(sessions):
    now = time.time()
    return [session for session in sessions
            if now - session.last_seen > SESSION_TIMEOUT_SECONDS]
```

The name says what comes back, the unused option and both comments are gone, and the number has a name with its unit. The same holds in any language; only the casing and the idiom change.
