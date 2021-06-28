# Features

## Definition Provider and Peeking
Allows peeking and Ctrl+clicking to jump to a rule definition. This applies to both rule names and variables

![Go To Definition](https://github.com/infosec-intern/vscode-yara/raw/v1.6.1/images/peek_rules.PNG)

## Reference Provider
Shows the locations of a given symbol (rule name, variable, constant, etc.)

![Find All References](https://github.com/infosec-intern/vscode-yara/raw/v1.6.1/images/references.PNG)

## Code Completion
Provides completion suggestions for standard YARA modules, including `pe`, `elf`, `math`, and all the others available in the official documentation: https://yara.readthedocs.io/en/latest/modules.html

![Code Completion](https://github.com/infosec-intern/vscode-yara/raw/v1.6.1/images/module_completion.PNG)

Need to add a custom module? Check the [[Module Completion|module-completion]] page for more information.

## View Hex Strings as ASCII
When hovering over a hex string, this feature converts the hex into ASCII characters and displays it just over the text. Wildcards and special characters are preserved in the conversion.

![Hex String Hover](https://github.com/infosec-intern/vscode-yara/raw/v1.6.1/images/hexstring_hover.PNG)
