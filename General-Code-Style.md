### Motivation

**We care about code style because good style makes us faster and prevents errors.**

**Code should be written well for easy reading,** even if it initially takes more effort to write it that way. We write code once, but we may re-read that same code many times. We frequently review our own code and read each other's code. When we have to add or change something later, we often have to read the code again to remember what it does. Our up-front investment in good code style pays off many times in the future.

**With regular practice, good code style becomes effortless and natural.** You will read and understand clean code faster, and you will become annoyed when you have to slow down to read badly formatted code. Keep your teammates happy and productive by always writing in good code style.

#### Influences

Before we learned to write in code, we spent most of our lives reading and writing in English. **Therefore, we will attempt to make our code similar to natural English.** We will use the spacing and punctuation conventions of English where possible so that our code reads as easily as English.

We also draw many of the rules below from the prevailing conventions of the worldwide programming community and top open-source projects. Outside references help us build consensus amongst ourselves and with newcomers to our team.

#### Noise Reduction

**Using fewer symbols helps us focus on the logic of the code.** We prefer languages such as Ruby and CoffeeScript that allow omission of braces, parentheses, and other superfluous keywords and punctuation.

#### Succinctness

In most cases, **shorter code is better.** Less code means we spend less time reading.

However, we should not sacrifice clarity just to get shorter code. Code that has been shortened with esoteric symbols can be harder to read, and abbreviations are often vague and confusing, defeating the objective of quick reading and understanding.

### Specific Guidelines

#### Line Breaks

In general, **fewer lines of code are better,** so we can see more of the code structure and functionality at one time without scrolling. However, we should not combine statements on one line just to reduce the number of lines, except for trivial functions and postfix conditionals and comprehensions:

    # Ruby
    def do_nothing; end

    # JavaScript
    var callback = function { return true; };

    # CoffeeScript
    return unless someVariable?.match /\S/
    doubles = (number * 2) for number in numbers

**When a line runs long (over 110 columns),** we break it into multiple lines so that we don't have to scroll horizontally. Horizontal scrolling is worse than vertical scrolling, so we prefer to have extra lines instead of overly long lines.

#### Comments

**Use comments sparingly.** Here are some good reasons to comment:

- to explain the purpose of a function or variable (though the purpose of each function or variable should be obvious from its name)
- to explain something tricky that might not make sense later on
- to note things to do later: `// TODO: Refactor this code.`
- to note bugs that need to be fixed: `// FIX: This fails when input is blank.`

**Avoid inline comments.** We prefer to put comments on the line above and comment the entire line.

**Do not use `/*` and `*/` to mark comments.** Instead, we use `//` or `#` to start comments, which continue through the end of the line. When commenting multiple lines, precede each line with `//` or `#`.

**Add a space after each `//` and `#`** to make the following word easier to read.

**Write comments in whole sentences** with first letter capitalized and ending periods.

#### Variable and Function Names

**Do not use `my` as a name prefix.**

Boolean variables should be named as adjectives or as phrases starting with `is`, `has`, or `can`:

    hidden
    disabled
    isLoggedIn
    hasAccessRights
    canDeleteItems

Other variables (excluding booleans and functions) should have names that end in a noun word describing what kind of data is stored in the variable. Be specific: if a variable contains a link to an image, a good name would be `imageUrl`, but `image` is not specific enough because it implies that the variable itself contains raw image data. After choosing a specific end word, prefix adjectives to the variable name as needed to prevent ambiguity.

Function names should start with a present-tense verb.

If the function takes arguments, it's helpful if the last word of the function name describes the first argument:

    disableUser(user)
    getSummaryFromWebPage(httpResponse.body)

#### Abbreviations

**Do not use abbreviations.** Your abbreviations may not make sense to someone else, and in a few months, they may not make sense to you either. We should not waste our mental energy on deciphering and remembering arbitrary abbreviations. Avoid the trouble and spell everything out.

**Loop iterator variables are NOT excepted from this rule.** Instead of `i` and `j`, use names that describe what you are iterating, such as `rowIndex` or `userIndex`.

**There are very few allowed exceptions:** `el` (element), `arg` (argument), `attr` (attribute), `param` (parameter), `url`, `uri`, `http`, `ajax`, `json`, `ssl`, and `ssh`.

#### Variable and Function Case

