## Rules & Rulebooks

```ts
export interface Rule {
	Description: string,
	CheckName: string,
	Args: string
}

export interface Rulebook {
	Name: string,
	Description: string,
	Files: string[],
	Rules: Rule[]
}
```


## ConfigMate API

```ts
export interface cmRequest { 
	rulebook: string,
}

export interface cmResponse {
	passed: boolean,
	result_comment: string,
	token_list: Token[]
}

export interface Token {
	file: string,
	row: number,
	col: number,
	length: number
}
```


## DiagnosticProvider



 GUI <-> CLI
 TreeView > TreeDataProvider
 RulebookProvider: Data structures, data flow, .rulebook files
 ConfigFileProvider: Fetching of related files
 DiagnosticProvider: Responsibilities & interactions
 Hierarchy of data structures / flow of dependency injection