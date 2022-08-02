Our goal is to enable you to try using Tact to write basic smart contracts as soon as possible. To achieve this, we are gearing up for an early preview release, slated for early September. An important part of this is keeping you updated on what's happening with the language's development to give you a better insight and a venue for early feedback.

As we've mentioned before, our objective is to build a prototype of a compiler capable of compiling TON contracts as actors with ergonomic, typed-checked interfaces. In the last month, we have worked on a number of building blocks that get us closer to that goal, such as unions and interfaces. We have also introduced the first bits of the standard library. Let’s talk about these in detail.

## `@derive` annotation

We have added a way to avoid boilerplate when implementing certain interfaces. Currently, we've done this for the `Serialize` and `Deserialize` interfaces, but we may extend this to others in the future. Examples of the usage can be found [in the Std](https://github.com/tact-lang/tact/blob/d57caa0993360f364524857b015c24a9d3637cb8/lib/std/std.tact#L270-L299). 

We do this though automatic generation of standard implementations, which saves time and is often less error-prone. Please note that the current syntax is not stable, so it may be changed in the future, see [this discussion on the Github](https://github.com/orgs/tact-lang/discussions/23).

```
struct WalletSendMsg {
  val subwallet_id: Uint[32]
  val valid_until: Uint[32]
  val seqno: Uint[32]

  /* `deserialize` method was automatically generated */
  @derive impl Deserialize {}
}

fn recv_external(body: Slice) {
  /* deserializes body of the slice */
  let msg = WalletSendMsg.deserialize(body).value;
}
```

## Better compiler errors

We started introducing showing compiler errors, like in the following example, to assist developers (and the core team) in their development workflow:

```
let T = Int256;

Error[1]: Unresolved identifier Int256
File: "":1:12
  |
2 |  let T = Int256;
  |          ^^^^^^ Cannot resolve this identifier
```

Currently such diagnostic info covers only a small sureface of errors, but more pretty-printing of errors will be added in the future.

## Type parameter syntax

Previously, both type parameters and function arguments were declared using parens. However, this led to difficulty of comprehension (as type parameters couldn't be distinguished from regular function parameters). To address this issue, we added a new syntax for type parameters, using brackets (`[]`).

```
struct Message[X: Type] {
  val body: X
  ...
}
let MyMessage = Message[MyBody];
```

Under the wraps, compiler handles `[]` as an ordinary function call. In the future, we are planning to add constraints so `[]` could be used only when signature is declared with the `[]` brackets. This way we'll be able to avoid certain confusing screnarios.

What's even more exciting about this as that now the compiler we'll be aware of the nature of parameterization and will eventually be able to provide type inference to simplify the workflow.

## Other updates

- `Uint[N]` type which is unsigned version of the `Int[N]` type.
- More builtins from the TVM: `throw`, `load_uint`, etc.
- `send_internal` and `send_external` functions which allow to send internal and external messages respectively.
- `default` case in `switch` statements.
- Support for polymorphic declarations.
- Bug fixes and internal improvements.

In our previous update, we declared actor framework to be our current goal. We want to provide an ergonomic way to send and receive messages within the conceptual clarity of actors, but we are still discussing different approaches. It is a complex feature with a few challenges and we are trying to get it somewhat right early.

To reiterate, TVM backend is still our goal as well, however, its development has demanded more time than we initially planned for.

By the end of the summer, we are hoping to release the very first version of the compiler which will be able to compile a basic contract like a wallet or a jetton.