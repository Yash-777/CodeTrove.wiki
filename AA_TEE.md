## 5. Core Java notes from the wiki

<details><summary>Method signature and Java OOP concepts</summary>

**Method signature:** It consists of method name and parameter list (number/type/order of the parameters). `methodName(parametersList)`. An instance method in a subclass with the same `signature` and `return type` as an instance method in the super-class **overrides** the super-class's method.

```mermaid
flowchart LR
    A["A"] --> B["B"] --> C["C"]
```

*Multilevel inheritance: A → B → C.*

```mermaid
flowchart BT
    B["B"] --> A["A"]
    B --> C["C"]
```

*Multiple inheritance (diamond problem): one class with two parents. Java does not support it for classes; interfaces are allowed.*

```text
Java OOP concepts
Class  - Collection of a common features of a group of object [static/instance Fields, blocks and Methods]
Object - Instance of a class (instance fields)
Abstraction - Process of hiding complex info and providing required info like API, Marker Interfaces ...
Encapsulation(Security) - Class Binding up with data members(fields) and member functions.
Inheritance  (Reusability by placing common code in single class)
 1. Multilevel - {A -> B -> C} 2. Multiple - Diamond problem {A <- (B) -> C} [Java not supports] 3. Cyclic {A <-> B} [Java not supports]
 * Is-A   Relation - Class A extends B
 * Has-A  Relation - Class A { B obj = new B(); } - (Composition/Aggregation)
Polymorphism (Flexibility) 1. Compile-Time Overloading    2. Runtime Overriding  [Greek - "many forms"]
```

| Concept | Simple meaning |
|---|---|
| Class | Blueprint with fields, blocks and methods |
| Object | A real instance of a class (holds instance fields) |
| Abstraction | Hide complexity, show only what is needed (API, interfaces) |
| Encapsulation | Bundle data and methods; protect data (private fields + getters/setters) |
| Inheritance | Reuse common code in a parent class |
| Is-A | `class A extends B` |
| Has-A | `class A { B obj = new B(); }` (composition / aggregation) |
| Polymorphism | Many forms: compile-time (overloading) and runtime (overriding) |

```java
int[] arr = {1,2,3}; int arrLength = arr.length;   // Fixed length of sequential blocks to hold same data type
String str = "Yash"; int strLength = str.length(); // Immutable Object value can't be changed.

List<?> collections = new ArrayList<String>(); int collectionGroupSize = collections.size();
Map<?, ?> mapEntry = new HashMap<String, String>();
Set<?> keySet = mapEntry.keySet();      // Set of Key's
Set<?> entrySet = mapEntry.entrySet();  // Set of Entries [Key, Value]

// Immutable Objects once created they can't be modified. final class Integer/String/Employee
Integer val = Integer.valueOf("100"); String str2 = String.valueOf(100); // Immutable classes
final class Employee { // All Wrapper classes, java.util.UUID, java.io.File ...
    private final String empName; // Field as Final(values can be assigned only once) Only getter functions.
    public Employee(String name) { this.empName = name; }
}
```

In a class-based object-oriented language, in general, state is carried by instances, methods are carried by classes, and inheritance is only of structure and behavior.

</details>

<details><summary>JDK, JRE and JAVA_HOME setup notes</summary>

> You can check your current JDK and JRE versions on your command prompt respectively:

| Tool | Command (from `C:\Program Files\Java\jdk1.8.0_121\bin`) | Output |
|---|---|---|
| JDK (compiler) | `javac -version` | `javac 1.8.0_121` |
| JRE (runtime) | `java -version` | `java version "1.8.0_102"` |

**JAVA_HOME** must be set to a **JDK**, otherwise Maven projects lead to a compilation error:

```text
[ERROR] No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?
```

> Fatal error compiling: `invalid target release`. The JRE and JDK must be of the same version `1.8.0.XXX`.

> **Disable TLS 1.0 and 1.1** (`security-libs/javax.net.ssl`): TLS 1.0 and 1.1 are versions of the TLS protocol that are no longer considered secure and have been superseded by more secure and modern versions (TLS 1.2 and 1.3).

</details>


</details>
</details>