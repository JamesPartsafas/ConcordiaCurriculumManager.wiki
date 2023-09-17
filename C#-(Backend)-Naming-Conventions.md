# Coding Conventions
_Generally follow the Microsoft Coding Convention for [C# identifier naming rules and conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names) and [Common C# code conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions). The following is a general summary:_

## Naming Rules:

- Identifiers must start with a letter or underscore (_). 
- They can contain various Unicode characters, digits, and special characters.
- You can use the @ prefix for identifiers that match C# keywords **if absolutely needed**.

Here is a table to summarize the notation for different types of identifiers

| Object Name               | Notation   | Plural | Abbreviation | Allowed Chars      | Underscores |
|:-------------------------:|:----------:|:------:|:------------:|:------------------:|:-----------:|
| Namespace name            | PascalCase | Yes    | No           | [A-z][0-9]         | No          |
| Class name                | PascalCase | No     | No           | [A-z][0-9]         | No          |
| Constructor name          | PascalCase | No     | No           | [A-z][0-9]         | No          |
| Method name               | PascalCase | Yes    | No           | [A-z][0-9]         | No          |
| Method arguments          | camelCase  | Yes    | Yes          | [A-z][0-9]         | No          |
| Local variables           | camelCase  | Yes    | Yes          | [A-z][0-9]         | No          |
| Constants name            | PascalCase | No     | No           | [A-z][0-9]         | No          |
| Field name Public         | PascalCase | Yes    | Yes          | [A-z][0-9]         | No          |
| Field name Private        | _camelCase | Yes    | Yes          | _[A-z][0-9]        | Yes         |
| Properties name           | PascalCase | Yes    | Yes          | [A-z][0-9]         | No          |
| Delegate name             | PascalCase | No     | Yes          | [A-z]              | No          |
| Enum type name            | PascalCase | No     | No           | [A-z]              | No          | 

## Naming Conventions:

- Interface names start with a capital "I" prefix.
- Attribute types end with "Attribute."
- Enums use singular nouns for non-flags and plural nouns for flags.
- Avoid consecutive underscores.
- Use meaningful and descriptive names.
- Prefer clarity over brevity.
- No need to change names created by Visual Studio designer tools to fit these guidelines (.editorconfig file is configured).
- Migration names should always be in PascalCase

For more details visit the provided links.