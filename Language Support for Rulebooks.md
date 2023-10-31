## Declarative Language Features

- Syntax highlighting
- Snippet completion
- Bracket matching
- Bracket autoclosing
- Bracket autosurrounding
- Comment toggling
- Auto indentation
- Folding (by markers)

Examples: [html](https://github.com/microsoft/vscode/tree/main/extensions/html), [css](https://github.com/microsoft/vscode/tree/main/extensions/css) and [typescript-basic](https://github.com/microsoft/vscode/tree/main/extensions/typescript-basics) extensions (bundled with VS Code)
#### Declarative Language Guides

- [Syntax Highlight guide](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide): Write a simple TextMate grammar & convert it into a VS Code extension.
- [Snippet Completion guide](https://code.visualstudio.com/api/language-extensions/snippet-guide): Bundle a set of snippets into an extension.
- [Language Configuration guide](https://code.visualstudio.com/api/language-extensions/language-configuration-guide): Define a **language configuration** for any programming language. Controls basic editing features such as:
	- comment toggling
	- bracket matching/surrounding
	- region folding (legacy)
- [Defining a Color Theme](https://code.visualstudio.com/api/extension-guides/color-theme#syntax-colors)
- [Text Decorator](https://github.com/microsoft/vscode-extension-samples/tree/main/decorator-sample)

## Programmatic Language Features

[Programmatic Language Features Documentation](https://code.visualstudio.com/api/language-extensions/programmatic-language-features)

Commonly used features:
- Hover information ([`vscode.languages.registerHoverProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerHoverProvider))
- Auto completion ([`vscode.languages.registerCompletionItemProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerCompletionItemProvider))
- Jump to definition ([`vscode.languages.registerDefinitionProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerDefinitionProvider))
- Error checking
- Formatting
- Refactoring
- Folding

![](https://code.visualstudio.com/assets/api/language-extensions/overview/multi-ls.png)

[Example: Typescript Language Features extension](https://github.com/microsoft/vscode/tree/main/extensions/typescript-language-features)
### Semantic Highlighting

- [Semantic Tokens sample](https://github.com/microsoft/vscode-extension-samples/tree/main/semantic-tokens-sample)
- [Semantic Highlight Guide | Visual Studio Code Extension API](https://code.visualstudio.com/api/language-extensions/semantic-highlight-guide)
- [Scope inspector](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide#scope-inspector)
## Providing Guidance for Writing Rulebooks

### Code Completion Proposals

Code completions provide context sensitive suggestions to the user.
![Code Completion prompting variable, method, and parameter names while writing code](https://code.visualstudio.com/assets/api/language-extensions/language-support/code-completion.gif)

*Language Server Protocol*: 
In the response to the `initialize` method, your language server needs to announce that it provides completions and whether or not it supports the `completionItem\resolve` method to provide additional information for the computed completion items.

```json
{
    ...
    "capabilities" : {
        "completionProvider" : {
            "resolveProvider": "true",
            "triggerCharacters": [ '.' ]
        }
        ...
    }
}
```

*Implementation*:
```ts
class GoCompletionItemProvider implements vscode.CompletionItemProvider {
    public provideCompletionItems(
        document: vscode.TextDocument, position: vscode.Position, token: vscode.CancellationToken):
        Thenable<vscode.CompletionItem[]> {
    ...
    }
}

export function activate(ctx: vscode.ExtensionContext): void {
    ...
    ctx.subscriptions.push(getDisposable());
    ctx.subscriptions.push(
        vscode.languages.registerCompletionItemProvider(
            GO_MODE, new GoCompletionItemProvider(), '.', '\"'));
    ...
}
```

> **Basic**: You don't support resolve providers.
> **Advanced**: You support resolve providers that compute additional information for completion proposal the user selects. This information is displayed along-side the selected item.

### Symbols

#### Hover Information

Hovers show information about the symbol/object that's below the mouse cursor. This is usually the type of the symbol and a description.

![Showing details about a workspace and a method when hovering over them](https://code.visualstudio.com/assets/api/language-extensions/language-support/hovers.gif)

*Language Server Protocol*: In the response to the `initialize` method, your language server needs to announce that it provides hovers.

```json
{
    ...
    "capabilities" : {
        "hoverProvider" : "true",
        ...
    }
}
```

*Language Server*: In addition, your language server needs to respond to the `textDocument/hover` request.

*Implementation*:
```ts
class GoHoverProvider implements HoverProvider {
    public provideHover(
        document: TextDocument, position: Position, token: CancellationToken):
        Thenable<Hover> {
    ...
    }
}

export function activate(ctx: vscode.ExtensionContext): void {
    ...
    ctx.subscriptions.push(
        vscode.languages.registerHoverProvider(
            GO_MODE, new GoHoverProvider()));
    ...
}
```

> **Basic**: Show type information and include documentation if available.
> **Advanced**: Colorize method signatures in the same style you colorize the code.

