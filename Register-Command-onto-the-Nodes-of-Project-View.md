Start from version 0.13.0, we refined the context value of each node in the Project view, so other extensions can register their commands onto the nodes if they want to.

### Context Value Format
`java:<node type>[+<attribute>]*`

### Available Node Types:
Currently, available node types are:
- `workspaceFolder`
- `project`
- `container`
- `packageRoot`
- `package`
- `type` (class, enum, interface,...)
- `jar`
- `file`

Currently. not available node types are:
- `folder`

Below picture illustrates the different node types
![image](https://user-images.githubusercontent.com/6193897/95952265-60c6f900-0e2a-11eb-80bb-5ba0df3dbda3.png)

### Attributes:
For each node type, it may have some attributes. Every attribute will start with a `+`.

#### Common Attributes:
- `+uri`: The node has uri

#### Specific Attributes:
**Project Node**:
- `+java`: Java project
- `+maven`: Maven project
- `+gradle`: Gradle project

**Container Node**:
- `+jre`: Container for JRE
- `+maven`: Container for Maven
- `+gradle`: Container for Gradle
- `+referencedLibrary`: Container for Referenced Libraries

**Package Root Node**:
- `+source`: Source package root.
- `+resource`: Resource package root

**Package Node**:
- `+source`: Source package
- `+binary`: Binary package (Expanded inside a binary jar)

**Type Node**
- `+enum`: An enum
- `+interface`: An interface
- `+class`: A class

**Jar Node**:
- `+referencedLibrary`: Referenced Library jar

### Usage example:
For example, A node for a Maven project may have the following context value:

```
java:project+maven+uri
```

If you want to register a command on that node, you can write your when clause in `package.json` as:

```
"contributes": {
  ...
  "menus": {
    ...
    "view/item/context": [
      {
        "command": "...",
        "when": "view == javaProjectExplorer && viewItem =~ /java:project(?=.*?\\b\\+maven\\b)(?=.*?\\b\\+uri\\b)/",
        "group": "...
      }
    ]
  }
}
```