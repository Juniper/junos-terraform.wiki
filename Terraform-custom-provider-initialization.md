Terraform provides and regularly updates documentation to create and use custom providers. Refer [link](https://www.terraform.io/docs/language/providers/index.html).

For terraform version < 0.13, it was simple to use custom providers. User can create a custom provider and execute the command ``terraform init`` for terraform to load it. 

From terraform version > 0.13, the process has become a bit complicated. One can refer the terraform documentation for detailed information. We are taking one such example - 

For jtaf the terraform provider generated will always be named ``terraform-provider-junos-device`` . We will also need the know/create the following information. 
```
* 10.x.x.x --> device hostname. For example we will keep it as 10.1.1.1 .
* <namespace> --> namespace used. For example we will keep it as ns.
* <VERSION> --> version number provided. This will need to be added to the test file. For example we will keep it as 1.0 .
* linux_amd64 --> bin type.
* terraform-provider-junos-device --> the actual provider created
```

``~/terraform.d`` is where the plugins are loaded. Directories need to be created inside it in specific format. 

```
user@demo:# tree terraform.d
terraform.d
└── plugins
    ├── 10.1.1.1
    │   └── ns
    │       └── junos-device
    │           └── 1.0
    │               └── linux_amd64
    │                   └── terraform-provider-junos-device
```

Below is how a custom test.tf file will look like. 
```
terraform {
  required_providers {
    junos-device = {
      source = "10.1.1.1/ns/junos-device"
      version = "1.0"
    }
  }
}

provider "junos-device" {
    host = "10.10.10.1"
    port = 22
    username = "user"
    password = "user123"
}
```