The ConfigMate program is run upon activation of the extension and is available at port 8080. The following interfaces are used to enforce the data structure of requests and responses. Tokens provide the details needed by the DiagnosticsProvider to provide accurate in-editor feedback on errors.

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
