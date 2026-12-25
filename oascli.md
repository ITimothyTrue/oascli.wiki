# oascli

oascli is a CLI tool and universal client for OpenAPI-compliant web services. It can operate standalone or as a customizable MCP server — in either stdio or HTTP mode — enabling AI agents to interact with any service backed by an OpenAPI specification.

<!-- more -->

### Get Started

Download latest oascli from [https://github.com/ITimothyTrue/oascli/releases/tag/v1.1.0](https://github.com/ITimothyTrue/oascli/releases/tag/v1.1.0)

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

schema func ls schema1
```

2. add service instance and its authentication

```
svc add svc1 <server-addr> schema1

svc auth add svc1 basic <user> <passwd>
```

3. operate the remote service

```
svc func ls svc1

svc func call svc1 <function>
```

4. enable and validate MCP mode

```
schema enable schema1
svc enable svc1

schema validate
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
    disable                  Disable or show disabled schemas for MCP modes. Arguments: [schema-id ...]
    enable                   Enable or show enabled schemas for MCP modes. Arguments: [schema-id ...]
    validate                 Validate no conflicts among schemas for MCP modes
    func                     Manage schema functions

svc                          Manage service instances
    add                      Add a new web service. Arguments: <svc-id> <address> <schema-id>
    get                      Get service details. Arguments: <svc-id> [svc-id ...]
    ls                       List services. Arguments: [regex]
    rm                       Remove a service. Arguments: <svc-id> [svc-id ...]
    const                    Manage service constants
    param                    Manage common parameters
    disable                  Disable or show disabled services for MCP modes. Arguments: [svc-id ...]
    enable                   Enable or show enabled services for MCP modes. Arguments: [svc-id ...]
    auth                     Manage authentication for a service
    func                     Manage service functions

auth                         Manage authentications
    add                      Add a new authentication. Arguments: <auth-id> <type> <properties>
    get                      Get authentication details. Arguments: <auth-id> [auth-id ...]
    ls                       List authentications. Arguments: [regex]
    rm                       Remove an authentication. Arguments: <auth-id> [auth-id ...]
    test                     Test oauth/oidc/cookie authentication. Arguments: <auth-id> [auth-id ...]

Local file operations
cat                          Display the contents of a file on local machine. Arguments: <file>
cd                           Change working directory on local machine. Arguments: [dir]
info                         Get file details on local machine. Arguments: <dir/file>
ls                           List file, directory or regex matched items. Arguments: [dir/file/regex]
mkdir                        Make a directory on local machine. Arguments: <dir>
pwd                          Show the current directory on local machine
rm                           Remove a file, directory or regex matched items. Arguments: <dir/file/regex>
source                       Execute commands from a file. Arguments: <file>

quit                         Exit this program. Same as bye, exit
help                         Show help

```

> Arguments inside <> are required.

> Arguments inside [] are optional.

> When typing a command, use &lt;tab&gt; key to select from the tip list.

### Features

#### Authentication

Following authentications are supported: <b>basic</b>, <b>oauth</b>, <b>mtls</b>, <b>token</b>, <b>cookie</b> and <b>oidc</b>.

Authentication is usually required when invoking a service's functions.

```
// basic
auth add <auth1> basic <username> <password>

// mtls
auth add <auth1> mtls <key-pem> <cert-pem> [trust-pem]

// token
auth add <auth1> token <key> <token> <header/query>

// cookie
auth add <auth1> cookie <url> [headers] [manual/wait-sec]

// oauth# client-credentials
auth add <auth1> oauth secret <cert-url> <client-id> <client-secret>
// oauth# redirect-url
auth add <auth1> oauth authcode <cert-url> <client-id> <redirect-url> [scopes] [token-type]
// oauth# device code
auth add <auth1> oauth device <cert-url> <client-id> [scopes] [token-type]
// oauth# mtls
auth add <auth1> oauth mtls <cert-url> <client-id> <key> <cert> <trust>

// oidc# client-credentials
auth add <auth1> oidc secret <issuer-url> <client-id> <client-secret>
// oidc# redirect-url
auth add <auth1> oidc authcode <issuer-url> <client-id> <redirect-url> [scopes] [token-type]
// oidc# device code
auth add <auth1> oidc device <issuer-url> <client-id> [scopes] [token-type]
// oidc# mtls
auth add <auth1> oidc mtls <issuer-url> <client-id> <key> <cert> <trust>

```

#### Schema

A schema refers to an OpenAPI schema definition, either from a remote URL or a local file. Each endpoint or method is treated as a function.

> A prefix can be specified for a schema to make its functions recoganizable. In case different schemas provide same functions, a prefix can make a schema functions unique.

```
schema add <schema-id> <url/file>

// schema from a local file
schema add schema-1 /path-local-file

// schema from GET a remote URL
schema add schema-2 https://host...

// change prefix
schema prefix schema-1 <prefix>
```

#### Service

A web service is a concrete implementation of the corresponding schema. It usually requires an authentication to access its functions.

```
svc auth < add | get | rm | use >
```

#### Function

A function is implicitly an endpoint (method), defined in a schema. When running in MCP modes, each function is exposed as an MCP tool.

```
>> help schema func
schema func                  Manage schema functions
    ls                       List functions. Arguments: [schema-id ...]
    get                      Get function details. Arguments: <schema-id> <function> [function ...]
>> help svc func
svc func                     Manage service functions
    ls                       List functions. Arguments: <svc-id> [svc-id ...]
    get                      Get function details. Arguments: <svc-id> <function> [function ...]
    sample                   Generate sample payload for functions. Arguments: <svc-id> <function> [function ...]
    curl                     Generate a curl command for a function. Arguments: <svc-id> <function> [json/file]
    call                     Invoke a function. Arguments: <svc-id> <function> [json/file]
```

#### MCP

Both schemas and services need to be enabled to be exposed as MCP tools. Enabled schemas provide MCP tools. Enabled services specify the target servers to work with.

```
// expose schema as MCP tools
schema enable schema-1

// expose service for AI agent
svc enable svc-1

// run in HTTP
oascli -m http
```

#### Constants vs Parameters

Some services require definitive request headers or query parameters for its endpoints. 'svc const' is introduced to solve these scenarios.

'svc param' is used to define those commonly used parameters.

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

### Scenarios

#### Call an MCP tool

Each MCP tool is internally an endpoint from an OpenAPI schema. Use the domain language for the schema to work with it. For example, if working with github, it could be "list branches for repository ###"

#### Multiple service instances with same schema

If there are multiple services implementing the same schema, "__.service" parameter is provided in the MCP tool to specified which service to work with. Example is like "do something, for service: <service1>".

#### Access to ad-hoc service instances

If there are many service instances with same schema, it's not pratical to define all the services in oascli. For rarely used services, it's better to use them on demand. "__.server" and "__.auth" parameters are provided to specify the details of the ad-hoc service instance.

#### Conflicting schema endpoints

If different schemas provide same endpoints, there would be confliction, only the first endpoint is exposed as MCP tool. To solve this issue, use "schema prefix" to specify a proper prefix to identify the schema's endpoints.

#### Hot-start MCP HTTP mode

Instead of restarting HTTP mode when configuration is changed, use CTRL-C in HTTP terminal to pick up latest configurations without stops. Double continous CTRL-C will exit the program.

### Regular Expression

Some commands support regular expressions. Following are some examples:

```
^A          Names starting with A
c$          Names ending with c
group.*     Same as .*group.*
\d          Match a digit 0-9
\s          Match a whitespace
(?i)        Prefix for case insensitive, like (?i)Abc
```
