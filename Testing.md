# Integration Tests

The [Testing API](https://code.visualstudio.com/api/extension-guides/testing) allows Visual Studio Code extensions to discover tests in the workspace and publish results. Users can execute tests in the Test Explorer view, from decorations, and inside commands.

Using [VS Code's provided testing suite](https://code.visualstudio.com/api/working-with-extensions/testing-extension), tests run inside a special instance of VS Code called the **Extension Development Host**, and have full access to the VS Code API. These are integration tests that go beyond unit tests (which can run without a VS Code instance).

## Files

### Test Script

`src/test/runTest.ts` uses the `@vscode/test-electron` API to simplify the process of downloading, unzipping, and launching VS Code with extension test parameters. 

The `@vscode/test-electron` API also allows:
- Launching VS Code with a specific workspace.
- Downloading a different version of VS Code rather than the latest stable release.
- Launching VS Code with additional CLI parameters.
- more API usage examples at [microsoft/vscode-test](https://github.com/microsoft/vscode-test).

### Test Suite

Both the test runner script and the `*.test.ts` files have access to the VS Code API.

#### Test Runner Script

`src/test/suite/index.ts` uses `mocha` to run the test suite. It can be customized using [Mocha's API](https://mochajs.org/api/mocha), or replaced with any other test framework that can be run programmatically. 

#### Tests

Example test using Mocha:

```ts
import * as assert from 'assert';
import { after } from 'mocha';

// You can import and use all API from the 'vscode' module
// as well as import your extension to test it
import * as vscode from 'vscode';
// import * as myExtension from '../extension';

suite('Extension Test Suite', () => {
  after(() => {
    vscode.window.showInformationMessage('All tests done!');
  });

  test('Sample test', () => {
    assert.strictEqual(-1, [1, 2, 3].indexOf(5));
    assert.strictEqual(-1, [1, 2, 3].indexOf(0));
  });
});
```


## Debugging

If the VS Code debugger is configured properly, debugging a test is simple:
- set a breakpoint in the test to debug
- `F5` to run the extension in debug mode in a new window
- in this new window, click the notification to "Start all tests"
- the debugger will pause at the breakpoint in the original window

Here is a sample `launch.json` debugger configuration:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Extension Tests",
      "type": "extensionHost",
      "request": "launch",
      "runtimeExecutable": "${execPath}",
      "args": [
        "--extensionDevelopmentPath=${workspaceFolder}",
        "--extensionTestsPath=${workspaceFolder}/out/test/suite/index"
      ],
      "outFiles": ["${workspaceFolder}/out/test/**/*.js"]
    }
  ]
}
```

## Known Issues

- Running integration tests via the CLI while using VS Code stable release will throw an error. If this happens, you can use VS Code Insider or run via debug panel.
- When debugging extensions, VS Code uses the globally installed instance of VS Code and will load all installed extensions. If this causes problems, you can add `--disable-extensions` configuration to the `launch.json`. Extensions can be individually installed in the test-electron setup to install before tests run, if necessary.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Extension Tests",
      "type": "extensionHost",
      "request": "launch",
      "runtimeExecutable": "${execPath}",
      "args": [
        "--disable-extensions",
        "--extensionDevelopmentPath=${workspaceFolder}",
        "--extensionTestsPath=${workspaceFolder}/out/test/suite/index"
      ],
      "outFiles": ["${workspaceFolder}/out/test/**/*.js"]
    }
  ]
}
```
