# terraform-validator [![Mentioned in Awesome Go](https://awesome.re/mentioned-badge.svg)](https://github.com/avelino/awesome-go#validation)                

Terraform is a Go library that help you ensure that a terraform folder answer to your norms and conventions rules. This can be really useful in several cases :
* You're a team that want to have a clean and maintainable code
* You're a lonely developer that develop a lot of modules and you want to have a certain consistency between them
* ...


**The main features are:**         
 * [x] ensure that the terraform blocknames follow the given pattern
 * [x] ensure that blocks are in a wanted files (for example output blocks must be in `outputs.tf`)
 * [x] ensure that mandatory `.tf` files are present
 * [x] ensure that a terraform version has been set
 * [x] ensure that the providers version has been set
 * [x] layering is handled (you can check terraform folders recursively)

:warning: **Terraform 0.12+ is supported only by the versions 2.0.0 and higher**.