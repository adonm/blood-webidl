> **Moved to [`adonm/blood-web`](https://github.com/adonm/blood-web):** This package is now maintained inside the unified 10-package `blood-web` workspace at `pkg/webidl`.
>
> ```sh
> blood pkg add github:adonm/blood-web@v0.7.3 --path pkg/webidl
> ```

# blood-webidl (`webidl`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, `deps: []`, zero `unsafe`, zero FFI) **WHATWG WebIDL** parser, embedded core browser spec registry, and Blood binding code generator (`namespace webidl`).

## Features

- **Zero runtime dependencies & zero capabilities** — `deps: []`, `caps: []`, zero `unsafe`, no C/C++ dependencies.
- **Full WebIDL Recursive-Descent Parser** — lexes and parses interfaces, `partial interface`, `interface mixin`, `partial interface mixin`, `includes` statements, `callback` / `callback interface`, `dictionary` / `partial dictionary` (with inheritance, `required` fields, and defaults), `enum` (with trailing commas), `typedef`, constructors, constants, `iterable` / `async iterable` / `maplike` / `setlike`, `stringifier`, special operations (`getter`, `setter`, `deleter`), extended attributes (`[Exposed=(Window, Worker)]`, `[CEReactions]`, etc.), and full type syntax (primitives, nullable `?`, `sequence<T>`, `Promise<T>`, `record<K, V>`, `FrozenArray<T>`, `ObservableArray<T>`, and unions `(A or B)`).
- **Partial & Mixin Resolution** — automatically merges `partial interface`, `partial interface mixin`, and `partial dictionary` blocks into their base definitions (regardless of declaration order), and computes effective attributes/methods across `includes` mixins (`IdlFile.effective_attributes`, `IdlFile.effective_methods`).
- **Precise Diagnostics** — syntax and lexer errors report 1-indexed line and column coordinates (`Error.ParseError { message, line, col }`).
- **Embedded Core WHATWG Browser Spec Registry** — ships `core_web_specs()` / `parse_core_web_specs()` covering 12 core interfaces (`EventTarget`, `Event`, `CustomEvent`, `Node`, `Element`, `HTMLElement`, `Document`, `Window`, `URL`, `URLSearchParams`, `Headers`, `Storage`), 5 dictionaries, `RequestMode` enum, and typedefs (64 methods, 70 attributes).
- **Idiomatic Blood Binding Codegen** — `generate_blood` / `generate_blood_with` emits `InterfaceDescriptor` metadata, `BindingError`, JS value coercion helpers (`coerce_dom_string`, `coerce_boolean`, `coerce_f64`, `coerce_u64`, `require_args`), enum validators, and constructor/getter/setter/method dispatch stubs targeting `js.Heap` / `js.Value` (or any custom JS runtime namespace).

## Installation

Add `webidl` to your Blood package (targets Blood `v0.0.21`):

```sh
blood pkg add --name webidl github:adonm/blood-webidl@v0.1.0
```

Or add the dependency directly in `package.blood` and run `blood pkg lock`:

```blood
Package {
    name: "app"
    deps: [
        Dep {
            name: "webidl"
            source: .Git {
                url: "https://github.com/adonm/blood-webidl.git"
                tag: "v0.1.0"
            }
        }
    ]
}
```

## Quickstart

### Parse WebIDL source and inspect interfaces

```blood
let file = webidl.parse(r#"
    [Exposed=Window]
    interface Widget : EventTarget {
        constructor(DOMString name);
        readonly attribute DOMString name;
        undefined render(optional boolean force = false);
    };
"#)?

if file.find_interface("Widget") is .Some(w) {
    let summary = webidl.summarize(file) // "1 interfaces, 1 methods, 1 attributes, 0 dictionaries, 0 enums"
    let has_ctor = w.has_constructor()   // true
}
```

### Load the embedded core WHATWG browser specs and generate Blood bindings

```blood
let specs = webidl.parse_core_web_specs()?
// 12 interfaces, 64 methods, 70 attributes, 5 dictionaries, 1 enums

// Emits bindings referencing `js.Heap` and `js.Value`
let generated = webidl.generate_blood(specs, "app.bindings")

// Or target a custom JS runtime namespace
let custom = webidl.generate_blood_with(specs, "app.bindings", "runtime.js")
```

## Public API (`namespace webidl`)

| Category | Symbols |
|---|---|
| **Parsing & Specs** | `parse`, `core_web_specs`, `parse_core_web_specs`, `Error`, `Error.message` |
| **AST Types** | `IdlFile`, `IdlInterface`, `IdlAttr`, `IdlMethod`, `IdlArg`, `IdlConst`, `IdlExtAttr`, `IdlType`, `IdlDictionary`, `IdlDictField`, `IdlEnum`, `IdlTypedef`, `IdlIncludes` |
| **AST Helpers** | `IdlFile.find_interface`, `IdlFile.find_mixin`, `IdlFile.find_dictionary`, `IdlFile.find_enum`, `IdlFile.find_typedef`, `IdlFile.effective_attributes`, `IdlFile.effective_methods`, `IdlInterface.has_constructor`, `IdlInterface.has_ext_attr`, `IdlInterface.get_ext_attr`, `IdlInterface.find_attr`, `IdlInterface.find_method`, `IdlType.to_string`, `IdlType.is_nullable`, `IdlType.unwrap_nullable` |
| **Codegen & Utilities** | `generate_blood`, `generate_blood_with`, `type_coercion_expr`, `to_snake_case`, `summarize` |

## Development

```sh
blood pkg lock
blood check --all-errors
blood lint .
blood test
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
