
[Language Client & Server](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide) 

## Language Server Protocol

By standardizing the communication between a Language Server (a static code analysis tool) and a Language Client (usually a source code editor), the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) allows extension authors to write one code analysis program and reuse it in multiple editors.
### [Language Server Protocol Specification](https://microsoft.github.io/language-server-protocol/specification)

|VS Code API|LSP method|
|---|---|
|[`createDiagnosticCollection`](https://code.visualstudio.com/api/references/vscode-api#languages.createDiagnosticCollection)|[PublishDiagnostics](https://microsoft.github.io/language-server-protocol/specification#textDocument_publishDiagnostics)|
|[`registerCompletionItemProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerCompletionItemProvider)|[Completion](https://microsoft.github.io/language-server-protocol/specification#textDocument_completion) & [Completion Resolve](https://microsoft.github.io/language-server-protocol/specification#completionItem_resolve)|
|[`registerHoverProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerHoverProvider)|[Hover](https://microsoft.github.io/language-server-protocol/specification#textDocument_hover)|
|[`registerSignatureHelpProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerSignatureHelpProvider)|[SignatureHelp](https://microsoft.github.io/language-server-protocol/specification#textDocument_signatureHelp)|
|[`registerDefinitionProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerDefinitionProvider)|[Definition](https://microsoft.github.io/language-server-protocol/specification#textDocument_definition)|
|[`registerTypeDefinitionProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerTypeDefinitionProvider)|[TypeDefinition](https://microsoft.github.io/language-server-protocol/specification#textDocument_typeDefinition)|
|[`registerImplementationProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerImplementationProvider)|[Implementation](https://microsoft.github.io/language-server-protocol/specification#textDocument_implementation)|
|[`registerReferenceProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerReferenceProvider)|[References](https://microsoft.github.io/language-server-protocol/specification#textDocument_references)|
|[`registerDocumentHighlightProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerDocumentHighlightProvider)|[DocumentHighlight](https://microsoft.github.io/language-server-protocol/specification#textDocument_documentHighlight)|
|[`registerDocumentSymbolProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerDocumentSymbolProvider)|[DocumentSymbol](https://microsoft.github.io/language-server-protocol/specification#textDocument_documentSymbol)|
|[`registerCodeActionsProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerCodeActionsProvider)|[CodeAction](https://microsoft.github.io/language-server-protocol/specification#textDocument_codeAction)|
|[`registerCodeLensProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerCodeLensProvider)|[CodeLens](https://microsoft.github.io/language-server-protocol/specification#textDocument_codeLens) & [CodeLens Resolve](https://microsoft.github.io/language-server-protocol/specification#codeLens_resolve)|
|[`registerDocumentLinkProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerDocumentLinkProvider)|[DocumentLink](https://microsoft.github.io/language-server-protocol/specification#textDocument_documentLink) & [DocumentLink Resolve](https://microsoft.github.io/language-server-protocol/specification#documentLink_resolve)|
|[`registerColorProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerColorProvider)|[DocumentColor](https://microsoft.github.io/language-server-protocol/specification#textDocument_documentColor) & [Color Presentation](https://microsoft.github.io/language-server-protocol/specification#textDocument_colorPresentation)|
|[`registerDocumentFormattingEditProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerDocumentFormattingEditProvider)|[Formatting](https://microsoft.github.io/language-server-protocol/specification#textDocument_formatting)|
|[`registerDocumentRangeFormattingEditProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerDocumentRangeFormattingEditProvider)|[RangeFormatting](https://microsoft.github.io/language-server-protocol/specification#textDocument_rangeFormatting)|
|[`registerOnTypeFormattingEditProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerOnTypeFormattingEditProvider)|[OnTypeFormatting](https://microsoft.github.io/language-server-protocol/specification#textDocument_onTypeFormatting)|
|[`registerRenameProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerRenameProvider)|[Rename](https://microsoft.github.io/language-server-protocol/specification#textDocument_rename) & [Prepare Rename](https://microsoft.github.io/language-server-protocol/specification#textDocument_prepareRename)|
|[`registerFoldingRangeProvider`](https://code.visualstudio.com/api/references/vscode-api#languages.registerFoldingRangeProvider)|[FoldingRange](https://microsoft.github.io/language-server-protocol/specification#textDocument_foldingRange)|

### Guides

-  [Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide): Implement a Language Server extension
### Examples

- [LSP sample](https://github.com/microsoft/vscode-extension-samples/tree/main/lsp-sample) 
![multi-editor](https://code.visualstudio.com/assets/api/language-extensions/overview/multi-editor.png)
