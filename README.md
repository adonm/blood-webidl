# blood-webidl (`webidl`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero runtime dependencies, zero `unsafe`, zero FFI) **WHATWG WebIDL** parser, embedded browser spec registry, host-bridge metadata compiler, and idiomatic Blood binding code generator.

## Features

- **WHATWG WebIDL parser** — interfaces, partial interfaces, interface mixins, `includes` statements, dictionaries (with inheritance and required/defaulted fields), enums, typedefs, callbacks, callback interfaces, namespaces, extended attributes, union/nullable/sequence/record/promise types, overloads, `maplike`/`setlike`, and deterministic AST comparison.
- **Semantic resolution helpers** — inheritance chains (`inheritance_chain`, `is_subtype_of`), typedef resolution (`resolve_typedef`), effective attributes/methods/constants/maplike/setlike across mixins and partials, dictionary field inheritance, and overload lookup.
- **Embedded browser spec registry** — `core_web_specs()` (12 core WHATWG interfaces: `EventTarget`, `Event`, `CustomEvent`, `Node`, `Element`, `HTMLElement`, `Document`, `Window`, `URL`, `URLSearchParams`, `Headers`, `Storage`), `extended_web_specs()`, and combined `browser_web_specs()`, plus compiled `HostBridgeRegistry` metadata with deterministic native IDs.
- **Blood binding codegen** — deterministic Blood binding generation (`generate_blood`, `generate_blood_with_options`, `generate_web_runtime_bindings`) and codegen statistics (`compute_codegen_stats`).
- **Capability contract** — `caps: []`, zero runtime dependencies, zero `unsafe`, zero FFI. Targets Blood `0.0.28`.

## Installation

Add `webidl` to your Blood package:

```sh
blood pkg add --name webidl github:adonm/blood-webidl
```

Or declare it directly in `package.blood`:

```blood
deps: [
    Dep {
        name: "webidl"
        source: .Git { url: "https://github.com/adonm/blood-webidl.git" }
    }
]
```

## Quick Example

```blood
namespace example

pub fn inspect_spec() -> str fails { webidl.Error } {
    let idl = webidl.parse("""
        [Exposed=Window]
        interface Greeter : EventTarget {
            readonly attribute DOMString name;
            DOMString greet(optional USVString punctuation = "!");
        };
    """)?

    let chain = idl.inheritance_chain("Greeter") // ["Greeter", "EventTarget"]
    let _ = chain
    webidl.generate_blood(idl, "greeter_bindings")
}
```

To inspect the embedded WHATWG browser specs or compile a live `HostBridgeRegistry`:

```blood
let core = webidl.parse_core_web_specs()?
let reg = webidl.build_host_bridge_registry(core)
let has_query = reg.has_member("Document", "querySelector")
```

## Verification

```sh
blood check --all-errors
blood lint webidl
BLOOD_TEST_VM=1 blood test
blood test
bandage
```

## License

Apache-2.0 — see [LICENSE](LICENSE).