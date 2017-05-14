[meta] is powered by Boot. Integration with internal and 3rd party boot tasks is provided to extend boot's native functionality.

# Initialization #
[meta] can be initialized by adding the following to your `build.boot` file.

```clojure
(set-env! :dependencies '[[degree9/meta "0.1.0-SNAPSHOT"]])
(require '[meta.boot :refer :all])

(initialize)
```

> What does initialization do to your project?
>
> - Load default environment with project overrides.
> - Searches root of project for *.boot files. These files can be used to append project settings to the environment.
> - Load tasks into the boot environment.

## Boot Environment - env.boot ##
The default boot environment can be configured by placing an environment map inside `env.boot`.

## Project Settings - *.boot ##
Project settings can be merged into the boot environment by placing a `.boot` file which matches the environment key inside your project root.

## Boot Tasks - tasks.boot ##
Included tasks are automatically loaded into the boot environment. Additional tasks can be auto included by placing the parameters for require in a vector within `tasks.boot`.

***

# Tasks #
A collection of project tasks are provided to simplify the development process.

> Boot [meta] Pipeline
>
> $ boot [project] [develop|[build [client] [server]]] [tests] [ci]

## Project ##
The `project` task is the first task in a [meta] pipeline.

> What does the project task do?
>
> - Loads a [meta] project and optionally launches a workflow.

> What workflows are supported?
>
> - default
> - develop
