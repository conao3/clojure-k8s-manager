# clojure-k8s-manager

A Clojure library for managing Kubernetes clusters programmatically.

## Overview

clojure-k8s-manager provides a functional, idiomatic Clojure interface to the Kubernetes API. It simplifies common cluster management tasks while giving you full access to the underlying Kubernetes resources.

## Features

- **Declarative Resource Management** - Define Kubernetes resources as Clojure data structures
- **Cluster Operations** - Create, update, delete, and query resources across namespaces
- **Watch Support** - Subscribe to resource changes with core.async channels
- **REPL-Friendly** - Interactive development with live cluster connections
- **Extensible** - Easy to extend with custom resource definitions

## Requirements

- Clojure 1.11 or later
- Java 11 or later
- Access to a Kubernetes cluster (local or remote)

## Installation

Add the following dependency to your `deps.edn`:

```clojure
{:deps {io.github.conao3/clojure-k8s-manager {:git/tag "v0.1.0" :git/sha "..."}}}
```

Or for Leiningen, add to `project.clj`:

```clojure
[io.github.conao3/clojure-k8s-manager "0.1.0"]
```

## Quick Start

```clojure
(require '[k8s-manager.core :as k8s])

;; Connect to cluster using default kubeconfig
(def client (k8s/connect))

;; List all pods in a namespace
(k8s/list-pods client "default")

;; Create a deployment
(k8s/apply client
  {:apiVersion "apps/v1"
   :kind "Deployment"
   :metadata {:name "my-app" :namespace "default"}
   :spec {...}})

;; Watch for pod changes
(let [events (k8s/watch-pods client "default")]
  (go-loop []
    (when-let [event (<! events)]
      (println "Pod event:" event)
      (recur))))
```

## Configuration

The library reads Kubernetes configuration from standard locations:

1. `KUBECONFIG` environment variable
2. `~/.kube/config` file
3. In-cluster service account (when running inside Kubernetes)

You can also provide explicit configuration:

```clojure
(k8s/connect {:server "https://my-cluster:6443"
              :token "..."})
```

## API Reference

See the [API documentation](docs/api.md) for complete reference.

## Development

```bash
# Run tests
clj -M:test

# Start REPL
clj -M:dev
```

## Contributing

Contributions are welcome. Please open an issue to discuss proposed changes before submitting a pull request.

## License

Copyright (c) 2024 conao3

Released under the MIT License.
