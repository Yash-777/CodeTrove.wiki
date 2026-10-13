
https://codemirror.net/

https://neil.fraser.name/software/JS-Interpreter/

----

Text editor
Remove Empty lines/Remove Duplicate lines - https://codebeautify.org/remove-empty-lines

CSV: https://codebeautify.org/delimited-text-extractor

----

Compilers: https://onecompiler.com/html

---

Tools: xml/html/json
```
https://codeshack.io/html-minifier/
HTML/XML Pretty Print / Minify
Pretty print and format HTML code online. Free HTML formatter with customizable indentation, line wrapping, and formatting options. Perfect for developers and web designers.
Compress HTML without changing what it renders.

Indent: 2, 3 and 4 spaces and Tabs: Formats the JSON using a specified level of indentation.
Mode: Pretty Print/Minify Single line
[toggle] Keep comments, unquote safe attribtes, minify inline css
```

---

Programming language Section: or http://localhost:5173/#/build/compiler?lang=java

```
https://en.wikipedia.org/wiki/Entry_point

[Java](https://en.wikipedia.org/wiki/Java_(programming_language)) programs start executing at the main [method](https://en.wikipedia.org/wiki/Method_(computer_science)) of a class, which has one of the following [method headings](https://en.wikipedia.org/wiki/Method_heading):

public static void main(String[] args);
public static void main(String... args);

Note that in Java, void main(String[] args); and void main(String args[]); are identical declarations; additionally, the [variadic form](https://en.wikipedia.org/wiki/Variadic_function) void main(String... args); is identical as variadics compile to an array type (the only difference is that void main(String... args) is marked as variadic in the [class metadata](https://en.wikipedia.org/wiki/Java_class_file)).

In [Kotlin](https://en.wikipedia.org/wiki/Kotlin_(programming_language)), the main function is often top-level, like so:

fun main() {
    println("No arguments")
}

// With arguments:
fun main(args: Array<String>) {
    println("First argument: ${args[0]}")
}

// concise-style:
fun main(args: Array<String>) = println(args.joinToString())

In [JavaScript](https://en.wikipedia.org/wiki/JavaScript) and [TypeScript](https://en.wikipedia.org/wiki/TypeScript), there is no "main" function as code is executed as soon as it is seen. However, it can be emulated like so:

// Non-async version:
function main(): void {
    console.log("Hello world");
}

// Async version:
async function main(): Promise<void> {
    console.log("Hello world");
}
```

----

Firebase:

```
https://console.firebase.google.com/project/node-firestore-service/overview
https://console.firebase.google.com/project/node-firestore-service/settings/iam

https://firebase.google.com/docs/sql-connect
```


----

node_modules: Windows Junction Link (Directory Link) for Shared node_modules (Windows)

```
https://chatgpt.com/c/01041d2a-9677-463e-852e-eb0f262cc063
create Central
C:\Common_Node\
    node_modules\
    package-lock.json  (optional)

mklink /J "C:\myapp\node_modules" "C:\Common_Node\node_modules"
   Junction created for C:\myapp\node_modules <<===>> C:\Common_Node\node_modules
mklink /J "C:\myapp2\node_modules" "C:\Common_Node\node_modules"

🔥 Example Folder Structure
C:\
 ├── Common_Node\
 │     └── node_modules\
 │
 ├── myapp\
 │     └── node_modules → Junction Link to Common_Node/node_modules
 │
 └── myapp2\
       └── node_modules → Junction Link

⚠ Limitations: Use for same code base working on different features at a time
- All apps must use same dependency versions.
- npm install inside project must be avoided — always install in the common folder.

Symbolic Link (Optional):
```

----

Semantic Versioning Cheatsheet: https://bytearcher.com/goodies/semantic-versioning-cheatsheet/

https://github.com/Yash-777/AngularJsSpringProject/wiki/Angular-2-SetUP-with-NodeJS

<img width="500" height="284" alt="image" src="https://github.com/user-attachments/assets/ac1da75d-47dc-43f4-be37-02cd0c9a8a84" />


```
https://www.w3schools.com/git/git_staging_environment.asp?remote=github
```