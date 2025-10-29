# Creating Application Load Balancer using Terraform
Terraform is a tool for building infrastructure with various technologies including Amazon AWS, Microsoft Azure, Google Cloud, and vSphere. 
Here is a simple document on how to use Terraform to build an AWS ALB Application load balancer.

## Features
- Easy to customise with just a quick look with terrafrom code.
- AWS informations are defined using tfvars file and can easily changed.
- Project name is appended to the resources that are creating which will make easier to identify the resources.

## Terraform Installation
- Create an IAM user on your AWS console that have access to create the required resources.
- Create a dedicated directory where you can create terraform configuration files.
- Download and install Terrafom, click here [Terraform](https://developer.hashicorp.com/terraform/install)

```
wget https://releases.hashicorp.com/terraform/1.13.4/terraform_1.13.4_linux_amd64.zip
--2025-10-29 02:45:40--  https://releases.hashicorp.com/terraform/1.13.4/terraform_1.13.4_linux_amd64.zip
ls -l
-rwxr-xr-x. 1 root root 100405432 Oct 15 09:47 terraform  <<=======
-rw-r--r--. 1 root root  30636240 Oct 15 10:44 terraform_1.13.4_linux_amd64.zip
mv terraform /usr/bin/
which terraform 
/usr/bin/terraform
```

## Lets create a file for declaring the variables.
> Note : The terrafom files must be created with .tf extension.

This is used to declare the variable and pass values to terraform source code.

> vim variables.tf

Declare the variables for initialising terraform (for terraform provider file )
```
variable "region" {}
variable "access_key" {}
variable "secret_key" {}
variable "project" {}
variable "vpc_cidr" {}
```
## Create the provider file.
> Note : Terraform relies on plugins called "providers" to interact with remote systems. Terraform configurations must declare which providers they require, so that Terraform can install and use them. I'm using AWS as provider.

 ```
 vim provider.tf
 ```

 ```
 provider "aws" {
  region     = var.region
  access_key = var.access_key
  secret_key = var.secret_key
}
 ```

## Create a terraform.tfvars
> Note : A terraform.tfvars file is used to set the actual values of the variables.
```
 vim terraform.tfvars
```
```
region = "Desired region"
access_key = "IAM user access_key"
secret_key = "IAM user secret_key"
project = " Your project name"
vpc_cidr = "VPC cidr block"

```
The Basic configuration for terraform aws is completed. Now we need to initialize the terraform using the loaded values.

