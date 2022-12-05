# Syntax
***
## Vector Creation
Vector Creation
```js
var vector = new Vector3(1, 2, 3); // Can be Vector2, 3, & 4
```
***
Swizzling (Supports Number, Vector2, Vector3, and Vector4 outputs)
```js
vector.xyx;
vector.xxxz;
vector.yz;
vector.x;
```
***
## Math Functions
Addition/Subtraction/Multiplication/Division
```js
vectorA.add(vectorB);
vectorA.sub(vectorB); // .subtract
vectorA.mul(vectorB); // .multiply
vectorA.div(vectorB); // .divide
vectorA.exp(vectorB); // .pow
```
***
Scalar Multiplication
```js
vectorA.scale(numberB);
```
***
Length/Distance
```js
vector.len(); // .length
vectorA.dist(vectorB); // .distance
```
***
Normalization
```js
vector.norm(); // .normalize
```
***
Dot Product
```js
vectorA.dot(vectorB);
```
***
Linear Interpolation
```js
vectorA.lerp(vectorB, t); // .interpolate | Note: t is a number between 0 and 1
```
***
Cross Products (Vector3 & Vector4 ONLY)
```js
vec3A.cross(vec3B);
```
***
Reflection (Vector3 & Vector4 ONLY)
```js
vec3A.reflect(vec3Normal);
```
***
## Non-Math Functions
Vector To Array
```js
vector.toArray();
```
***
Vector To String
```js
vector.toString(); // Note: Outputs using (x, y) or (x, y, z) syntax
```
***
Setting the value of a vector
```js
vector.set(1, 2, 3);
```
***
Array to vector
```js
array.toVector(); // Note: Outputs error if Array length is not equal to 2, 3 or 4
```
***