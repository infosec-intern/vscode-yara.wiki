## Simple Snippets

Some snippets have been included for basic YARA rule patterns, such as `any/all of them`, `for..of`, and common binary file headers.
These simple snippets can be found in the [yara/snippets/yara.json](https://github.com/infosec-intern/vscode-yara/blob/v1.5.0/yara/snippets/yara.json) file.

## String Snippets

There are a few snippets that can take data from your clipboard and create new, properly escaped strings from them.
Simply copy the data you'd like to turn into a string, type out which snippet you'd like to use, and let it handle the escaping for you

* `$s` - regular strings. Also appends two optional modifiers to the string, `ascii` and `fullword`, but those can be removed if desired

![regular string snippet](https://user-images.githubusercontent.com/11175099/141490519-91e0f465-0368-4744-a8ce-ee4ba09f7792.gif)

* `$c` - hex strings

![hex string snippet](https://user-images.githubusercontent.com/11175099/141490522-0063afdf-f54e-4f40-bc22-e9faf591ec29.gif)

* `$re` - regular expressions

![regex string snippet](https://user-images.githubusercontent.com/11175099/141492538-a75eae73-4197-4b08-8083-6de3d183ce9f.gif)

## Rule Section Snippets

Additionally, each section in a rule (`meta`, `strings`, `condition`) has a toggle-able snippet that can be controlled by the YARA configuration built in to VSCode. If my section snippets interfere with existing ones you've set up, just turn them off!

Lastly, the built-in `meta` snippet has its own configuration entry, so you can pre-generate your metadata for every rule. It supports snippet variables, such as `${CURRENT_DATE}` or `${TM_FILENAME}` as well. For example, setting the `yara.metaEntries` configuration to the following will auto-fill the date, and a tabstop will be placed in the hash field for you to fill in immediately:

```
{
    "date": "${CURRENT_YEAR}-${CURRENT_MONTH}-${CURRENT_DATE}",
    "hash": ""
}
```

Interested in reading how this works? Check out the [snippetProvider class](https://github.com/infosec-intern/vscode-yara/blob/v1.5.0/yara/src/snippetProvider.ts).

## Adding Your Own Snippets

Wanting to add your own snippet or curious what snippet variables exist?
Take a look at https://code.visualstudio.com/docs/editor/userdefinedsnippets#_create-your-own-snippets
