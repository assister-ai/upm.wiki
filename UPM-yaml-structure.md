package is a folder with a `upm.yml` in its root. the upm.yml inspired by `package.json` and include project 
specification:
- name: (string) name of project
- author: (string) name of main authors
- description: (string) short summary of project
- version: (string) version of package 
- build: (string) path to folder having `Dockerfile` on its root, which will be use as base_image
- image: (string) docker image URL, which will be use as base_image
- upm: (string) upm package URL, which will be use as base_image
- one of build, image and upm can exists in one upm.yml
- dependencies: (array of string) name of upm dependency packages
- entrypoints: (map) list of executable that your package publish:
  - [(string) name or alias for your execution]: [(string) executable command]
- service: (map) in docker language its CMD and ports 
  - before: (string) command run before on
  - on: (string) command run as writable layer to container
  - ports:
    -[external (string) host port]: [internal_port (string) container port]
  - volumes:
    - [folder_name]:container path
- config: (map) tag for overriding other services.
  - [package_name (string) package name to override]:
    - before: [command]
    - on: [command]
    - ports:
      - [external (string) host port]: [internal_port (string) container port]
    - volumes:
      - [folder_name]:container path
```yaml
name: neo4j
author: foo
description: foo bar
version: 3.3.2
image: neo4j:3.3
service:
  volumes:
    - data: /data
```
```yaml
name: foo
author: foo
description: foo bar
version: 0.0.1
image: node
dependencies:
 - neo4j
entrypoints:
  run: node index.js
  install: npm install
service:
  before: install
  on: run
  ports:
    3000: 3000
config:
  neo4j:
    ports:
     6060:7474
     7070:7373
```
[#2](https://github.com/assister-ai/upm/issues/2) RFC topic