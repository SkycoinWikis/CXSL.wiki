![CXSL](../../Images/blob/master/headers/cxsl.png?raw=true)
[**HOME**](./../SkycoinProject/wiki) » [**CX**](../../CX/wiki) » [**CXSL**](./) » **STRING PACKAGE**

# string package

To use the string-functions you first have to import it:
```go
import "string"
```

## Table of Contents
* [string.strsub](#stringstrsub)
* [string.strocc](#stringstrocc)
* [string.strfind](#stringstrfind)
* [string.strapp](#stringstrapp)
* [string.strpre](#stringstrpre)
* [string.strsplit](#stringstrsplit)
* [string.strjoin](#stringstrjoin)

## string.strsub
With this function you can extract a substring from a given string 
```go
string.strsub(parent_string str, start_index_to_extract i32, end_index_to_extract i32)(sub_string str)
```
<details>
<summary>Example</summary>

```go
//string.strsub
////input
var parent_string str = "teststring"
var start_index_to_extract i32 = 2
var end_index_to_extract i32 = 5
////output
var sub_string str
////function call
sub_string = string.strsub(parent_string, start_index_to_extract, end_index_to_extract)
```
</details>

## string.strocc
With this function you can check if a substring is within the given string
```go
string.strocc(parent_string str, sub_string str)(is_found bool)
```
<details>
<summary>Example</summary>

```go
//string.strocc
////input
var parent_string str = "teststring"
var sub_string str = "tst"
////output
var is_found bool
////function call
is_found = string.strocc(parent_string, sub_string)
```
</details>

## string.strfind
With this function you get the index of a substring inside a parentstring
```go
string.strfind(parent_string str, sub_string str)(index_of_sub_string i32)
```
<details>
<summary>Example</summary>

```go
//string.strfind
////input
var parent_string str = "teststring"
var sub_string str = "str"
////output
var index_of_sub_string i32
////function call
index_of_sub_string = string.strfind(parent_string, sub_string)
```
</details>

## string.strapp
With this function you can add a string at the end of another string
```go
string.strapp(original_string str, string_to_add_after str)(combined_string str)
```
<details>
<summary>Example</summary>

```go
//string.strapp
////input
var original_string str = "test"
var string_to_add_after str = "string"
////output
var combined_string str
////function call
combined_string = string.strapp(original_string , string_to_add_after )
```
</details>

## string.strpre
With this function you can add a string in front of another string
```go
string.strpre(original_string str, string_to_add_before str)(combined_string str)
```
<details>
<summary>Example</summary>

```go
//string.strapp
////input
var original_string str = "test"
var string_to_add_before str = "string"
////output
var combined_string str
////function call
combined_string = string.strpre(original_string , string_to_add_before)
```
</details>

## string.strsplit
With this function you can split a string into an string array depending on the split argument
```go
string.strsplit(original_string str, argument_string str)(string_parts []str)
```
<details>
<summary>Example</summary>

```go
//string.strsplit
////input
var parent_string str = "test string with spaces"
var argument_string str = " "
////output
var string_parts_array []str
////function call
string_parts_array = string.strsplit(parent_string, argument_string)
```
</details>

## string.strjoin
With this function you can join an array of strings into one string glued with the glue_string
```go
string.strjoin(string_parts_array []str, argument_string str)(string_parts []str)
```
<details>
<summary>Example</summary>

```go
//string.strjoin
////input
var string_parts []str = []str{"test","string","parts","to","put","together"}
var glue_string str = " "
////output
var joined_string str
////function call
joined_string = string.strjoin(string_parts, glue_string)
```
</details>