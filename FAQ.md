### How does JTAF integrate with Terraform? 

Terraform provides support for providers(plugins). JTAF enables user to create this provider for juniper devices dynamically without having any dependency on device-type or device-release-version. Once the provider is created it can be initialized with terraform similar to any custom terraform provider. Refer [provider](https://www.terraform.io/docs/language/providers/index.html) for more details. 

### What is a good starting point for using JTAF? 

We have uploaded few sample videos for the user to get started with JTAF. These are small videos and cover installation requirements and few sample sets showing the JTAF functionality. One can find the video links in the [README](https://github.com/Juniper/junos-terraform/blob/master/README.md) page of this repository. Some basic sample sets can also be found in the [Samples](https://github.com/Juniper/junos-terraform/tree/master/Samples) directory. The directory in the Samples have their own README page explaining the details. 

### What technical knowledge user needs to use this? 

The user needs to be aware of the xpath concept and the configuration-set they need to configure in the device. This is required to generate the provider. The other details to be made are in human-readable language and user doesn't need to have prior coding experience or golang or similar.

### How to install golang and how to use it?

You can refer this [golang](https://golang.org/doc/install) installation page for steps for installing golang. Set the golang path in your bashrc file so you don't have to set it each time you login. 

### Can the provider modules be generated for the end-element(leaf level in yang file) at same hierarchy? 

Yes, The modules can be generated at any hierarchy. It is recommended to keep the hierarchy smaller in size. One can refer the Samples directory for a similar example. Refer [link ](https://github.com/Juniper/junos-terraform/tree/master/Samples/bgp_traceoptions_filename) .

### Can the provider modules be generated for the end-element(leaf level in yang file) at parent hierarchy? 

Yes, The modules can be generated at any hierarchy. It is recommended to keep the hierarchy smaller in size. If the parent has large number of elements having multiple sub-hierarchies and you only need few elements in them then generate multiple module with different hierarchies. One can refer the Samples directory for a similar example. Refer [link](https://github.com/Juniper/junos-terraform/tree/master/Samples/bgp_traceoptions_file) .

### Can mulitple modules be generated as part of single provider? 

Yes, multiple xpath or modules can be generated together as a single provider and can be set on the device using a single test file. One can refer the Samples directory for a similar example. Refer [link](https://github.com/Juniper/junos-terraform/tree/master/Samples/security_nat_source) .

### Can modules be generated for a list having multiple keys?

Yes, The modules can be generated at any hierarchy and multiple keys is supported. There may be a scenario when some keys are optional and that is still supported. One can refer the Samples directory for a similar example. Refer [link](https://github.com/Juniper/junos-terraform/tree/master/Samples/policy-options_policy-statement_from_route-filter) .

### How are modules generated for elements which have choices in their hierarchy? 

Choice are also supported in jtaf provider generation. One can refer the Samples directory for a similar example. Refer [link](https://github.com/Juniper/junos-terraform/tree/master/Samples/security_nat_source) .