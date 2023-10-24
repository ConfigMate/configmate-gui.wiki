### Rulebooks

#### Overview

Rulebooks are essentially sets of rules that can be applied to various files or projects. Each rulebook is represented as a JSON file and contains metadata such as the rulebook's name, description, associated files, and the rules themselves.

#### Implementation

- **RulebookFile**: Represents a single rulebook. It extends the `vscode.TreeItem` class, which allows it to be displayed in the VS Code tree view. Each `RulebookFile` has:
    
    - `label`: The name of the rulebook.
    - `command`: The command to execute when the rulebook is clicked.
    - `filepath`: The path to the rulebook file.
    - `rulebook`: The actual rulebook data, in the form of a Rulebook object.

```ts
interface Rulebook {
	Name: string,
	Description: string,
	Files: string[],
	Rules: Rule[]
}

interface Rule {
	Description: string,
	CheckName: string,
	Args: string
}
```

- **RulebookFileProvider**: Implements the `vscode.TreeDataProvider` interface. This class is responsible for:
    
    - Providing rulebook items to the tree view.
    - Reading and writing rulebooks to the file system.
    - Parsing rulebooks.
    - Handling rulebook-related commands such as adding, deleting, and saving rulebooks.

#### Interactions

- Rulebooks can be opened, refreshed, added, and deleted directly from the tree view.
- Rulebooks can also have associated config files, which can be viewed and managed through interactions in the tree view.

### ConfigFiles

#### Overview

ConfigFiles are supplementary files that can be associated with a rulebook. They might contain configurations or additional data that a rulebook might need to apply its rules.

#### Implementation

- **ConfigFile**: Represents a single configuration file. Like `RulebookFile`, it extends the `vscode.TreeItem` class. Each `ConfigFile` has:
    
    - `label`: The name of the config file.
    - `filePath`: The path to the config file.
    - `command`: The command to execute when the config file is clicked.

- **ConfigFileProvider**: Implements the `vscode.TreeDataProvider` interface. This class is responsible for:
    
    - Providing config file items to the tree view.
    - Reading and writing config files to the file system.
    - Handling config file-related commands such as adding and deleting config files.

#### Interactions

- ConfigFiles can be opened and deleted directly from the tree view.
- When a rulebook is selected in the tree view, its associated config files are displayed, allowing developers to quickly view and manage the configurations related to a specific rulebook.
