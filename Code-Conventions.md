# Code Conventions with clang-format
This document outlines the code conventions that I follow in my C++ projects, which are enforced through clang-format. clang-format is a tool that helps maintain a consistent code style by automatically formatting code according to predefined rules.

## Installation
To use clang-format, you need to install it on your system. Here's how to do it:

On Linux:
```bash
sudo apt-get install clang-format
```

<br>

On macOS:
```bash
brew install clang-format
```

<br>

On Windows:

Download the installer from the official LLVM website, or use a package manager like [Chocolatey](https://chocolatey.org/):

```bash
choco install clang-format
clang-format Configuration
```

<br>
<br>

## Clang-Format

To enforce the coding style, you need to create a .clang-format file in the root of your project. Copy and paste the following YAML configuration into the .clang-format file:

```yaml
---
BasedOnStyle: LLVM
IndentWidth: 4
TabWidth: 4
UseTab: Never
ColumnLimit: 0
NamespaceIndentation: All
IncludeBlocks: Preserve
SortIncludes: true
IncludeCategories:
  - Regex: '^<.*>'
    Priority: 1
  - Regex: '^".*"'
    Priority: 2
AllowShortBlocksOnASingleLine: true
ConstructorInitializerAllOnOneLineOrOnePerLine: false
ConstructorInitializerIndentWidth: 4
BreakConstructorInitializers: BeforeColon
IndentCaseBlocks: false
IndentCaseLabels: true
AllowShortIfStatementsOnASingleLine: WithoutElse
BreakBeforeBraces: Custom
BraceWrapping:
  AfterClass: true
  AfterFunction: true
  AfterNamespace: true
  AfterControlStatement: Never
  AfterCaseLabel: false
  BeforeElse: false
  IndentBraces: false
  AfterEnum: false
  AfterStruct: false
ReferenceAlignment: Right
PointerAlignment: Right
BinPackArguments: true
BinPackParameters: true
AlignAfterOpenBracket: Align
EmptyLineBeforeAccessModifier: Always
IndentAccessModifiers: true
```

<br>
<br>

## Explanation of Configuration

### BasedOnStyle: LLVM
This specifies that the formatting will follow the LLVM style as a base. This provides a solid starting point, and our customizations will overwrite the defaults where needed.

<br>

### IndentWidth: 4
Sets the number of spaces to use for indentation. This ensures that each level of indentation uses 4 spaces. Here's an example:

```cpp
// Before clang-format
int main() {
int a = 5;
    if (a > 0) {
     a++;
        }
    return a;
}

// After clang-format
int main() {
    int a = 5;
    if (a > 0) {
        a++;
    }
    return a;
}
```

<br>

### TabWidth: 4
This setting specifies that tabs, when used, will be displayed as 4 spaces wide. This works in tandem with IndentWidth, but since we are using spaces instead of tabs (UseTab: Never), it does not impact our project.

<br>

### UseTab: Never
This option ensures that tabs are never used for indentation, and only spaces are used. It overrides any global tab settings.

<br>

### ColumnLimit: 0
Setting this to 0 disables column width restrictions. This allows the code to wrap as needed without enforcing a fixed line length.

<br>

### NamespaceIndentation: All
This option forces indentation for namespaces. This keeps code inside namespaces well-aligned:

```cpp
// Before clang-format
namespace mynamespace {
int a = 5;
}

// After clang-format
namespace mynamespace {
    int a = 5;
}
```

<br>

### IncludeBlocks: Preserve
Preserves the current block structure of includes. This ensures that the ordering and grouping of include statements are not altered.

<br>

### SortIncludes: true
Sorts the includes alphabetically. This helps maintain organization in the code and prevents redundant imports.

<br>

### IncludeCategories
This defines how to group and prioritize include statements.

```yaml
IncludeCategories:
  - Regex: '^<.*>'
    Priority: 1
  - Regex: '^".*"'
    Priority: 2
```

This groups system and library includes first, followed by personal includes.

<br>

### AllowShortBlocksOnASingleLine: true
Allows short blocks (e.g., single-line functions or control structures) to stay on a single line. For example:

```cpp
// Before clang-format
if (a > 0) { a++; }

// After clang-format
if (a > 0) { a++; }
```

<br>

### ConstructorInitializerAllOnOneLineOrOnePerLine: false
This prevents all constructor initializers from being placed on a single line. They will be formatted one per line:

```cpp
// Before clang-format
MyClass::MyClass(int a, int b) : a(a), b(b) {}

// After clang-format
MyClass::MyClass(int a, int b)
    : a(a), b(b) {}
```

<br>

### BreakConstructorInitializers: BeforeColon
This ensures that constructor initializer lists are broken before the colon, providing better readability.

<br>

### IndentCaseBlocks: false & IndentCaseLabels: true
These settings control the indentation of case blocks and labels in switch statements. Case labels will be indented, while the block content will not:

```cpp
// Before clang-format
switch (x) {
case 1:
    doSomething();
    break;
case 2:
    doAnotherThing();
    break;
}

// After clang-format
switch (x) {
    case 1:
        doSomething();
        break;
    case 2:
        doAnotherThing();
        break;
}
```

<br>

### AllowShortIfStatementsOnASingleLine: WithoutElse
This allows short if statements to remain on a single line, but only if they don't have an else branch:

```cpp
// Before clang-format
if (a > 0) { a++; } else { a--; }

// After clang-format
if (a > 0) {
    a++;
} else {
    a--;
}
```

<br>

### BreakBeforeBraces: Custom
This customizes the placement of braces. For example, AfterClass, AfterFunction, and AfterNamespace indicate that braces should be placed on the next line after these elements.



























### BraceWrapping
The BraceWrapping configuration controls where braces should be placed in various structures, such as classes, functions, namespaces, and control statements.

#### AfterClass: true
Ensures that the opening brace for classes is placed on the next line after the class definition.

```cpp
// Before clang-format
class MyClass {
int x;
};

// After clang-format
class MyClass
{
    int x;
};
```

<br>

#### AfterFunction: true
Ensures that the opening brace for functions is placed on the next line after the function definition.

```cpp
// Before clang-format
void myFunction() {
    int x = 10;
}

// After clang-format
void myFunction()
{
    int x = 10;
}
```

<br>

#### AfterNamespace: true
Ensures that the opening brace for namespaces is placed on the next line after the namespace declaration.

```cpp
// Before clang-format
namespace MyNamespace { int x; }

// After clang-format
namespace MyNamespace
{
    int x;
}
```

<br>

#### AfterControlStatement: Never
Keeps the brace for control structures (e.g., if, for, while) on the same line as the control statement, like if (x > 0) { ... }.

```cpp
// Before clang-format
if (x > 0)
{
    doSomething();
}

// After clang-format
if (x > 0) {
    doSomething();
}
```

<br>

#### AfterCaseLabel: false
Does not add a newline after case labels in switch statements.

```cpp
// Before clang-format
switch (x) {
case 1:
    doSomething();
    break;

case 2:
    doSomething();
    break;
}

// After clang-format
switch (x) {
case 1:
    doSomething();
    break;
case 2:
    doSomething();
    break;
}
```

<br>

#### BeforeElse: false
Keeps the else on the same line as the closing brace of the if block, ensuring compact code.

```cpp
// Before clang-format
if (x > 0) {
    doSomething();
}
else {
    doAnotherThing();
}

// After clang-format
if (x > 0) {
    doSomething();
} else {
    doAnotherThing();
}
```

<br>

#### IndentBraces: false
Does not indent the braces for classes, functions, or other structures. The braces will align with the block they surround.

```cpp
// Before clang-format
class MyClass {
    void myFunction() {
        // code
    }
};

// After clang-format
class MyClass
{
    void myFunction()
    {
        // code
    }
};
```

<br>

#### AfterEnum: false
Keeps the brace for enums on the same line as the enum declaration.

```cpp
// Before clang-format
enum MyEnum
{
    Value1,
    Value2
};

// After clang-format
enum MyEnum {
    Value1,
    Value2
};
```

<br>

#### AfterStruct: false
Keeps the brace for structs on the same line as the struct declaration.

```cpp
// Before clang-format
struct MyStruct
{
    int x;
};

// After clang-format
struct MyStruct {
    int x;
};
```

<br>

### ReferenceAlignment: Right
Aligns references to the right of the type:

```cpp
// Before clang-format
int& x = a;

// After clang-format
int &x = a;
```

<br>

### PointerAlignment: Right
Aligns pointers to the right of the type:

```cpp
// Before clang-format
int* ptr;

// After clang-format
int *ptr;
```

<br>

### BinPackArguments: true & BinPackParameters: true
These settings control how function arguments and parameters are grouped into one line when possible. By enabling these options, clang-format will try to keep arguments and parameters on a single line if they fit.

#### BinPackArguments: true
```cpp
// Before clang-format
void myFunction(int a, int b, int c, int d) {}

// After clang-format
void myFunction(int a, int b, int c, int d) {}
```

<br>

#### BinPackParameters: true
```cpp
// Before clang-format
void myFunction(int a, int b, int c) {
    // code
}

// After clang-format
void myFunction(int a, int b, int c) {
    // code
}
```

<br>

### AlignAfterOpenBracket: Align
Ensures that parameters or arguments within brackets are aligned vertically after the opening bracket.

```cpp
// Before clang-format
void myFunction(
      int a,
int b,
    int c,
  int d) {
    // code
}

// After clang-format
void myFunction(
    int a,
    int b,
    int c,
    int d) {
    // code
}
```

<br>

### EmptyLineBeforeAccessModifier: Always
This option ensures that there is an empty line before any access modifiers (e.g., public, private, protected).

```cpp
// Before clang-format
class MyClass {
public:
    int x;
private:
    int y;
};

// After clang-format
class MyClass {

public:
    int x;

private:
    int y;
};
```

<br>

### IndentAccessModifiers: true
Ensures that access modifiers like public, private, and protected are indented consistently with the class body.

```cpp
// Before clang-format
class MyClass {
public:
int x;
};

// After clang-format
class MyClass {
    public:
        int x;
};
```
