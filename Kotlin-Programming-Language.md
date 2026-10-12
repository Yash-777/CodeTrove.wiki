[Kotlin Programming Language](https://kotlinlang.org/)

Kotlin is a modern, cross-platform, statically typed, general-purpose programming language developed by JetBrains.

https://kotlinlang.org/docs/kotlin-tour-hello-world.html#string-templates

Main entry point [Entry point](https://en.wikipedia.org/wiki/Entry_point)

The main() function is where your program starts from

```kt
// Hello, World! example
fun main() {
    val scope = "World"
    println("Hello, $scope!")
}
```
```kt
fun main(args: Array<String>) {
    for (arg in args) {
        println(arg)
    }
}
```

Key Characteristics & Features

  *  • Concise Syntax: Kotlin significantly reduces boilerplate code compared to Java, making programs faster to write and easier to maintain.
  *  • Null Safety: The language is built to explicitly handle null values, helping developers drastically reduce the common "NullPointerException" runtime crashes.
  *  • Multiplatform Support: Beyond the JVM, Kotlin can compile to JavaScript (for web development) or native binaries via LLVM (for iOS and desktop apps), allowing developers to share business logic across platforms.
  *  • Modern Paradigms: It seamlessly combines object-oriented and functional programming features, and uses coroutines for efficient asynchronous programming.

Primary Use Cases

 *  • Android Development: In 20[1](https://builtin.com/software-engineering-perspectives/kotlin)9, Google officially made Kotlin the preferred language for Android app development. Over 80% of the top 1,000 Android apps utilize it.
 *  • Backend & Server-Side: Thanks to its high performance and JVM compatibility, it is widely used for building robust server-side web applications.
 *  • Multiplatform Mobile (KMP): Developers use Kotlin to build shared codebases for both Android and iOS applications.


> var vs let vs const in js

Feature | var | let | const
-- | -- | -- | --
Scope | Function / Global | Block ({}) | Block ({})
Reassignment | ✅ Yes | ✅ Yes | ❌ No
Redeclaration | ✅ Yes | ❌ No | ❌ No
Hoisting Behavior | Initialized as undefined | Hoisted, but in Temporal Dead Zone (Throws Error) | Hoisted, but in Temporal Dead Zone (Throws Error)
Initial Value Required | ❌ No | ❌ No | ✅ Yes


Core Differences Explained
1. Scope (Where the variable lives)
 *  • var is function-scoped: If you declare a var inside a function, it is available anywhere within that function. If declared inside an if block or a loop, it "leaks" outside into the surrounding function or global scope.
 *  • let & const are block-scoped: They only exist inside the immediate curly braces {} where they are defined (like an if statement, for loop, or function block).
```javascript
if (true) {
  var standardVar = "I leak outside!";
  let blockLet = "I am trapped here!";
}
console.log(standardVar); // Logs: "I leak outside!"
console.log(blockLet);    // Throws ReferenceError
```
2. Reassignment vs. Redeclaration
 *  • var allows you to redeclare the exact same variable name in the same scope without errors, which often causes accidental bugs.
 *  • let allows you to update (reassign) the value, but you cannot redeclare it in the same scope.
 *  • const requires an initial value upon creation and cannot be reassigned or redeclared.
>💡 Important Note on const Objects/Arrays: const prevents the reassignment of the variable identifier itself, but it does not make objects or arrays immutable. You can still modify the internal properties of a const object or array.
```javascript
const user = { name: "Alex" };
user.name = "Sam"; // ✅ Valid: Modifying a property is allowed
user = { name: "Charlie" }; // ❌ TypeError: Reassignment is blocked
```
3. Hoisting & The Temporal Dead Zone (TDZ)
All three keywords are hoisted (lifted to the top of their scope during compilation), but how they are initialized differs:
 *  • var is hoisted and initialized with a value of undefined. You can access it before its line of declaration without crashing the script.
 *  • let and const are hoisted but not initialized. They sit in a "Temporal Dead Zone" (TDZ) until the engine reads the line they are declared on. Accessing them early throws a ReferenceError.
```javascript
console.log(x); // Logs: undefined
var x = 5;

console.log(y); // Throws ReferenceError
let y = [1](https://www.youtube.com/watch?v=pobWEaHNChY)0;
```
Modern Best Practices
As noted in a broad consensus among developers on Reddit and major tutorial platforms, you should write modern JavaScript using these rules:
1. Default to const for all variable declarations. This signals that the variable identifier won't be rewritten, making your code safer and more predictable.
[2](https://medium.com/@adarsh-d/differences-between-let-const-and-var-in-javascript-5ab152904784). Use let only when you explicitly know the variable's value needs to change later (e.g., counters in a for loop, toggles, or re-assignable math values).
[3](https://www.reddit.com/r/learnjavascript/comments/tomn5z/difference_between_var_let_and_const/). Avoid var entirely in modern projects. It is considered legacy syntax that introduces unnecessary scoping bugs.
If you want to dive deeper, let me know if you would like to look at how closures affect these variables or see more examples of let inside loops.

```js
// Hoisting 
console.log(x); // Logs: undefined
var x = 5;
//console.log(y); // Throws ReferenceError: Uncaught ReferenceError: y is not defined
//let y = 10;
console.log('Hoisting:', a, ':', b, ' | ', aa); // Throws ReferenceError

var h; // initialization with type: undefined
let k; // undefined  
//const j; // Uncaught SyntaxError: Missing initializer in const declaration
/*
 *  • const requires an initial value upon creation and cannot be reassigned or redeclared.
💡 Important Note on const Objects/Arrays: const prevents the reassignment of the variable identifier itself, but it does not make objects or arrays immutable. You can still modify the internal properties of a const object or array.
*/
console.log('Hoisting:', h, ':', k, ' | '); // VM815:11 Uncaught ReferenceError: j is not defined

var a = 10;
let b = 10;
const aa = 10;
console.log(a, ':', b, ' | ', aa);

// Reassignment vs. Redeclaration
// Reassignment 
a = 'aaaa';
b = 'bbbb';

//aa = 'sd'; // Uncaught TypeError: Assignment to constant variable.
//aa = 12; // Uncaught TypeError: Assignment to constant variable.
console.log(a, ':', b, ' | ', aa);

// Redeclaration
var a = 20;  // var allows you to redeclare the exact same variable name in the same scope without errors, which often causes accidental bugs.
// let allows you to update (reassign) the value, but you cannot redeclare it in the same scope.
//let b = 20; // Uncaught SyntaxError: Identifier 'b' has already been declared
//var b = 20; // Uncaught SyntaxError: Identifier 'b' has already been declared
//var aa = 10; // Uncaught SyntaxError: Identifier 'aa' has already been declared
console.log(a, ':', b, ' | ', aa);
```