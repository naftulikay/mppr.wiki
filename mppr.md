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

 1. `.mpprproject.yaml` (most verbose YAML)
 2. `.mpprproject.yml`
 3. `.mpprproject.ini`
 4. `.mpprproject.json`

Since YAML and INI files are generally more easier for humans to work with (and machines!), they are preferred to JSON, which is more difficult for humans to work with.

## Files and Configuration

### `/.mppr.$EXT

The root `mppr` configuration file. `$EXT` can be any of the supported formats linked above.

### `/subpath/.mpprproject.$EXT`

The per-project `mppr` description of tasks to prepare, build, test, and deploy a project, along with project metadata.

## Invocation

There are a few `mppr` "stages" which are individual sets of commands that are invoked during a certain "stage" of building. Here are the stages that `mppr` recognizes, available as subcommands:

 - `setup`: scripts for setting up the sub-project
 - `build`: scripts for building the sub-project
 - `test`: scripts for executing tests against the sub-project
 - `deploy`: scripts for deploying a sub-project
 - `new`: creates a new `mppr` subproject at a given path

## Change Detection

`mppr` should be able to determine what has changed since the last build using either environment variables as set in Travis CI, Circle CI, and Jenkins or through arbitrary arguments specifying the last commit and the current one.

For VCS systems, only Git is targeted right now, though building in support for other VCS systems should be possible, provided that a list of files added/changed/removed can be acquired from the VCS system.