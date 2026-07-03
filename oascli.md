# oascli

oascli is a CLI tool and universal client for OpenAPI-compliant web services. It can operate standalone or as a customizable MCP server — in either stdio or HTTP mode — enabling AI agents to interact with any service backed by an OpenAPI specification.

<!-- more -->

### Get Started

Download latest oascli from [https://github.com/ITimothyTrue/oascli/releases/tag/v1.0.5](https://github.com/ITimothyTrue/oascli/releases/tag/v1.0.5)

Note: if your box is Mac OS, you may meet with oascli not being trusted when opening it. Go to 'System Settings | Privacy & Security', scroll down and trust it from the 'Security' section, then re-open oascli.

```
# oascli -h
usage: oascli [-h|--help] [-c|--config "<value>"] [-m|--mode "<value>"]
              [-l|--address "<value>"] [-s|--statement "<value>"
              [-s|--statement "<value>" ...]] [-v|--version]

              OpenAPI schema based Service CLI

Arguments:

  -h  --help       Print help information
  -c  --config     Config file path. Default: ~/.oascli.json
  -m  --mode       mode to work as MCP: stdio, http
  -l  --address    address for http mode. Default: 0.0.0.0:7908
  -s  --statement  Statement to execute. Multiple statements are executed
                   sequentially
  -v  --version    Print version details

```

#### Normal Setup

1. add OpenAPI schema and check if the schema is parsed successfully

```
schema add schema1 /path-to/local-openapi-schema.json

schema func parse schema1
```

2. add service and its authentication

```
svc add svc1 <server-addr> schema1

svc auth add svc1 basic <user> <passwd>
```

3. operate the remote service

```
svc func ls svc1

svc func call svc1 <function>
```

4. test and enable MCP mode

```
mcp load svc svc1

mcp enable svc svc1
```

5. configure MCP server

```stdio
{
    "mcpServers": {
        "oascli": {
            "command": "/path-to/oascli",
            "args": [
                "-m",
                "stdio"
            ]
        }
    }
}
```

```http
# start oascli in http mode
oascli -m http

{
    "mcpServers": {
        "oascli": {
            "type": "http",
            "url": "http://localhost:7908/mcp"
        }
    }
}
```

### Commands

oascli comes with an intuitive help command:

```
>> help
schema                       Manage openapi schemas
    add                      Add a new openapi schema. Arguments: <schema-id> <URL/file> [method]
    get                      Get schema details. Arguments: <schema-id> [schema-id ...]
    ls                       List schemas. Arguments: [regex]
    rm                       Remove a schema. Arguments: <schema-id> [schema-id ...]
    prefix                   Update a schema prefix. Arguments: <schema-id> <prefix>
    auth                     Manage authentication for a schema
    func                     Manage schema functions

svc                          Manage web services
    add                      Add a new web service. Arguments: <svc-id> <address> <schema-id> [prefix]
    get                      Get service details. Arguments: <svc-id> [svc-id ...]
    ls                       List services. Arguments: [regex]
    rm                       Remove a service. Arguments: <svc-id> [svc-id ...]
    prefix                   Update a service prefix. Arguments: <svc-id> <prefix>
    param                    Manage common parameters
    auth                     Manage authentication for a service
    func                     Manage service functions

auth                         Manage authentications
    add                      Add a new authentication. Arguments: <auth-id> <type> <properties>
    get                      Get authentication details. Arguments: <auth-id> [auth-id ...]
    ls                       List authentications. Arguments: [regex]
    rm                       Remove an authentication. Arguments: <auth-id> [auth-id ...]
    test                     Test oauth/oidc/cookie authentication. Arguments: <auth-id> [auth-id ...]

mcp                          MCP helper operations
    load                     Load functions into cache. Arguments: <schema/svc> [id ...]
    unload                   Unload functions from cache. Arguments: <schema/svc> [id ...]
    ls                       List loaded functions. Arguments: <schema/svc> [id ...]
    get                      Get function details. Arguments: <function> [function ...]
    disable                  Disable or show disabled schemas/services for MCP modes. Arguments: <schema/svc> [id ...]
    enable                   Enable or show enabled schemas/services for MCP modes. Arguments: <schema/svc> [id ...]

Local file operations
cat                          Display the contents of a file on local machine. Arguments: <file>
cd                           Change working directory on local machine. Arguments: [dir]
info                         Get file details on local machine. Arguments: <dir/file>
ls                           List file, directory or regex matched items. Arguments: [dir/file/regex]
mkdir                        Make a directory on local machine. Arguments: <dir>
pwd                          Show the current directory on local machine
rm                           Remove a file, directory or regex matched items. Arguments: <dir/file/regex>

quit                         Exit this program. Same as bye, exit
help                         Show help

```

> Arguments inside <> are required.

> Arguments inside [] are optional.

> When typing a command, tips will show up for easy usage. Use &lt;tab&gt; key to select from the tip list.

### Features

#### Authentication

Following authentications are supported: <b>basic</b>, <b>oauth</b>, <b>mtls</b>, <b>token</b>, <b>cookie</b> and <b>oidc</b>.

Authentication is mainly required for service access; schema may also require authentication if it's hosted remotely.

```
auth add <auth1> basic <username> <password>

auth add <auth1> oauth <cert-url> <client-id> <client-secret>
auth add <auth1> oauth <cert-url> <client-id> '' <redirect-url> [scopes]

auth add <auth1> mtls <key-pem> <cert-pem> [trust-pem]

auth add <auth1> token <key> <token> <header/query>

auth add <auth1> cookie <url> [headers]

auth add <auth1> oidc <issuer-url> <client-id> <client-secret>
auth add <auth1> oidc <issuer-url> <client-id> '' <redirect-url> [scopes]
```

#### Schema

A schema refers to an OpenAPI schema definition, either from a remote URL or a local file.

> A schema can have its own prefix to identify its functions in case different services or schemas provide same functions.

```
schema add <schema-id> <url/file> [method] [auth]

// schema from a local file
schema add schema-1 /path-local-file

// schema from GET a remote URL with no auth
schema add schema-2 https://host...

// schema from a remote URL requiring auth
schema add schema-3 https://host... post
schema auth add schema-3 oauth <cert-url> <client-id> <client-secret>

// change prefix
schema prefix schema-1 <prefix>
```

#### Service

A web service provides functionalities by following an OpenAPI schema. Each endpoint or method is defined as a function.

> Similar to schema, a service can also have its own prefix to identify its functions in case different services or schemas provide same functions.

```
svc prefix <svc-id> <prefix>
```

#### Function

A function is implicitly an endpoint (method), from either a schema or service. When running in MCP modes, each function is exposed as an MCP tool.

```
// list functions of a service
svc func ls <schema-id>

// get a function signature
svc func get <schema-id> function-name

// generate a sample 
svc func sample <schema-id> function-name

// invoke remote method
svc func call <schema-id> function-name 'json-payload'
```

#### MCP

'mcp' module is to help test and configure schemas and services exposed as MCP tools.

```
// load functions into cache. Conflicts are returned if any
mcp load schema schema-1
mcp load svc svc-1

// unload from cache
mcp unload svc svc-1

// enable schema or service as MCP tools
mcp enable svc svc-1

// disable as MCP tools
mcp disable svc svc-1
```

#### Constants vs Parameters

Some services require definitive request headers and query parameters for its endpoints. 'svc const' is introduced to solve these scenarios.

'svc param' is used to control the commonly used parameters, which can be introspected by 'svc func get'.

```
>> help svc const
svc const                    Manage service constants
    get                      Get service constants. Arguments: <svc-id> [svc-id ...]
    set                      Set a constant. Arguments: <svc-id> <key> <value> <header/query>
    unset                    Unset a constant. Arguments: <svc-id> <key> <header/query>
>> help svc param
svc param                    Manage common parameters
    get                      Get service parameters. Arguments: <svc-id> [svc-id ...]
    set                      Set a parameter. Arguments: <svc-id> <key> <value>
    unset                    Unset a parameter. Arguments: <svc-id> <key> [key ...]
```

#### Regular Expression

Some commands support regular expressions. Following are some examples:

```
^A          Names starting with A
c$          Names ending with c
\.txt       Files ending with .txt
group.*     Same as .*group.*
\d          Match a digit 0-9
\s          Match a whitespace
(?i)        Prefix for case insensitive, like (?i)Abc
```
