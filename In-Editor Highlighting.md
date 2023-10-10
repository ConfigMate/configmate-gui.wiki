## Syntax Highlighting

[Syntax Highlighting](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide) determines the color and style of source code displayed in the Visual Studio Code editor. It is responsible for colorizing keywords like `if` or `for` in JavaScript differently than strings and comments and variable names.

- [Defining a Color Theme](https://code.visualstudio.com/api/extension-guides/color-theme#syntax-colors)
- [Text Decorator](https://github.com/microsoft/vscode-extension-samples/tree/main/decorator-sample)

------------
## Semantic Highlighting

[Semantic Highlighting](https://code.visualstudio.com/api/language-extensions/semantic-highlight-guide) is an addition to syntax highlighting that allows language servers to provide additional token information based on the language server's knowledge on how to resolve symbols in the context of a project. Themes can opt in to use semantic tokens to improve and refine the syntax highlighting from grammars. The editor applies the highlighting from semantic tokens on top of the highlighting from grammars. 

- [Semantic Tokens sample](https://github.com/microsoft/vscode-extension-samples/tree/main/semantic-tokens-sample) 

------------
## Scope Inspector

The [scope inspector](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide#scope-inspector) tool allows you to explore what semantic tokens are present in a source file and what theme rules they match to. To see semantic token, use a built-in theme (for example, Dark+) on a TypeScript file.

- [Diagnostic Related Information Generator](https://github.com/microsoft/vscode-extension-samples/tree/main/diagnostic-related-information-sample) - This sample generates diagnostics with related information which can be seen in Problems view and in the editor.
## TextMate

VS Code uses TextMate grammars as the main tokenization engine. TextMate grammars work on a single file as input and break it up based on lexical rules expressed in regular expressions.

- [`vscode-textmate` Package](https://github.com/microsoft/vscode-textmate) 
- [TextMate 1.x Manual [Language Grammars]](https://macromates.com/manual/en/language_grammars)
- [Intro to TextMate Grammars](https://www.apeth.com/nonblog/stories/textmatebundle.html)
- [Oniguruma Syntax for Regex](https://macromates.com/manual/en/regular_expressions)

