Pronounced "_mipper_," it stands for:

> **m**ultiple **p**rojects **p**er **r**epository

and serves as a build tool for managing a multiple project per repository setup.

Internally, it builds a dependency graph of projects by traversing the repository tree and assembling an acyclic graph of projects to build in order, building only what has changed by default, allowing parallel builds if projects allow it.

## Configuration Format

Internally, `mppr` will use a simple object to represent every project in memory. This object and its schema will be well-defined and validatable via JSONSchema, so regardless of whether the file is an INI, YAML, or JSON file, it will load all files matching the following regular expression:

```
/^\.mpprproject\.(?<filetype>ya?ml|ini|json)$/i
```

Program logic will try to load YAML files first, then INI files, then JSON files and they will be unioned together on load so if multiple files exist, they will be merged. In a nutshell, load order will occur like this:

 1. `.filename.yaml` (most verbose YAML)
 2. `.filename.yml`
 3. `.filename.ini`
 4. `.filename.json`

Since YAML and INI files are generally more easier for humans to work with (and machines!), they are preferred to JSON, which is more difficult for humans to work with.

After all files have been loaded and merged, the resulting dictionary will be validated via JSONSchema, which will be published and freely available for offline linting and will perhaps be baked into the resultant binaries as well.

## Files and Configuration

### `/.mppr.$EXT`

> **NOTE:** `mppr` as a file name pattern for the root project is up for debate and is thus subject to change.

The root `mppr` configuration file. `$EXT` can be any of the supported formats linked above.

### `/subpath/.mpprproject.$EXT`

> **NOTE**: `mpprproject` as a file name pattern for subprojects is up for debate and is thus subject to change.

The per-project `mppr` description of tasks to prepare, build, test, and deploy a project, along with project metadata.

## Project Build Stages

There are a few `mppr` "stages" which are individual sets of commands that are invoked during a certain "stage" of building. Here are the stages that `mppr` recognizes, available as subcommands:

 - `setup`: scripts for setting up the sub-project
 - `build`: scripts for building the sub-project
 - `test`: scripts for executing tests against the sub-project
 - `deploy`: scripts for deploying a sub-project

Most build pipelines will expect a `setup` stage to install packages or requisites (e.g. `bundle install`, etc.), a `build` stage where artifact(s) are built, a `test` stage where unit/benchmark/profiling/integration tests should run, and a `deploy` stage offering the ability to deploy the subproject.

## Invocation

Most commands should be provided following the subcommand guideline, leading to usage text like this:

```
usage: mppr [global_options] [action] [action_options]

  Global Options:
    -h|--help        Emit this usage information.
    -v|--version     Emit the version and exit, no action required.
    -V|--verbose     Execute in verbose mode, essentially enable debug logs.
    -f|--force       Build all projects regardless of whether they've apparently
                     changed or not

  Actions:
    setup    Run the setup stage for all detected (changed) projects in order.
    build    Run the build stage for all detected (changed) projects in order.
    test     Run the test stage for all detected (changed) projects in order.
    deploy   Run the deploy stage for all detected (changed) projects in order.

  To view help for subcommands, please run them with the -h|--help parameter e.g.
    mppr setup -h
```

## Change Detection

`mppr` should be able to determine what has changed since the last build using either environment variables as set in Travis CI, Circle CI, and Jenkins or through arbitrary arguments specifying the last commit and the current one.

For VCS systems, only Git is targeted right now, though building in support for other VCS systems should be possible, provided that a list of files added/changed/removed can be acquired from the VCS system.