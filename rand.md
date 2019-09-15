![CX](../../Images/blob/master/headers/cx.png?raw=true)
[**HOME**](../../SkycoinProject/Wiki) » [**CX**](../../CX/Wiki) » [**CXSL**](./) » **RANDOM PACKAGE**

> The package has a bug at the moment, that will be fixed soon.

# random package

To use the random-functions you first have to import it:
```go
import "random"
```
Then you have to make a **random.Random** variable inside your main and feed it with a type i64 seed.

```go
var r random.Random
var seed i64

seed = time.UnixNano()
r = random.random(seed)
```
To get then a random number you have to call one of the following functions:

### Table of Contents
* random number
  * [random.drand `f64`](#randomdrand)
  * [random.frand `f32`](#randomfrand)
  * [random.irand `i32`](#randomirand)
  * [random.lrand `i64`](#randomlrand)
* random number in range
  * [random.drange `f64`](#randomdrange)
  * [random.frange `f32`](#randomfrange)
  * [random.irange `i32`](#randomirange)
  * [random.lrange `i64`](#randomlrange)

## random.drand
With this function you get a random f64-type number.
```go
random.drand()(random_number f64)
```
<details>
<summary>Example</summary>

```go
//random.drand
////output
var random_number f64
////function call
random_number = r.drand()
```
</details>

## random.frand
With this function you get a random f32-type number.
```go
random.frand()(random_number f32)
```
<details>
<summary>Example</summary>

```go
//random.frand
////output
var random_number f32
////function call
random_number = r.frand()
```
</details>

## random.irand
With this function you get a random i32-type number.
```go
random.drand()(random_number i32)
```
<details>
<summary>Example</summary>

```go
//random.irand
////output
var random_number i32
////function call
random_number = r.irand()
```
</details>

## random.lrand
With this function you get a random i64-type number.
```go
random.lrand()(random_number i64)
```
<details>
<summary>Example</summary>

```go
//random.lrand
////output
var random_number i64
////function call
random_number = r.lrand()
```
</details>

## random.drange
With this function you get a random f64-type number in the given range.
```go
random.drange(from f64, upto f64)(random_number f64)
```
<details>
<summary>Example</summary>

```go
//random.drange
////input
var from f64 = 1.0D
var upto f64 = 10.0D
////output
var random_number f64
////function call
random_number = r.drange(from, upto)
```
</details>

## random.frange
With this function you get a random f32-type number in the given range.
```go
random.frange(from f32, upto f32)(random_number f32)
```
<details>
<summary>Example</summary>

```go
//random.frange
////input
var from f32 = 1.0
var upto f32 = 10.0
////output
var random_number f32
////function call
random_number = r.frange(from, upto)
```
</details>

## random.irange
With this function you get a random i32-type number in the given range.
```go
random.irange(from i32, upto i32)(random_number i32)
```
<details>
<summary>Example</summary>

```go
//random.irange
////input
var from f32 = 1.0
var upto f32 = 10.0
////output
var random_number f32
////function call
random_number = r.irange(from, upto)
```
</details>

## random.lrange
With this function you get a random i64-type number in the given range.
```go
random.irange(from i64, upto i64)(random_number i64)
```
<details>
<summary>Example</summary>

```go
//random.irange
////input
var from i64 = 1L
var upto i64 = 10L
////output
var random_number i64
////function call
random_number = r.irange(from, upto)
```
</details>