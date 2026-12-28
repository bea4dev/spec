---
title: Markup, trees of calls in .emelx files
authors: [bea4dev]
status: draft
issue:
touches: [intro.experimental, lex.source, module.name, fn.markup (new), grammar.markup (new), fmt.markup (new), lsp.capabilities, lsp.navigation, lsp.completion, target.js.module, pome.lock, diag.bands, diag.list]
requires: []
related: []
---

# Markup, trees of calls in .emelx files

## Summary

In a file with the extension `.emelx`, a tree of calls can be written as markup. An element is a call of the fn that its tag names, and nothing else. The compiler knows no tag, no attribute and no library. It lands as the experimental feature `markup`.

```emel
import Html.{a, div, each, h1, li, text, ul}

fn page(user: String, items: List[String]) -> String {
  <div class="page">
    <h1>Hello, #{user}</h1>
    <ul>{each(items, |item| <li>#{item}</li>)}</ul>
    <a href="/about">About</a>
  </div>
}
```

means

```emel
fn page(user: String, items: List[String]) -> String {
  div(class: || "page", children: [
    || h1(children: [|| text("Hello, #{user}")]),
    || ul(children: [|| each(items, |item| li(children: [|| text("#{item}")]))]),
    || a(href: || "/about", children: [|| text("About")]),
  ])
}
```

The design and most of the implementation are those of the branch `experiment-emelx` of emela-lang/emela, by Alliana. This proposal puts them into the form of the specification.

## Motivation

- A user interface, a document and a page of HTML are trees whose nodes have a name, some settings and children. Written as calls, the settings and the children look the same, text is in quotes inside brackets, and the end of a node is one of several `])`. A reader has to count.
- The rest of the language is what such a tree needs: named arguments for the settings, closures for what is computed again, effect sets for what a part uses, and capabilities for its state. What is missing is a form in which the shape of the tree is visible.
- As calls, a tree gets all that the compiler does for calls. A missing setting, a wrong type or a name that does not exist is an error at its place, and the effects of a part are in its type.

### What the current specification allows

- Calls, as above. It needs nothing, and is what markup means.
- Text with a template language, read at run time or by another tool. It has neither the types nor the names of the program.

## Proposal

### Files

- A file whose name ends in `.emelx` is a source file. It has everything that a `.emel` file has, and markup besides. In a `.emel` file, there is no markup.
- It becomes a module by the rules of `[module.name]`. `view.emel` and `view.emelx` in one directory are the same module, which is E2003. The entry of a project and the library root can be `main.emelx` and `lib.emelx`.
- What a module defines does not show in which kind of file it is written. A `.emel` file imports a module of a `.emelx` file, and the other way around.

The extension keeps two things apart that would meet otherwise: in a `.emelx`, `<` followed by a name at the place of an operand is a tag, and `#` in text is a character, not a comment. A tool that reads one file can tell from its name.

### Syntax

```ebnf
primary   = ... | markup                                            (* in a .emelx file only *)

markup    = "<" tag { attribute } "/>"
          | "<" tag { attribute } ">" { child } "</" tag ">"
          | "<" ">" { child } "</" ">"                              (* a fragment *)
tag       = lower_name
attribute = lower_name [ "=" ( string | hole ) ]
child     = text_run | hole | markup
text_run  = ( markup_text | "#{" expr "}" ) { markup_text | "#{" expr "}" }
hole      = "{" expr "}"
```

- `<` begins markup when a letter, `_` or `>` follows directly and an operand can stand there: after an operator, an opening bracket, a comma, a keyword, or at the start of a statement. After an operand, it is the operator: `a <b` compares.
- The two tags of an element are the same name (E1502).
- `markup_text` is any text without `<`, `>`, `{`, `}` and `#{` (E1501). There are no escapes: `"`, `\` and `#` are characters. What cannot be written is put into a hole (`{"a > b"}` where the library takes a String there, or `{text("a > b")}`).
- A string given to an attribute is a string literal of the language, with its escapes and `#{}`.
- Inside a tag, line breaks and spaces separate, and there are no comments. A hole holds an expression as anywhere else, with comments.

### Meaning

| Written | Means |
|---|---|
| `<f a="s" b={e} c />` | `f(a: \|\| "s", b: \|\| e, c: \|\| c)` |
| `<f>child child</f>` | `f(children: [child, child])` |
| `<f></f>` | `f(children: [])` |
| `<>child</>` | `fragment(children: [child])` |
| A child `<g />` | `\|\| g()` |
| A child `{e}` | `\|\| e` |
| A run of text `Count: #{n}` | `\|\| text("Count: #{n}")` |

