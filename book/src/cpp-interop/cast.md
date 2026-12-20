# Casting between native types
jank has two primary means of casting between native types.

1. `cpp/cast`
2. `cpp/unsafe-cast`

They both have the same syntax, but they perform different actions.

## `cpp/cast`
This is the most common style of cast which you'll see in jank. It closely maps
to C++ `static_cast`, but it has additional functionality to support jank's
[trait conversions](./native-values.html#trait-convertible). This will allow you
to cast to/from jank runtime object and supported native C++ values.

```clojure
(fn [o]
  (let [f 3.14
        ; Normal static_cast support.
        i (cpp/cast cpp/int f)
        ; Explicit trait conversion, since `o` is a jank object.
        oi (cpp/cast cpp/int o)])
```

That includes the conversions which `static_cast` allows in the other direction
of an implicit conversion. The most common is going from a pointer or reference
to a base class back to the derived class, which C++ libraries often require,
such as UI toolkits returning widgets through their base type. As in C++, this
is unchecked: the object must actually be of the target type. Integers can
also be cast to enums, and scoped enums to integers.

```clojure
(let [w (cpp/wxWindow.FindFocus)       ; wxWindow*
      t (cpp/cast (:* cpp/wxTextCtrl) w)]) ; static_cast<wxTextCtrl*>(w)
```

The pointer is adjusted when the base class isn't at the start of the derived
object, such as the second base in multiple inheritance. Don't use a round trip
through `void*` for this, since it skips that adjustment.

## `cpp/unsafe-cast`
When `cpp/cast` is not enough, jank supports a more cutting cast which is the
equivalent of C-style casting in C++. This is a combination of `static_cast`,
`reinterpret_cast`, and `const_cast`. For example, if you need to cast between unrelated
pointer types, `cpp/cast` will not work, but `cpp/unsafe-cast` will. However,
note that `cpp/unsafe-cast` does not support trait conversions. It is solely
dedicated to native type construction and reinterpretation.

```clojure
(let [s "meow"
      us (cpp/unsafe-cast (:* (:unsigned char)) s)])
```
