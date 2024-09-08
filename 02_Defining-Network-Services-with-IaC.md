

## The following steps were taken to define Network Services with IaC
* main.tf: contains the configuration for hashicorp/azurerm
* outputs.tf contains the definitions for the output values of your resources
* variables.tf: used for the declaration of variables, name, type, description, default values and additional meta data
* Dependencies are explicitly declared using:  "depends_on" within the main.tf in a resource block