- A tag is a fn of that name in scope, found as any name of a value. An attribute is a named argument. `text`, `fragment` and the parameter `children` are the only names that markup implies, and `text` and `fragment` are looked up in scope like a tag. So the imports of a file decide what its markup is.
- Each attribute and each child is an anonymous function without parameters. A library can so run it when it wants, and again: a value of a tree on a screen is computed again when a state that it reads is written. That holds for a string as well, so the type of a parameter does not depend on how an attribute is written.
- An attribute without a value (`c`) is short for `c={c}`, as `c:` is in a call (`[fn.args]`).
- White space in a run of text: white space that has a line break is removed at both ends of the run, and becomes one space inside it. White space without a line break is kept. A run of which nothing is left is no child. So the way a tree is indented is not part of its text, and `a <b>c</b>` keeps its space.
- The order of evaluation, the types, E and R are those of the calls. E is where it differs from what one may expect: the anonymous functions are values, so a failure in a hole is one of the function that the library calls, and has to be allowed by the type of its parameter.

### Diagnostics of the calls

An error of a call is reported at what is written: a missing argument at the element, an argument with a wrong type at the attribute, an attribute that is not a parameter at its name (E3103).

### Formatting

`emela fmt` formats `.emelx` files. It never changes a text: it does not add a line break next to text, and moves only those that are there.

- An opening tag is on one line, or has one attribute on each line and its `>` or `/>` on a line of its own.
- The children stay on the line of the tags if no line break is written among them. Otherwise, each line of them is indented one level inside the element.

### Tools

- Hover, go to definition, references and rename on a tag are those of the fn, also on the closing tag. On the name of an attribute, they are those of the parameter.
- In an opening tag, completion offers the parameters that are not given yet.
- `[pome.lock]` counts `@external` in `.emelx` files as in `.emel` files.

### Typing rules

None.

## Diagnostics

A band for markup, E15xx, is added to `[diag.bands]`.

- [ ] E1501 (new): `<`, `>` or `}` in the text of markup, or a character that cannot be in a tag.
- [ ] E1502 (new): an element that is not closed, or is closed by another name.
- [ ] E1503 (new): a tag or an attribute whose name is not a lower name. For a name with `-`, the help is ``= help: write `data_x` ``.
- [ ] E2004 and E2007: where the feature is not enabled, an import of a module, or an entry, that only a `.emelx` file would give carries the note and the help of an experimental feature.

## Compatibility

- No `.emel` file changes.
- A `.emelx` file in a source root is ignored today, and is still where the feature is not enabled. Where it is, the file becomes a module.

## Implementation

- `emela-syntax` (modes of the lexer, the grammar, the checks of names), `emela-resolve` (the rewriting into calls), `emela-fmt`, `emela-driver` and `emela-lsp` (files, hover, completion), `editors/nvim`. The later stages do not change.
- `experiment-emelx`, and `calyx-reloaded` of bea4dev/emela, which has it on the main of December 2026, without the experimental feature. A library for native windows (`antiwebui-emelx`) and one for strings of HTML use it. The completion of attributes is by Satoru314 (emela-lang/emela#1154).
- It can be split into two pull requests: the language, and the tools.

The proposals `default-arguments`, `opens`, `scoped-with` and `received-capabilities` do not depend on this one, nor this on them. Without default values, an element writes all attributes of its fn.

## Alternatives

- **Markup in `.emel` files.** `<` at the place of an operand is free there too. The text of markup has other rules for `#` and quotes, though, and each tool that reads Emela would need them, for a form that many programs do not use.
- **Attributes and text as values, and only holes as functions.** The type of a parameter would then depend on how it is written: `class="a"` a String and `class={c}` a function. The library would need both.
- **Attributes that begin with `on_` as values**, so that `on_click={f}` gives f and not `|| f`. The compiler would then know a convention of a library.
- **Text only in quotes** (`<p>{"hello"}</p>`). Most children are text, and `#{}` already means in a string what it means here.
- **Upper-case tags for the parts of a program**, and lower-case ones for built-in elements. Nothing is built in here, so there is nothing to tell apart.
- **Trailing blocks for the last argument** (`div(class: "page") { ... }`). It keeps one syntax for all, and leaves text in quotes and lists in brackets. `block-decorator` (spec#40) and `opens` go in this direction for functions that take one body.

## Prior art

JSX (JavaScript), RSX (Dioxus) and `view!` (Leptos) for Rust, HEEx (Elixir). In JSX, an element is a call whose attributes are a record; here they are the arguments, so that the types are those of a fn.

## Open questions

- The name of the extension and of the feature.
- Whether an attribute whose name has a `-` can be written, for names of HTML and ARIA. It is not a name of a parameter.
- Whether a comment can be written among the children. Today it is written in a hole, `{# comment ⏎ e}`, beside an expression.

## Decision
