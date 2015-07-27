I developed features for Earl Grey faster than I could document them. This page is a dumping ground for them.

#### Object definition shorthand

    x = 1; y = 2; z = 3
    {= x, = y, = z}       ;; is shorthand for {x = x, y = y, z = z}

#### Use `promisify` as a projector

    require:
      fs ->
         promisify! read-file as fs-read
         promisify! append-file
      promisify! some-module

#### Shorthand for relative path modules

    require:
      ./foo             ;; equivalent to `"./foo" as foo`
      .foo              ;; same as above
      ./foo/bar         ;; equivalent to `"./foo/bar" as bar`
      ../baz            ;; equivalent to `"../baz" as baz`

#### `eager-async` keyword

Normally, if you do `await f()` where `f()` is synchronous, it will still use the `await` as an opportunity to interleave the function's execution with something else. `eager-async` will only do it if you truly are awaiting a promise. So the bottom line is that with `eager-async` you can define a function that's async if you pass an `async` function to it, and synchronous if you pass a synchronous function to it.

#### Existential operator

The existential operator `??` is useful for soaking up null references in a chain of properties.

    kilowatt-hours = tesla.model-s??().battery??.kw-h or 0

#### `gen` function shorthand

Using `*->` instead of the usual arrow gets you a generator function:

    gen func = -> yield 1
    ;; equiavalent to
    func = *-> yield 1

#### `method` and `@->`

Use the at-arrow `@->` to bind `@` to the current value of `this`. You can then use `@` in all child scopes to refer back to the ancestor `@->` method.

    foo = @->
       @bar = "baz!!"

       read-file("/var/lib/foo") with (file) ->
          print @bar
          ;; outputs "baz!!"

The same thing goes for the `method` keyword:

    method adder = x ->
        @nums.push(x)

    class ListOfNums:
        constructor(@nums) = pass
        add = adder

    my-list = ListOfNums({1, 2})
    my-list.add(3)
    print my-list ;; => { nums: [ 1, 2, 3 ] }

#### The `as` operator

The `as` operator acts like an inverted `=`:

    options as {=> verbose, => interactive}

is equivalent to:

    {=> verbose, => interactive} = options

`as` is also suitable to bind variables inside the condition of `if` statements (you can also use `=`, but then you need to bracket it):

    if f(x) as result:
        print result

#### `maybe` in patterns (>= 0.0.11)

`maybe pattern` puts `null` in all variables of the pattern if the pattern does not match.

    maybe String? x = 123   ;; x is null
    maybe {x, y} = 123      ;; x and y are null

#### `if` in patterns

    if{x, x.a, y.b} = 100     ;; equivalent to if{x; x.a = 100; y.b = 100}

#### `earl clean`

You can use the `earl clean directory` command to remove all cached code in that directory (all `egcache` subdirectories). By default the current directory is cleaned.
