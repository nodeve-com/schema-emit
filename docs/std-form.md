The standard form: values as standard Rust, for use anywhere. A struct per object model, named by a function you pass to [`StdForm`], such as [`names`]; a clash adds `_`. [`fields`] gives each schema name's Rust name, in snake case.

- A required field is `T`, an optional or nullable one `Option<T>`, an optional nullable one `Option<Option<T>>`: absent `None`, null `Some(None)`. An optional field with a `default` is `T` ([defaults](#defaults)). A required field a program fills later is `Option<T>` ([fields filled later](#fields-filled-later)).
- A value of any kind is `::any_value::Value`, a null `::any_value::Null`, both from the `any-value` crate.
- A number keeps its width: an integer is the Rust integer of its name, a float `f32` or `f64`. Text is `String`, bytes `Vec<u8>`, a timestamp `chrono::DateTime<chrono::Utc>`, a duration `chrono::TimeDelta`, a list `Vec`, a map a `Vec` of pairs.
- A `Box` wraps only a field whose type holds its own model.
- A model whose root is no object, such as one number or a list, is its value's own Rust type, named by an alias: an `int8` root is `i8`. One that holds itself through a `$ref` is a struct of one field instead, as Rust has no alias of itself.
- A union is an enum, a variant per branch, named by its `$defs` key, else its branches' types joined by `Or`.

[`emit::Emitter`](super::Emitter) writes its checks over these types, taking a [`StdForm`]. Beside each struct it writes a serde `Deserialize` and `Serialize` impl and the function `decode_<name>` (snake case, same rule). An alias has no impl, as Rust allows none on `i8` or `Vec`, so it gets `decode_<name>` and `encode_<name>(&value, serializer)`, and `default_<name>()` where its root has a [default](#defaults).

## Extra keys

A key no field names, in a model's input:

- **Dropped**, under `x-strip-additional: true`: no field holds it, and `Serialize` writes none. This is schema-emit's own keyword, so `notes` needn't name it.
- **A failure**, under `additionalProperties: false` (a closed model): it fails the decode. A schema giving it `x-strip-additional` too is invalid.
- **Kept**, otherwise (an open model): as text, or as a typed value if a check reads it, and `Serialize` writes it back.

## Dynamic references

A model can leave a part open for each schema using it to fill, as a Rust struct leaves a type parameter. JSON Schema spells one with a dynamic reference:

- **The model holds a dynamic reference** where the part sits, with `$dynamicRef: "#<name>"`. One of its own `$defs` declares `$dynamicAnchor: "<name>"`, the dynamic anchor: what the part holds where no schema fills it.
- **A schema fills it** by pointing at the model with `$ref` and declaring the same `$dynamicAnchor` on one of its own `$defs`.

The model is one generic struct, a type parameter per dynamic anchor in name order, each defaulting to the model's own anchor. A schema filling the type parameters gets an alias: that struct holding its own types. schema-emit writes the struct's serde impls, its `decode_<name>`, and its checks once, each calling a type parameter's own.

A type parameter holds the filling schema's type. An object is a struct of its own, named from its schema and the `$defs` key. Any other type is itself: a number is `f64`, a list a `Vec`. The model's own anchor is always a struct: an object's, else a struct of the one field `value`.

The generic struct's serde impls read and write a type parameter by its own serde impl, which only a struct written here has. So a schema filling a type parameter with a type that is no struct gets four functions instead, as an alias does:

- **`decode_<name>` and `encode_<name>(&value, serializer)`** read and write the filled struct, the type parameter as a field of that type reads and writes.
- **`seed_<name>()` and `writer_<name>()`** give the same reading as a serde seed and the same writing as a schema-emit-runtime writer. A struct holding the filled struct reads and writes it through them.

Never read or write such a struct by its serde impl: Rust offers the generic one, which takes the type's own serde form. `StdForm::is_bare` tells such a schema. One [written elsewhere](StdForm::with_external) has its four functions in that module.

The struct's check takes a function per type parameter after the report, in name order, checking a value of it. A failure inside a struct names that struct first. `Emitter::check_value` writes the function for a type that is no struct. A schema filling the type parameters has no check of its own.

The model and each schema filling it sit in one document, each under its own `$id`. The generic struct may be one [written elsewhere](StdForm::with_external), so many documents share it.

`ir::Schema::filled` gives the schema with every model filling nothing: each dynamic reference, at any depth, replaced by the type filling it. `filling` names the struct holding each model. A program reading fields this way needs to know nothing of dynamic references.

[Missing](missing.md#references-beyond-the-document) has the dynamic references schema-emit refuses.

## Defaults

Each `default` is a function returning it: `<Model>::default_<field>()` for a property's, and `default_<name>()` (the same name rule as `decode_<name>`) for an alias model's root. Anything needing a value it has none of calls it. The decode does so when it finds no value for a field: the key is absent, or its value is bad and skipped. A defaulted field always holds a value, so the field's checks and the model's counts of keys present read it as present, and `Serialize` writes it.

A default is a boolean, a number, plain text, or a list of defaults. Lowering judges it by its type, and refuses one of another kind, past the number's width, or failing the type's checks: a list's, and each item's by the item type's. [Missing](missing.md#smaller-gaps) has the defaults schema-emit can't hold. A struct holding a default gets a written `Default` instead of a derived one: each defaulted field takes its default function's value, every other field Rust's default.

## Fields filled later

A program may fill a struct one field at a time, so a field its schema requires starts empty. `StdForm::with_empty` takes the path of each such field from the root model, as `total` or `place.key`. A path runs through a `$ref`, or what fills a dynamic reference, as it runs through an object.

- **Each sits as `Option<T>`**, as an optional field does. One with a [default](#defaults) stays `T`, holding its default.
- **The decode and the model's check take it absent**, without a failure.
- **`required` stays a fact.** `ir::Field::required` still says the schema requires the field. The program judges one left empty, once it has filled the struct.
- **One model is one struct.** A field named through one use of a `$defs` model is `Option<T>` at every use of it.

## Decode

`decode_<name>` takes any serde deserializer (`schema_emit_runtime::decode::json` for text) and returns `(value, skips)`. The first failing required value fails the decode, as does a key a closed model doesn't name ([extra keys](#extra-keys)). A bad optional value is absent instead, returned as a skip beside the value (schema-emit-runtime's README has which deserializers skip, and how many skips it keeps). `Unfit` names a failure's or a skip's place (`path`, as `Model.field[2].key`) and its `Why`.

`StdForm::decode_value` writes the same function for one type apart from any model, such as a property's, returning the type `StdForm::rust` names. Its paths start at the path you pass.

A union tries each branch on its value's text: the first whose check passes, else the first that decodes, else the one the value fit furthest.

## Encode

`Serialize` skips an absent optional field, writes a union as its branch's value, and writes unread keys back. A timestamp and a duration write in any-value's text forms ([README](https://github.com/nodeve-com/any-value#timestamps-and-durations-as-text)).

`StdForm::encode_value` writes a function taking a value of one type and a serializer, apart from any model. It writes the value as `Serialize` writes a field of that type.

The same impls read and write a binary format such as postcard, by position (schema-emit-runtime's README has the layout).

`StdForm::with_binary_drops_undeclared(true)` leaves the [extra keys](#extra-keys) an open model keeps out of that positional form. It writes and reads no position for them, and a binary read leaves the struct's field of them empty. The human-readable form does not change. The option starts off.
