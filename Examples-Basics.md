# Examples: Basics

Core language examples: the smallest complete program, a tour of the type system, cleanup with `defer`, maps, text and lists, Unicode text, generics, and floating point. See [all examples](Examples) or [Getting Started](Getting-Started) for how to run them.

## On this page

- [Hello world](#hello)

- [Type system tour](#types)

- [defer](#defer-example)

- [Maps](#maps-example)

- [Text and lists](#words-example)

- [Text and characters](#unicode-example)

- [Generics](#generics-example)

- [Floats](#floats-example)

<a id="hello" name="hello"></a>

## Hello world

**examples/hello.zila**

```zila
package main

type Customer = record
    id: i32
    name: text
    email: text?
end

func greet(c: Customer) -> text
    return "Hello, {c.name}!"
end

func main()
    var c = Customer{ id: 1, name: "Ana" }
    print(greet(c))

    var result = greet(Customer{ id: 2, name: "John" })
    print(result)

    for i in 1..5
        if i % 2 == 0
            print("{i} is even")
        end
    end
end
```

This is the smallest complete Zila Lang program that still shows most of the language's flavor: a `record` type with an optional field (`email: text?`), a free function (`greet`) that builds a string with interpolation, a `record` literal (`Customer{ id: 1, name: "Ana" }`), and a `for ... in` loop over a range (`1..5`) with an `if` inside it. Running it with `--run` prints `Hello, Ana!` followed by the even numbers from 1 to 5.

<a id="types" name="types"></a>

## Type system tour

**examples/types.zila**

```zila
package main

type Printable = interface
    func to_text(self) -> text
end

type Shape = enum
    Circle(float)
    Rect(float, float)
    Empty
end

type Color = enum
    Red, Green, Blue
end

type Stack<T> = record
    items: []T
end

type Handler = func(Request) -> Response or error
type Middleware = func(Request, next: Handler) -> Response or error
type Table = Map<text, List<i32>>

type User = record
    id: i32
    #[json("full_name")] name: text
    #[json(skip)] password: text
    email: text?
end

func first<T>(items: []T) -> T?
    if items.len == 0
        return nil
    end
    return items[0]
end

func show<T: Printable>(x: T)
    print(x.to_text())
end

func (c: Customer) greet() -> text
    return "Hello, {c.name}"
end

func (ref s: Server) use(m: Middleware)
    s.chain.add(m)
end

func area(s: Shape) -> float
    match s
        Circle(r)  -> return 3.14159 * r * r
        Rect(w, h) -> return w * h
        Empty      -> return 0.0
    end
end

func classify(n: i32) -> text
    match n
        0 -> return "zero"
        1 | 2 | 3 ->
            let s = "small"
            return s
        -1 -> return "minus one"
        _ -> return "many"
    end
end

func fill(ref buf: Buffer, n: i32 = 4)
    buf.n = n
end

func log(msg: text, args: ...any)
    print(msg)
end

func main()
    var b = Buffer{}
    fill(ref b)
    fill(ref b, n: 8)
    let xs = [1, 2, 3]
    log("x", ...xs)
end
```

This file is a tour of Zila Lang's type declarations in one place: a structural `interface` (`Printable`), an `enum` with data (`Shape`) consumed exhaustively by `match` in `area`, an `enum` (`Color`), a generic `record` (`Stack<T>`), function-type aliases (`Handler`, `Middleware`), and a record with field attributes controlling JSON (de)serialization (`User`). It also demonstrates generic functions with an interface bound (`show<T: Printable>`), a method with a `ref` receiver (`(ref s: Server) use(...)`), multi-way `match` patterns (`1 | 2 | 3`), a default parameter (`n: i32 = 4`), and a variadic parameter spread at the call site (`log("x", ...xs)`).

<a id="defer-example" name="defer-example"></a>

## defer: cleanup that cannot be forgotten

**examples/defer.zila**

```zila
// defer: run a call when the function ends, however it ends.
//
//   zila examples/defer.zila -o defer.exe
//
// Deferred calls run last in, first out, on `return`, at the end of the
// function, and when a `try` fails.

package main

type Log = record
    name: text
end

func (l: Log) line(message: text)
    print("[{l.name}] {message}")
end

func process(id: int) -> int or error
    let log = Log{ name: "job {id}" }
    log.line("start")
    defer log.line("finished")      // runs when process() ends, however it ends

    if id < 0
        return error("negative id")
    end
    defer log.line("cleaning up")   // runs first: last in, first out
    return id * 2
end

func main() -> error
    print("result: {try process(21)}")
    match process(-1)
        ok(v)  -> print("result: {v}")
        err(e) -> print("failed: {e.message}")
    end
    return
end
```

Each `defer` schedules a call for the moment `process` ends. They run last in, first out, so "cleaning up" comes before "finished". They run whether the function returns normally, returns early, or fails with `try`: the failed call for `-1` still prints "finished". See the [syntax guide](Syntax#defer) for the exact rules.

<a id="maps-example" name="maps-example"></a>

## Maps: look values up by key

**examples/maps.zila**

```zila
// Maps: look values up by key.
//
//   zila examples/maps.zila -o maps.exe
//
// A Map<K, V> keeps values under keys (any type that is Hash: text, integers, records,
// enums, lists...) and remembers the order
// in which the keys were first added.

package main

func count_words(words: List<text>) -> Map<text, int>
    var counts: Map<text, int> = {}
    for w in words
        counts[w] = counts.get(w, 0) + 1
    end
    return counts
end

func main()
    let words = ["red", "green", "red", "blue", "green", "red"]
    let counts = count_words(words)

    for word, n in counts
        print("{word}: {n}")
    end

    let prices = { "apple": 3, "pear": 5 }
    prices["plum"] = 4
    prices.remove("pear")
    print("{prices.len} prices, apple costs {prices["apple"]}")

    if prices.has("pear")
        print("pears are back")
    else
        print("no pears today")
    end

    print("kiwi costs {prices.get("kiwi", 0)}")
end
```

`count_words` builds a `Map<text, int>` that counts how often each word appears: `counts.get(w, 0)` is the current count, or `0` for a word not seen yet. The `for word, n in counts` loop visits the entries in the order the words were first added (red, green, blue), so the output never changes between runs. The second half shows a literal (`{ "apple": 3, "pear": 5 }`), adding and removing keys, `len` and `has`. See the [syntax guide](Syntax#maps) for the exact rules.

<a id="words-example" name="words-example"></a>

## Text and lists: count the words

**examples/words.zila**

```zila
// Text and list helpers: count the words in a sentence.
//
//   zila examples/words.zila -o words.exe
//
// `use text` and `use list` are libraries written in Zila Lang. Their functions are called with
// the module name in front, like text.split(...) and list.sort_by(...).

package main

use text
use list

type Entry = record
    word: text
    count: int
end

func main()
    let sentence = "The quick brown fox jumps over the lazy dog. The dog barks; the fox runs."

    // lower-case it, turn punctuation into spaces and cut it into words
    var cleaned = text.lower(sentence)
    cleaned = text.replace(cleaned, ".", " ")
    cleaned = text.replace(cleaned, ";", " ")
    let words = list.filter(text.split(cleaned, " "), func(w) w.len > 0 end)

    var counts: Map<text, int> = {}
    for w in words
        counts[w] = counts.get(w, 0) + 1
    end

    let entries: []Entry = []
    for w, n in counts
        entries.add(Entry { word: w, count: n })
    end

    // most frequent first, ties in alphabetical order
    let ranked = list.sort_by(entries, func(a, b) a.count > b.count or (a.count == b.count and text.compare(a.word, b.word) < 0) end)
    for i in 0..3
        let e = ranked[i]
        print("{text.pad_right(e.word, 6, " ")} {e.count}")
    end

    let total = list.reduce(list.map(ranked, func(e) e.count end), 0, func(sum, n) sum + n end)
    print("{words.len} words, {ranked.len} different, {total} counted")

    let first = text.join(list.map(list.slice(ranked, 0, 3), func(e) text.upper(e.word) end), ", ")
    print("top three: {first}")

    // numbers typed as text
    let n = text.parse_int("42") ?? 0
    let bad = text.parse_int("4x2") ?? 0 - 1
    let price = text.parse_float("19.99") ?? 0.0
    print("{n} {bad} {price * 2.0}")
end
```

This program cuts a sentence into words with `text.split`, drops the empty pieces with `list.filter`, counts them in a map, and ranks them with `list.sort_by`: the function you pass says that a higher count goes first and ties go in alphabetical order (`text.compare`). The last lines show `text.parse_int` and `text.parse_float`, which give a default with `??` when the text is not a number. The [Library page](Standard-Library) lists every function.

<a id="unicode-example" name="unicode-example"></a>

## Text and characters: ação in bytes and characters

**examples/unicode.zila**

```zila
// Text is UTF-8: `len` counts bytes, `char_count()` counts characters, `for c in s` visits the
// characters and `slice` cuts by byte positions (it aborts inside a character).
//
//   zila examples/unicode.zila -o unicode.exe

package main

use text

func show(word: text)
    print("{word}: len {word.len}, char_count {word.char_count()}, reversed {text.reverse(word)}")
    for c in word
        print("  {c} U+{c.code} ({c.len_utf8()} bytes)")
    end
end

func main()
    show("ação")
    show("coração")
    show("São Paulo")

    // a safe cut: byte positions 0 to 3 are the whole of "aç"
    let word = "ação"
    print("slice(0, 3) = {word.slice(0, 3)}")
    print("first byte {word.byte(0)}, bytes {word.bytes().len}")
    print("pad: [{text.pad_right(word, 6, ".")}]")
end
```

`len` counts bytes and `char_count()` counts characters, so `"ação"` is 6 bytes and 4 characters. `for c in word` visits the characters, `c.code` is the code point and `c.len_utf8()` the bytes it takes, and `text.reverse` reverses characters, so the accents stay on their letters. `slice(0, 3)` cuts by byte positions and is safe here because position 3 is the start of `ã`; `slice(0, 2)` would abort because position 2 is inside `ç`. See [Text and characters](Syntax#text).

<a id="generics-example" name="generics-example"></a>

## Generics: one function, many types

**examples/generics.zila**

```zila
// Generics and interfaces: write code once, use it with many types.
//
//   zila examples/generics.zila -o generics.exe
//
// <T> is a placeholder for a type. The compiler works out T from the arguments and
// makes one copy of the code for each type you use. An interface lists methods, and a
// bound (<T: Printable>) says "any type that has these methods".

package main

type Printable = interface
    func to_text(self) -> text
end

type Point = record
    x: int
    y: int
end

type Dog = record
    name: text
end

func (p: Point) to_text() -> text
    return "({p.x}, {p.y})"
end

func (d: Dog) to_text() -> text
    return "dog {d.name}"
end

func (n: int) to_text() -> text
    return "the number {n}"
end

type Stack<T> = record
    items: []T
end

func (s: Stack<T>) push(x: T)
    s.items.add(x)
end

func (s: Stack<T>) pop() -> T
    return s.items.take()
end

func first<T>(items: []T) -> T
    return items[0]
end

func show<T: Printable>(x: T)
    print("showing {x.to_text()}")
end

func main()
    let numbers: Stack<int> = Stack { items: [] }
    numbers.push(3)
    numbers.push(4)
    print("popped {numbers.pop()}")

    let names: Stack<text> = Stack { items: ["ada"] }
    names.push("alan")
    print("popped {names.pop()}")

    print("first of two lists: {first([10, 20])} and {first(["x", "y"])}")

    show(Point { x: 1, y: 2 })
    show(Dog { name: "rex" })
    show(42)
end
```

`Stack<T>` and `first<T>` are written once and used with `int` and `text`; the compiler works out `T` from the arguments and the declared type of the variable. `Printable` lists one method, and `show<T: Printable>` accepts anything that has it: a record with a `to_text` method, or even `int`, because `func (n: int) to_text()` gives it one. There is no `implements` keyword. See the [syntax guide](Syntax#generics) for the exact rules.

<a id="floats-example" name="floats-example"></a>

## Floats: fractional numbers

**examples/floats.zila**

```zila
// Floating point: fractional numbers.
//
//   zila examples/floats.zila -o floats.exe
//
// `float` is a 64-bit number with a fractional part. It never mixes with `int`
// by accident: convert with float(n) and int(x).

package main

func average(values: List<float>) -> float
    var total = 0.0
    for v in values
        total += v
    end
    return total / float(values.len)
end

func compound(principal: float, rate: float, years: int) -> float
    var amount = principal
    for year in 0..years
        amount = amount * (1.0 + rate)
    end
    return amount
end

func main()
    let temps = [21.5, 19.0, 23.25, 18.75]
    print("average {average(temps)}")

    // 0.1 has no exact binary form, and Zila Lang shows the shortest text that reads back exactly
    print("0.1 + 0.2 = {0.1 + 0.2}")
    print("1 / 3 = {1.0 / 3.0}")

    print("savings {compound(1000.0, 0.05, 10)}")

    let whole = 7
    print("half of {whole} is {float(whole) / 2.0}")
    print("cut off: {int(3.99)} and {int(-3.99)}")

    // division by zero is not an error for floats
    let zero = 0.0
    print("{1.0 / zero} {-1.0 / zero} {zero / zero}")

    // NaN is never equal to anything, itself included
    let nan = zero / zero
    print("{nan == nan} {nan != nan} {1.5 < 2.5}")
end
```

`average` adds up a list of `float` values and divides by `float(values.len)`: a `float` never mixes with an `int` by accident, so the count is converted on purpose. Printing gives the shortest text that reads back as exactly the same number, which is why `0.1 + 0.2` shows `0.30000000000000004`. Dividing by zero is not an error for floats (it gives `inf`, `-inf` or `NaN`), and `NaN` is not equal to anything, itself included. See the [syntax guide](Syntax#floats) for the exact rules.
