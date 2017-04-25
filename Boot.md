[meta] is powered by Boot. Integration with internal and 3rd party boot tasks is provided to extend boot's native functionality.

# Initialization #
[meta] can be initialized by adding the following to your `build.boot` file.

```clojure
(set-env! :dependencies '[[degree9/meta "0.1.0-SNAPSHOT"]])
(require '[meta.boot :refer :all])

(initialize)
```

> What does initialization do to your project?