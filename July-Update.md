Following the original announcement of [Tact](https://tact-lang.org) in May, we want to keep you updated about our progress. While Tact remains in its infancy, we find it most helpful to share what's on our minds and collect early feedback to ensure we build a language that solves the problems of TON developers in the best way possible.

~~Our *current objective* is to build a prototype of a Tact-based actor implementation framework, and we have directed our efforts toward it. It is imperative that actors in a native, high-level TON language should not be an afterthought.~~

Our objective is to build a prototype of a compiler capable of coding TON contracts as actors with richly typed interfaces. In the last month we have built a number of building blocks that get us closer to that goal, such as unions and interfaces. We have also introduced the first bits of the standard library. Let’s talk about these in detail. 

# Unions

TON defines a sophisticated [collection of types](https://github.com/ton-blockchain/ton/blob/master/crypto/block/block.tlb) that describes common data structures used throughout the ecosystem. Naturally, we want Tact to be able to express these.

We want Tact to have complete support for [algebraic data types](https://en.wikipedia.org/wiki/Algebraic_data_type). The very first prototype have introduced _product types_ also known as structs, and now we have added support for sum types, or simply **unions**.

Union defines a type that holds a value of one of the enumerated types. Tact's union is very similar to TypeScript's `union` or C++ `std::variant`. For those familiar with Rust, it's what `enum` is for (however, there are some material differences with those!)

In short, these types are very practical for defining alternative layouts ("cases") of data types.

To those familiar with the [Block schema](https://github.com/ton-blockchain/ton/blob/master/crypto/block/block.tlb), this allows us to describe and use types like these:

```
struct MsgAddressInt { ... }
struct MsgAddressExt { ... }

union MsgAddress {
  case MsgAddressInt
  case MsgAddressExt
}

// ...

switch (address) {
  case MsgAddressInt addr => { /* `addr` is casted to `MsgAddressInt` */ 
  case MsgAddressExt addr => { /* `addr` is casted to `MsgAddressExt` */
}
```

Unions are regular data types like any other in Tact and, therefore, can be used in arguments to functions. What's interesting, however, is that, unlike in languages like Rust, we don't have explicit case constructors. This means that values of any listed case type can be passed as-is to functions that accept an argument of a given union type:

```
fn fun1(addr: MsgAddress) { ... }
// ...
let addr = MsgAdressExt { ... };

fun1(addr);
```

We will keep working on this feature to ensure it is ergonomic in all practical cases.

# Interfaces

Even before we dived deep into the needs of the actor framework, it was clear to us that our original "demo" approach to building (de)serializers is outliving itself (but hey, it was only meant to be a demo!). We needed a better way to signify and specify the serializability of any data type. So, naturally, we have employed a well-known concept of "interfaces" to describe polymorphic operations and the constraints of their presence. Here's an example:

```
struct MessageRelaxed(X: Serialize) {
  ...
  val body: X

  impl Serialize {
    fn serialize(self: Self, b: Builder) -> Builder {
      ...
      let b = self.body.serialize(b);
      ...
    }
  }
}
```

In this case, we use the interface `Serialize` as a constraint over a generic type `X`. Such declaration allows the compiler to check that the implementation of the `serialize` function is valid, as any type `X` that is allowed will have the `serialize` method implemented by virtue of being conformant to the `Serialize` interface.

# Standard library

As we have mentioned before, TON features a sophisticated collection of types to describe itself, and we're making Tact's type system able to represent them. But what good would it be if we didn't use it? This is rather a rhetorical question because as soon as it became possible, we started writing down a small subset of the types and the functionality associated with it as Tact's [standard library](https://github.com/tact-lang/tact/blob/main/lib/std/std.tact).

One of the most exciting things we want to highlight is that we could now express the `Int(bits)` type in Tact itself. This is an excellent example of the power that the compile-time semantics provide to us, allowing us to build types that can be generalized over any value, including a number (you may have heard the term "const generics" in other languages.)

# Destructuring `let`

While this is a purely cosmetic change on the surface, it is nevertheless handy for building code that is easier to comprehend and ensure correctness. Instead of writing something like this:

```
let s = MyStruct { a: 1, b: 2};
// ...
let a = s.a;
let b = s.a;
```

one can write it as simply as:

```
let {a, b} = s;
```

and even rename or omit fields when necessary:

```
let {a as a_, ..} = s;
```

# Roadmap for July and beyond

Building actor framework remains our #1 priority, so most development effort is steered towards achieving this goal. Even though some features may seem tangential to this goal, they often are instrumental to our ability to get there.

## Deriving serialization

One of our immediate goals is to enable Tact users to automatically derive (de)serializers for their types (writing them by hand is tedious and error-prone!), and we're very close to having this feature. Most of the underlying work is done, and we're working out the details of the user experience's ergonomics.

## Actor framework

If everything goes as expected, we are planning to be able to share an early draft of the actor framework by August. Risking sounding like a broken record, this is our top objective, after all.

## TVM backend

Tact currently compiles to FunC, and it has worked out rather well to get us from zero to something fast. That being said, we want to be able to do the following:

* Translate Tact abstractions directly to TON without having to use intermediary abstractions
* Avoid complex compilation pipelines (such as Tact -> FunC -> Fift -> TVM)
* Test the correctness of the compiled Tact code in our unit tests

Therefore, we started investing some of our time in the TVM code generator and the VM interpreter. We hope that we can show some practical examples in the coming months.

# Stay in touch!

You can track the nitty-gritty details of our progress in the [main repository](https://github.com/tact-lang/tact), and you're welcome to join the [discussion group on Telegram](https://t.me/tactlang).

Our work is not done unless we have happy users. Your early feedback, constructive criticism, and suggestions are instrumental in achieving this.