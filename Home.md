Config file example appsett.json
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": ["host1","host2"],
  "Auth": {
    "Authority": "https://192.168.75.196/realms/CCFA",
    "RequireHttpsMetadata": false,
    "Audience": "W12321"
  },
  "ConnectionStrings": {
    "Rex": "http://192.168.75.214",
    "CONSUL_ADDR": "http://127.0.0.1:8500"
  },
  "PG": {
    "ClusterName": "pgclus1",
    "DBName": "dbnametest",
    "Username": "usertest",
    "Password": "r7446**!@#"
  },
  "Chronicler": {
    "Name": "testnameservice",
    "Tag": "",
    "Address": "http://192.168.75.166:5000",
    "UseConsule": true
  },
  "key1":5
}

```
___
Meta file - shoul be attached to config file appsett.json -> appsett.json.meta
```
# .meta
# comment files

# File metadata

FILE:
  type: 'json'
  path: 'appset.json' # Optional/ default: path w/o .meta

PARAMS:
  - ConnectionStrings/Rex: # Input_URL
      type: string
      sub_type: # optional for array
      readonly: True
      description: "REx connection string"
      output_url: "constr/service"
      render:
        ??? control: input_control
        display_name: "rex conn url"
        constraints:
          - cons1:
              args:
                -     
          - cons2:
              args:
                -
                -                
        additional: # specified info
  - ConnectionStrings/CONSUL_ADDR: # Input_URL
      type: string
      description: "connection string"
      output_url: "constr/service"
```
___
Optional file with locales
appsett.json.meta.locale
```
ConnectionStrings/Rex:
    description:
        ru_ru: "Строка подключения для сервиса rex"
        en_us: "rex service connection string"
        jp_jp: "Yamete kudasai"
    display_name:
        ru_ru: ""
        en_us: ""
        jp_jp: ""


ConnectionStrings/CONSUL_ADDR:
    description:
        ru_ru: ""
        en_us: ""
        jp_jp: ""
    display_name:
        ru_ru: ""
        en_us: ""
        jp_jp: ""
```
___
Forms/groups meta file
controls.meta
```
root/constr:
  description: "Connection strings"

root/constr/infras:
  description: "Connection strings for infrastructions services"

root/constr/service/pass:
  description: "Connection strings for logical services"


root/test:
  description: ""

- root
  - constr (infras)
    - service (pass)
  - test
```
```
{
    "root": {
        "child": {
            "constr": {
                "elem": [],
                "child": {
                    "infras": {
                        "elem": [],
                        "child":{}
                    },
                    "service": {
                        "elem": [],
                        "child":{
                            "pass":{}
                        }
                    }
                },
                "test": {}
            }
        },
        "elem": []
    }
}
```
```

tree/form/group/

tree:
  -

form:
  - 
```
___
Regulations doc
```
doctypes:
* json
* yaml
____

element types:
* string
* datetime
* numeric
* array # array of value types. one of string/datetime/numeric

Each output_URL from .meta files has to be described at controls.meta file
```
___