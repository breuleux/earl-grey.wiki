I developed features for Earl Grey faster than I could document them. This page is a dumping ground for them.

#### Object definition shorthand

    x = 1; y = 2; z = 3
    {= x, = y, = z}       ;; is shorthand for {x = x, y = y, z = z}

#### Use `promisify` as a projector

    require:
      fs ->
        (
         promisify! read-file as fs-read
         promisify! append-file
        )
      promisify! some-module

#### Shorthand for relative path modules

    require:
      ./foo             ;; equivalent to `"./foo" as foo`
      .foo              ;; same as above
      ./foo/bar         ;; equivalent to `"./foo/bar" as bar`
      ../baz            ;; equivalent to `"../baz" as baz`