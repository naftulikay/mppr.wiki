Pronounced "_mipper_," it stands for:

> **m**ultiple **p**rojects **p**er **r**epository

and serves as a build tool for managing a multiple project per repository setup.

Internally, it builds a dependency graph of projects by traversing the repository tree and assembling an acyclic graph of projects to build in order, building only what has changed by default, allowing parallel builds if projects allow it.

## Files and Configuration

### `/.mppr.{yml,ini,json}`

The root `mppr` configuration file.

### `/subpath/.mpprproject.{yml,ini,json}`

The "project" `mppr` description of tasks to prepare, build, test, and deploy a project.