**Each code language has its own name-case conventions.** We adhere to the commonly accepted conventions of each language so that newcomers will feel at home with our code, no matter which languages they work with.

In all languages, we use:
- `ALL_CAPS_UNDERSCORE_CASE` for constant values
- `CapitalizedCamelCase` for class names
  - except in CSS/Sass/SCSS, where class names are `hyphen-case`

| Language | Variable/Function Names |
| -------- | ----------------------- |
| CoffeeScript | `camelCase` |
| CSS Classes | `hyphen-case` |
| CSS Element IDs | `underscore_case` |
| Java | `camelCase` |
| JavaScript | `camelCase` |
| jQuery Elements | `$camelCase` (`$` prefix also appears in Angular) |
| Objective C | `camelCase` (follow [[Apple Coding Guidelines|https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html#//apple_ref/doc/uid/10000146-SW1]]) |
| PHP | `camelCase` |
| Python | `underscore_case` (follow [[PEP 8|https://www.python.org/dev/peps/pep-0008]]) |
| Ruby | `underscore_case` |
| Sass mixins | `underscore_case` |
| Sass variables | `$ALL_CAPS_CASE` (used as constant values) |
| Shell Scripts | `underscore_case` |
| TypeScript | `camelCase` |

#### Strings

For string literals, we prefer single quotes instead of double quotes (except in JSON; some JSON parsers don't handle single quotes correctly).

However, when mixing string literals and variable expressions, **we use interpolated strings in languages that support them:**

     # CoffeeScript
     "Hello, #{firstName}!"

     # Ruby
     "Hello, #{firstName}!"

     # PHP
     "Hello, {$firstName}!"

#### Spacing

**If any of the below spacing rules conflict, favor the rule that adds space,** except at the end of a line. 
We do not puts spaces at the end of a line except in Markdown, to force a new-line character.

**Indent using two spaces per level. Do not use tab characters.** The closing brace of a code block should have the same indentation level as the statement that opened the block. Any `else` block should start on the same line as the closing brace of the preceding `if` block.

    if (condition) {
      ...
    } else {
      ...
    }

**Put a space after keywords** such as `if`, `else`, `while`, `for`, `switch`, etc. This makes it easy to tell them apart from function calls. **These keywords are not functions,** and we don't want them to look like functions, because that is confusing.

**Put space before and after all operators,** including `=`, `==`, `!==`,  `||`, `&&`, `|`, `&`, `^`, `+`, `-`, `*`, `/`, `**`, `<<`, `>>`, `+=`, `*=`, `/=`, `**=`, `<<=`, and `>>=`.

**Do not put space after `!`** when used to negate a boolean expression.

**Follow these context-specific rules** for spacing before and after other symbols:

| | Context | Space | Example |
| ------ | ------- | ------ | ----- | ------- |
| `,` | Argument separator | After | `call(this, items, callback)` |
| `;` | Line ending | None | `alert('Hello');` |
| `;` | Loop statement | After | `for (var i = 0; i < MAX; i++) {` |
| `:` | Key-value separator | After | `firstName: 'John',` |
| `:` | Ternary operator | Around | `result = condition ? 'this' : 'that'` |
| `?` | Ternary operator | Around | `result = condition ? 'this' : 'that'` |
| `?` | Existence operator | None | `if user?.hasAccess 'admin'` |
| `(` | Expression group | Before | `if (result) {` |
| `)` | Expression group | After | `while (condition) {` |
| `{` | Code block | Around | `function() { return true; }` |
| `}` | Code block | Around | `} else {` |
| `{` | Hash object literal | None | `colors = {red: '#f00', blue: '#00f'}` |
| `}` | Hash object literal | None | `ages = {'Angela': 9, 'George': 7}` |
| `[` | Hash object  access | None | `backgroundColor = colors['red']` |
| `]` | Hash object access | None | `var age = ages[name];` |
| `[` | Array literal | None | `sort(['Tom', 'Dick', 'Harry'])` |
| `]` | Array literal | None | `sum([2, 5, 6, 8, 10, 14])` |

#### File Names

We use `underscore_case.ext` when naming code and other asset files (such as images, fonts, videos, etc.). Some languages may override this convention, such as Java, where each class file is named as `CapitalizedCamelCase.java` to match the name of the class contained.