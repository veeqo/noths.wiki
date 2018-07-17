First you need to ensure you have [swagger-codegen](https://github.com/swagger-api/swagger-codegen) installed (version 2.3.1 or newer).

To refresh api schemas execute
```shell
bin/refresh_schemas
```
This script will download latest api schemas and will apply fixes to make them compatible with swagger-codegen.
If you want to skip fixes execute.

```shell
bin/refresh_schemas --skip-amendments
```

Bump gem version in `swagger_config.json` and then execute
```shell
bin/generate_gem
```

