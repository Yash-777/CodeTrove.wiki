
<details><summary>Claude: Java + Spring + Selenium Automation: Interview Q&A (Short Answers)</summary>

## 1. Core Java & OOP

<details><summary>1. What are the four pillars of OOP? Give a real example of each from an automation framework.</summary>

- **Encapsulation:** private locators/fields in a Page class, exposed through public methods.
- **Inheritance:** `LoginTest extends BaseTest` reuses setup/teardown.
- **Polymorphism:** `WebDriver driver = new ChromeDriver();` The same interface works for any browser.
- **Abstraction:** tests call `loginPage.login(user, pass)` without knowing the locators or steps behind it.
</details>

<details><summary>2. Difference between abstract class and interface. When would you use each?</summary>

An abstract class can have state, constructors, and both concrete and abstract methods, and a class can extend only one. An interface defines a contract and a class can implement many. Since Java 8, interfaces can have `default` and `static` methods. Use an abstract class for shared base code (`BasePage`) and an interface for capabilities (`Reporter`, `WebDriver`).
</details>

<details><summary>3. Method overloading vs. overriding.</summary>

**Overloading:** same method name, different parameters, resolved at compile time. **Overriding:** a subclass redefines a parent method with the same signature, resolved at runtime.
</details>

<details><summary>4. How does HashMap work internally? What happens on hash collisions?</summary>

It uses an array of buckets. The index comes from `hash(key)`. Colliding keys are chained in a linked list, which becomes a red-black tree once a bucket reaches 8 entries (and the table has 64 or more slots). `equals()` finds the exact key within a bucket. The map resizes at a 0.75 load factor.
</details>

<details><summary>5. ArrayList vs. LinkedList; HashSet vs. TreeSet.</summary>

`ArrayList` is backed by an array: fast random access, slow middle inserts. `LinkedList` is a doubly linked list: fast inserts/removes at the ends, slow access by index. `HashSet` is unordered with O(1) operations. `TreeSet` is sorted with O(log n) operations.
</details>

<details><summary>6. final, finally, and finalize.</summary>

`final` makes a variable constant, a method non-overridable, or a class non-extendable. `finally` is a block that always runs after try/catch. `finalize()` is a deprecated GC hook that should not be used.
</details>

<details><summary>7. Checked vs. unchecked exceptions. How do you handle exceptions in test code?</summary>

Checked exceptions (`IOException`) must be handled or declared at compile time. Unchecked ones (`RuntimeException` subclasses) need not be. In tests, let failures propagate, catch only to log or take a screenshot and then rethrow, and wrap checked exceptions in custom runtime exceptions.
</details>

<details><summary>8. What Java 8 features have you used?</summary>

Lambdas, Streams, `Optional`, functional interfaces, method references, and default methods.
```java
List<String> texts = driver.findElements(By.css(".item"))
    .stream().map(WebElement::getText).collect(Collectors.toList());
```
</details>

<details><summary>9. String vs. StringBuilder vs. StringBuffer. Why is String immutable?</summary>

`String` is immutable. `StringBuilder` is mutable and not thread-safe (fast). `StringBuffer` is mutable and synchronized (slower). `String` is immutable for security, thread-safety, string pool reuse, and cached hashCode.
</details>

<details><summary>10. What is the Singleton pattern? How do you make it thread-safe?</summary>

It ensures one instance per JVM with a global access point. Make it thread-safe with an `enum` singleton, the static holder idiom, or double-checked locking with a `volatile` instance.
</details>

<details><summary>11. Explain equals() and hashCode() and why they must be consistent.</summary>

`equals()` defines logical equality and `hashCode()` picks the hash bucket. Equal objects must return equal hash codes. Otherwise `HashMap` and `HashSet` can't find or deduplicate them.
</details>

<details><summary>12. Basic multithreading: synchronized, volatile, ExecutorService. Why does it matter for parallel tests?</summary>

`synchronized` gives mutual exclusion. `volatile` guarantees visibility across threads. `ExecutorService` manages a thread pool. For parallel tests, each thread needs its own `WebDriver` (use `ThreadLocal`), and any shared state (reports, data) must be thread-safe.
</details>

## 2. Spring & Spring Boot

<details><summary>1. What is Inversion of Control and Dependency Injection?</summary>

IoC means the container creates and manages objects instead of your code. DI is how IoC is done: the container injects an object's dependencies instead of the object creating them with `new`.
</details>

<details><summary>2. Constructor vs. setter vs. field injection. Which do you prefer?</summary>

Constructor injection is preferred. It supports immutable (`final`) fields, makes required dependencies explicit, and is easy to unit test. Setter injection suits optional dependencies. Field injection (`@Autowired` on a field) is discouraged because it is hard to test and hides dependencies.
</details>

<details><summary>3. What does @SpringBootApplication do?</summary>

It combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`. Together they mark a config class, turn on auto-configuration, and scan the current package and sub-packages for beans.
</details>

<details><summary>4. @Component vs. @Service vs. @Repository vs. @Controller.</summary>

All are stereotype annotations that register beans. `@Component` is generic. `@Service` marks business logic. `@Repository` marks the data layer and adds persistence exception translation. `@Controller` marks the web layer.
</details>

<details><summary>5. @RestController vs. @Controller.</summary>

`@RestController` is `@Controller` plus `@ResponseBody`, so return values are written directly to the response body as JSON/XML. `@Controller` typically returns view names.
</details>

<details><summary>6. Bean scopes.</summary>

**singleton** (default): one instance per container. **prototype**: a new instance on each request for the bean. **request**: one per HTTP request. **session**: one per HTTP session.
</details>

<details><summary>7. How does Spring Boot auto-configuration work?</summary>

Boot scans the classpath and uses conditional annotations (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`) to configure beans automatically. For example, finding H2 on the classpath configures a DataSource. You can override any of it with your own beans or properties.
</details>

<details><summary>8. What are Spring profiles?</summary>

Profiles group beans and config per environment. Use `@Profile("qa")` and files like `application-qa.properties`. Activate with `spring.profiles.active=qa` or `-Dspring.profiles.active=qa`.
</details>

<details><summary>9. How do you handle exceptions globally?</summary>

Use `@ControllerAdvice` (or `@RestControllerAdvice`) with `@ExceptionHandler` methods that return consistent error responses and status codes.
</details>

<details><summary>10. How does Spring Data JPA work? CrudRepository vs. JpaRepository?</summary>

You declare a repository interface and Spring generates the implementation, including derived queries like `findByEmail`. `CrudRepository` provides basic CRUD. `JpaRepository` extends it with paging, sorting, `flush()`, and batch operations.
</details>

<details><summary>11. application.properties vs. application.yml. How do you externalize config?</summary>

Both hold config: `.properties` is flat key=value and `.yml` is hierarchical. Externalize with environment variables, command-line args, profile-specific files, `@Value`, `@ConfigurationProperties`, or Spring Cloud Config.
</details>

<details><summary>12. How can you use Spring in a test automation framework?</summary>

Make page objects, drivers, and utilities Spring beans and inject them with `@Autowired`. Load environment config with `@Value`/`@ConfigurationProperties` and profiles. Use `@Scope("prototype")` (or a thread-bound scope) for drivers in parallel runs. Extend `AbstractTestNGSpringContextTests` for TestNG.
</details>

## 3. Selenium WebDriver (Java)

<details><summary>1. Explain the Selenium architecture.</summary>

Test script (client library) → W3C WebDriver protocol over HTTP → browser driver (chromedriver, geckodriver) → real browser. The driver translates commands into native browser actions and returns the results.
</details>

<details><summary>2. findElement vs. findElements.</summary>

`findElement` returns the first match and throws `NoSuchElementException` if none is found. `findElements` returns a list, which is empty if nothing is found.
</details>

<details><summary>3. Implicit vs. explicit vs. fluent wait. Why not mix implicit and explicit?</summary>

**Implicit:** a global timeout for all `findElement` calls. **Explicit** (`WebDriverWait`): waits for a specific condition on a specific element. **Fluent:** an explicit wait with configurable polling and ignored exceptions. Mixing implicit and explicit can cause unpredictable, longer timeouts.
</details>

<details><summary>4. Locator strategies: which do you prefer? CSS vs. XPath?</summary>

Prefer `id`, then CSS, then XPath. CSS is faster and more readable. XPath is more powerful: it can traverse upward (`ancestor`, `parent`) and match by text.
</details>

<details><summary>5. Absolute vs. relative XPath. Write one using contains / following-sibling / ancestor.</summary>

Absolute starts at the root (`/html/body/div[1]/...`) and is brittle. Relative starts with `//` and is more resilient.
```xpath
//button[contains(@class,'btn-primary')]
//label[text()='Email']/following-sibling::input
//td[text()='John']/ancestor::tr
```
</details>

<details><summary>6. How do you handle dynamic elements and StaleElementReferenceException?</summary>

Use explicit waits with `ExpectedConditions` and dynamic locators (`contains`, `starts-with`). For stale elements, which occur when the DOM refreshes, re-locate the element (don't cache it) or retry the action.
</details>

<details><summary>7. How do you handle alerts, frames, multiple windows, and file uploads?</summary>

- **Alert:** `driver.switchTo().alert().accept()`
- **Frame:** `driver.switchTo().frame(...)`, then `defaultContent()` to return
- **Windows:** loop over `getWindowHandles()` and `switchTo().window(handle)`
- **Upload:** `fileInput.sendKeys("/path/file.pdf")` on `<input type="file">`
</details>

<details><summary>8. How do you handle dropdowns?</summary>

For a native `<select>`, use the `Select` class (`selectByVisibleText`, `ByValue`, `ByIndex`). For custom dropdowns, click to open, then click the option by locator.
</details>

<details><summary>9. What are Actions class and JavascriptExecutor used for?</summary>

`Actions` handles hover, drag-and-drop, right-click, double-click, and key combinations. `JavascriptExecutor` runs JS to scroll, click intercepted elements, or read or set values.
</details>

<details><summary>10. How do you run tests in parallel? What is ThreadLocal<WebDriver> and why is it needed?</summary>

Configure parallelism in TestNG (`parallel="methods|classes|tests"`, `thread-count`). `ThreadLocal<WebDriver>` gives each thread its own driver instance, so parallel tests don't share or overwrite a single static driver.
</details>

<details><summary>11. What is Selenium Grid? How does it differ from running locally?</summary>

Grid runs tests on remote machines (nodes) across browsers and OSes in parallel, using `RemoteWebDriver`. Running locally uses one machine's browsers. Selenium 4 Grid has a Router, Distributor, Session Map, and Nodes, and can run standalone, hub/node, or fully distributed.
</details>

<details><summary>12. Headless execution and cross-browser testing: how do you set them up?</summary>

Headless: `options.addArguments("--headless=new")`. Cross-browser: pass the browser name from `testng.xml` or config to a driver factory, and run on Grid or a cloud provider (BrowserStack, Sauce Labs).
</details>

<details><summary>13. How do you take screenshots on test failure?</summary>

Cast the driver to `TakesScreenshot` and call `getScreenshotAs(OutputType.FILE)`. Trigger it from `ITestListener.onTestFailure` and attach it to the report.
</details>

<details><summary>14. How would you reduce test flakiness?</summary>

Use explicit waits instead of `Thread.sleep`, stable locators, independent tests, isolated test data, a stable test environment, and limited retries. Always find and fix the root cause.
</details>

<details><summary>15. What's new in Selenium 4?</summary>

Relative locators (`above()`, `below()`, `toLeftOf()`), `newWindow()` / new tab API, DevTools/BiDi support, a redesigned Grid, W3C-compliant protocol, and Selenium Manager (auto driver management in 4.6+).
</details>

## 4. Automation Framework Design

<details><summary>1. Walk me through the framework you built or worked on.</summary>

Structure your answer by layers: **Tests** (TestNG/JUnit) → **Page Objects** → **Core utilities** (driver factory, waits, config) → **Test data** (JSON/Excel/DB) → **Reporting/logging** (Extent/Allure, Log4j2) → **Build/CI** (Maven + Jenkins). Mention the language, tools, and what you personally owned.
</details>

<details><summary>2. What is Page Object Model? What is Page Factory, and why is it less favored now?</summary>

POM puts each page's locators and actions in a class, separating test logic from UI details. Page Factory (`@FindBy` + `initElements`) is a lazy-proxy helper. It's less favored because of stale element issues, hidden lazy lookups, and weaker flexibility. Plain `By` locators with explicit waits are simpler.
</details>

<details><summary>3. Data-driven vs. keyword-driven vs. hybrid frameworks.</summary>

**Data-driven:** the same test runs with multiple data sets. **Keyword-driven:** actions are defined as keywords (e.g. `click`, `login`) in external files. **Hybrid:** combines both, often with POM.
</details>

<details><summary>4. How do you manage test data?</summary>

Use external sources (JSON, Excel, CSV, DB) loaded via `@DataProvider` or utilities. Keep data separate from tests, make it environment-specific, and create/clean up data through APIs or the DB for isolation.
</details>

<details><summary>5. How do you handle configuration, environments, and secrets?</summary>

Use property/YAML files per environment, selected by a system property or profile (`-Denv=qa`). Keep secrets out of the repo: use environment variables, CI secret stores, or a vault.
</details>

<details><summary>6. How do you implement logging and reporting?</summary>

Logging with Log4j2/SLF4J (levels, file and console appenders). Reporting with ExtentReports or Allure, hooked through TestNG listeners, with screenshots and logs attached to failures.
</details>

<details><summary>7. How do you integrate with CI/CD?</summary>

Run tests with Maven (`mvn test -Dsuite=...`) in a Jenkins, GitHub Actions, or GitLab CI pipeline. Trigger on commit, nightly, or on demand. Publish reports as artifacts and notify on failure.
</details>

<details><summary>8. How would you design a framework that supports both UI and API tests?</summary>

Use a shared core (config, reporting, data, base test) with separate layers for UI (page objects) and API (REST Assured clients/services). Use API calls for test setup and teardown to speed UI tests up.
</details>

<details><summary>9. How do you make a framework maintainable and scalable for a team?</summary>

Follow clear layering and naming conventions, avoid duplication, keep config external, code review, document, version-control, and design for parallel execution from the start.
</details>

<details><summary>10. How do you implement retry logic for failed tests?</summary>

Implement TestNG's `IRetryAnalyzer` (return `true` while the retry count is below the maximum) and attach it via the annotation or an `IAnnotationTransformer`. Use it sparingly so it doesn't mask real bugs.
</details>

<details><summary>11. Have you used BDD/Cucumber? Pros and cons?</summary>

**Pros:** readable Gherkin scenarios, a shared language between business and QA, and reusable steps. **Cons:** extra maintenance layer, slower, steps can become messy or over-generic, and it's overkill for purely technical teams.
</details>

<details><summary>12. How do you decide what to automate and what not to?</summary>

Automate stable, repetitive, high-value, data-heavy, and regression-critical tests (smoke, core flows). Don't automate frequently changing UI, one-off tests, or tests needing human judgment (usability, visual look).
</details>

## 5. TestNG / JUnit

<details><summary>1. Key TestNG annotations and their execution order.</summary>

`@BeforeSuite` → `@BeforeTest` → `@BeforeClass` → `@BeforeMethod` → `@Test` → `@AfterMethod` → `@AfterClass` → `@AfterTest` → `@AfterSuite`.
</details>

<details><summary>2. @BeforeMethod vs. @BeforeClass vs. @BeforeSuite.</summary>

`@BeforeMethod` runs before every test method, `@BeforeClass` once before the first method in a class, and `@BeforeSuite` once before everything in the suite.
</details>

<details><summary>3. How do you do parameterization?</summary>

`@DataProvider` returns `Object[][]` for data-driven tests. Alternatively, use `@Parameters` with values from `testng.xml`.
</details>

<details><summary>4. Test dependencies: dependsOnMethods, groups, priority.</summary>

`dependsOnMethods` runs a test only if another passes (it is skipped otherwise). `groups` categorize tests (e.g. smoke, regression) so you can run or exclude them. `priority` sets execution order (lower runs first).
</details>

<details><summary>5. How do you run tests in parallel in TestNG?</summary>

In `testng.xml`: `<suite parallel="methods" thread-count="4">`. It can also be set to `classes` or `tests`. `@DataProvider(parallel = true)` parallelizes data sets. Ensure thread-safe drivers.
</details>

<details><summary>6. TestNG vs. JUnit 5: key differences.</summary>

TestNG has built-in groups, dependencies, `@DataProvider`, and `testng.xml` suite and parallel config. JUnit 5 is modular (Platform, Jupiter, Vintage), with `@ParameterizedTest`, `@Nested`, extensions, and tags. JUnit 5 relies on extensions for features TestNG has built in.
</details>

<details><summary>7. JUnit 5 annotations.</summary>

`@BeforeEach` / `@AfterEach` (per test), `@BeforeAll` / `@AfterAll` (static, once), `@ParameterizedTest` (with `@ValueSource`, `@CsvSource`), `@Nested` (inner test classes), `@Tag` (filtering).
</details>

<details><summary>8. Hard vs. soft assertions. When to use SoftAssert?</summary>

A hard assertion stops the test at the first failure. `SoftAssert` collects failures and reports them together when you call `assertAll()`. Use soft asserts to verify multiple independent fields on one page.
</details>

<details><summary>9. What are TestNG listeners?</summary>

Interfaces that hook into test lifecycle events: `ITestListener` (start, success, failure, skip), `ISuiteListener`, `IInvokedMethodListener`. They are commonly used for screenshots, logging, and reporting.
</details>

<details><summary>10. How do you skip or ignore tests?</summary>

TestNG: `@Test(enabled = false)` or `throw new SkipException(...)`, or exclude via groups. JUnit 5: `@Disabled`.
</details>

## 6. REST API Development & Testing

<details><summary>1. What makes an API RESTful?</summary>

It follows REST constraints: client-server, stateless, cacheable, uniform interface (resources identified by URIs, standard HTTP methods), layered system, and optionally code on demand.
</details>

<details><summary>2. PUT vs. PATCH, and idempotency. Is POST idempotent?</summary>

PUT replaces the whole resource. PATCH partially updates it. PUT, GET, and DELETE are idempotent. POST is not, since repeating it can create duplicates.
</details>

<details><summary>3. Common status codes.</summary>

**200** OK, **201** Created, **204** No Content, **400** Bad Request, **401** Unauthorized (not authenticated), **403** Forbidden (not allowed), **404** Not Found, **409** Conflict, **500** Internal Server Error.
</details>

<details><summary>4. Path param vs. query param vs. request body.</summary>

Path param identifies a resource (`/users/42`). Query param filters, sorts, or paginates (`?page=2&sort=name`). Request body carries the payload for create or update (POST/PUT/PATCH).
</details>

<details><summary>5. How do you secure a REST API?</summary>

Use HTTPS plus authentication/authorization: JWT, OAuth2, API keys, or Basic Auth. Also add input validation, rate limiting, CORS rules, and proper role checks (Spring Security).
</details>

<details><summary>6. How do you validate request payloads in Spring Boot?</summary>

Annotate DTO fields with Bean Validation (`@NotNull`, `@Email`, `@Size`) and use `@Valid` on the `@RequestBody` parameter. Handle `MethodArgumentNotValidException` in a `@ControllerAdvice`.
</details>

<details><summary>7. How do you test APIs with REST Assured?</summary>

```java
// GET
given().baseUri("https://api.example.com")
.when().get("/users/1")
.then().statusCode(200).body("id", equalTo(1));

// POST
given().contentType(ContentType.JSON).body("{\"name\":\"Ann\"}")
.when().post("/users")
.then().statusCode(201).body("name", equalTo("Ann"));
```
</details>

<details><summary>8. How do you validate JSON schema and response bodies?</summary>

Use REST Assured's `JsonSchemaValidator.matchesJsonSchemaInClasspath("schema.json")` for structure, and Hamcrest matchers or JsonPath for field values.
</details>

<details><summary>9. How do you chain API calls?</summary>

Extract values from the first response and reuse them:
```java
String token = given().body(creds).post("/login").then().extract().path("token");
given().header("Authorization", "Bearer " + token).get("/profile").then().statusCode(200);
```
</details>

<details><summary>10. Postman vs. REST Assured.</summary>

Postman is good for manual and exploratory testing, quick collections, and sharing. REST Assured is code-based, so it integrates with Java frameworks and CI, supports complex logic, and is version-controlled with the test suite.
</details>

<details><summary>11. How do you test negative scenarios, rate limiting, and pagination?</summary>

Send invalid, missing, or malformed data and expect 4xx. Test auth failures (401/403). For rate limiting, fire requests rapidly and expect 429. For pagination, verify page size, total count, and next/previous links, plus boundary pages.
</details>

<details><summary>12. What is API versioning, and what are the ways to do it?</summary>

It lets you evolve an API without breaking clients. Methods: URI (`/v1/users`), query param (`?version=1`), custom header, or content negotiation (`Accept: application/vnd.app.v1+json`).
</details>

<details><summary>13. How would you mock external services?</summary>

Use WireMock to stub HTTP services, `MockMvc` to test Spring controllers without a server, and Mockito to mock Java dependencies.
</details>

<details><summary>14. What is contract testing (Pact)?</summary>

It verifies that a consumer and a provider agree on the API contract (requests and responses) independently. It catches breaking changes early without full end-to-end environments, which is useful in microservices.
</details>

## 7. SQL & Databases

<details><summary>1. Types of joins.</summary>

```sql
SELECT * FROM a INNER JOIN b ON a.id = b.a_id;      -- only matching rows
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id;       -- all of A, matches from B
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.a_id; -- all rows from both
```
(`FULL OUTER JOIN` isn't supported in MySQL; emulate it with `LEFT JOIN UNION RIGHT JOIN`.)
</details>

<details><summary>2. WHERE vs. HAVING; GROUP BY with aggregates.</summary>

`WHERE` filters rows before grouping. `HAVING` filters groups after aggregation.
```sql
SELECT dept, COUNT(*) FROM emp WHERE active = 1 GROUP BY dept HAVING COUNT(*) > 5;
```
</details>

<details><summary>3. DELETE vs. TRUNCATE vs. DROP.</summary>

`DELETE` removes selected rows (DML, can use WHERE, can roll back). `TRUNCATE` removes all rows quickly and resets identity (DDL, can't use WHERE). `DROP` removes the entire table structure.
</details>

<details><summary>4. Primary key, foreign key, unique key, composite key.</summary>

**Primary:** uniquely identifies a row (no NULLs, one per table). **Foreign:** references another table's key. **Unique:** values must be unique (allows NULL, can have many). **Composite:** a key made of multiple columns.
</details>

<details><summary>5. What are indexes? When do they help and hurt?</summary>

Indexes are data structures (usually B-trees) that speed up lookups, joins, and sorting. They help on frequently searched/joined columns. They hurt on write-heavy tables (slower inserts/updates), tiny tables, and low-cardinality columns, and they use extra storage.
</details>

<details><summary>6. Normalization: 1NF, 2NF, 3NF. When do you denormalize?</summary>

**1NF:** atomic values, no repeating groups. **2NF:** 1NF plus no partial dependency on part of a composite key. **3NF:** 2NF plus no transitive dependencies. Denormalize for read-heavy workloads and reporting where joins are too costly.
</details>

<details><summary>7. Subquery vs. join. What is a correlated subquery?</summary>

A join combines tables side by side. A subquery is a query nested inside another, and joins are often faster. A correlated subquery references the outer query's columns and runs once per outer row.
</details>

<details><summary>8. Query for second-highest salary.</summary>

```sql
SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp);
-- or
SELECT DISTINCT salary FROM emp ORDER BY salary DESC LIMIT 1 OFFSET 1;
```
</details>

<details><summary>9. Find duplicates and delete them, keeping one.</summary>

```sql
-- Find
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;

-- Delete, keeping the lowest id
DELETE FROM users WHERE id NOT IN (
  SELECT MIN(id) FROM users GROUP BY email
);
```
(In MySQL, wrap the subquery in a derived table. Or use `ROW_NUMBER()` in a CTE.)
</details>

<details><summary>10. ACID properties and transaction isolation levels.</summary>

**Atomicity** (all or nothing), **Consistency** (valid state to valid state), **Isolation** (concurrent transactions don't interfere), **Durability** (committed data persists). Isolation levels: Read Uncommitted, Read Committed, Repeatable Read, Serializable. Higher levels prevent more anomalies (dirty, non-repeatable, phantom reads) at a performance cost.
</details>

<details><summary>11. UNION vs. UNION ALL.</summary>

`UNION` combines results and removes duplicates. `UNION ALL` keeps duplicates and is faster.
</details>

<details><summary>12. View, stored procedure, trigger.</summary>

A **view** is a saved query acting as a virtual table. A **stored procedure** is precompiled SQL logic you call by name. A **trigger** runs automatically on INSERT/UPDATE/DELETE events.
</details>

<details><summary>13. How do you connect to a database from Java? Preventing SQL injection?</summary>

Use JDBC: `DriverManager.getConnection(url, user, pass)`. Use `PreparedStatement` with `?` placeholders so user input is bound as data, never concatenated into SQL.
```java
PreparedStatement ps = con.prepareStatement("SELECT * FROM users WHERE id = ?");
ps.setInt(1, id);
ResultSet rs = ps.executeQuery();
```
</details>

<details><summary>14. How do you use DB validation in automation tests?</summary>

After a UI or API action, query the DB (JDBC or Spring JdbcTemplate) and assert the stored data matches expectations. Also use it to seed test data and clean up afterward.
</details>

## 8. Git & Maven/Gradle

<details><summary>1. git merge vs. git rebase.</summary>

`merge` combines branches with a merge commit and preserves history. `rebase` replays your commits on top of another branch for a linear history. Don't rebase shared/public branches.
</details>

<details><summary>2. git fetch vs. git pull; git reset vs. git revert.</summary>

`fetch` downloads remote changes without merging. `pull` is `fetch` + `merge`. `reset` moves the branch pointer and rewrites history (avoid on shared branches). `revert` creates a new commit that undoes a previous one (safe for shared branches).
</details>

<details><summary>3. How do you resolve merge conflicts?</summary>

Open the conflicted files, choose or combine the changes between the `<<<<<<<` / `=======` / `>>>>>>>` markers, then `git add` the files and commit (or `git rebase --continue`).
</details>

<details><summary>4. What's your branching strategy?</summary>

**Git Flow:** `main`, `develop`, feature, release, and hotfix branches. **Trunk-based:** short-lived branches merged to `main` frequently, supported by CI and feature flags. Pick based on release cadence and team size.
</details>

<details><summary>5. What is git stash, cherry-pick, and .gitignore?</summary>

`git stash` temporarily shelves uncommitted changes. `cherry-pick` applies a specific commit to the current branch. `.gitignore` lists files Git should not track (e.g. `target/`, `.idea/`).
</details>

<details><summary>6. Maven lifecycle phases.</summary>

`clean` removes build output. `compile` compiles source. `test` runs unit tests. `package` builds the JAR/WAR. `install` copies the artifact to the local repo. `deploy` publishes to a remote repo.
</details>

<details><summary>7. What is pom.xml? Dependencies, scopes, dependencyManagement.</summary>

`pom.xml` is Maven's project config: coordinates, dependencies, plugins, and properties. Scopes include `compile` (default), `test`, `provided`, and `runtime`. `dependencyManagement` centralizes versions without actually adding the dependencies.
</details>

<details><summary>8. How do you resolve dependency conflicts in Maven?</summary>

Inspect with `mvn dependency:tree`. Fix with `<exclusions>`, pin versions in `dependencyManagement`, or declare the desired version directly (nearest-wins rule).
</details>

<details><summary>9. What is Surefire? How do you run a specific TestNG suite or group?</summary>

Surefire is the Maven plugin that runs tests during the `test` phase. Configure `<suiteXmlFiles>` or pass parameters:
```bash
mvn test -DsuiteXmlFile=testng-smoke.xml
mvn test -Dgroups=smoke
```
</details>

<details><summary>10. Maven vs. Gradle.</summary>

Maven uses declarative XML with a fixed lifecycle, and is convention-driven and widely standard. Gradle uses a Groovy/Kotlin DSL, is more flexible, and is faster thanks to incremental builds and caching. Choose Maven for simplicity and consistency, Gradle for large or customized builds.
</details>

<details><summary>11. What are Maven profiles?</summary>

Profiles let you customize the build per environment (dependencies, properties, plugins). Activate with `mvn test -Pqa`.
</details>

## 9. Scenario & Behavioral Questions

<details><summary>1. A test passes locally but fails in CI. How do you debug it?</summary>

Check CI logs, screenshots, and videos. Compare environments (browser/driver versions, headless vs. headed, screen resolution, timezone, test data). Look for timing issues (add proper waits) and shared-state or parallelism problems. Reproduce locally using the same headless/Docker setup.
</details>

<details><summary>2. Your suite has 30% flaky tests. What's your plan?</summary>

Measure and categorize the flaky tests by root cause (waits, data, environment, order dependency). Quarantine them so they don't block the pipeline. Fix the root causes (explicit waits, isolated data, stable locators), then reinstate them. Use retries only as a temporary measure.
</details>

<details><summary>3. How would you cut regression time from 4 hours to under 1 hour?</summary>

Run in parallel (threads, Grid, containers), move checks from UI to API level, remove redundant tests, use API calls for setup and login, run headless, and split the suite into tiers (smoke on every commit, full nightly).
</details>

<details><summary>4. The UI changes frequently and locators keep breaking. How do you make the framework resilient?</summary>

Use POM so fixes live in one place. Ask developers to add stable test attributes (`data-testid`). Prefer id/CSS over long XPaths. Centralize locators, and add self-healing or fallback locator strategies where useful.
</details>

<details><summary>5. How would you automate login without repeating it in every test?</summary>

Log in once via the API and inject the session token or cookie into the browser, or reuse a saved authenticated session/storage state. Perform the UI login in one dedicated test only.
</details>

<details><summary>6. Describe a hard bug your automation caught, or a disagreement with a developer.</summary>

Use the STAR format (Situation, Task, Action, Result). Be specific about the bug and its impact, show you gathered evidence (logs, steps, screenshots), stayed collaborative, and describe the outcome and what you learned.
</details>

<details><summary>7. How do you decide between API tests and UI tests?</summary>

Test business logic, data validation, and edge cases at the API level (faster and more stable). Use UI tests for critical end-to-end user journeys and UI-specific behavior. Follow the test pyramid: many API/unit tests, fewer UI tests.
</details>

## 10. Quick Coding Exercises

<details><summary>Reverse a string; check for a palindrome; find duplicate characters</summary>

```java
String rev = new StringBuilder(s).reverse().toString();
boolean isPalindrome = s.equalsIgnoreCase(rev);

Set<Character> seen = new HashSet<>(), dups = new LinkedHashSet<>();
for (char c : s.toCharArray()) if (!seen.add(c)) dups.add(c);
```
</details>

<details><summary>Count word frequency using a HashMap</summary>

```java
Map<String, Integer> freq = new HashMap<>();
for (String w : text.toLowerCase().split("\\s+")) {
    freq.merge(w, 1, Integer::sum);
}
```
</details>

<details><summary>Find the first non-repeating character</summary>

```java
Map<Character, Integer> count = new LinkedHashMap<>();
for (char c : s.toCharArray()) count.merge(c, 1, Integer::sum);
for (var e : count.entrySet()) if (e.getValue() == 1) return e.getKey();
```
</details>

<details><summary>Write a generic click utility with retry</summary>

```java
public static void clickWithRetry(WebDriver driver, By locator, int attempts) {
    for (int i = 0; i < attempts; i++) {
        try {
            new WebDriverWait(driver, Duration.ofSeconds(10))
                .until(ExpectedConditions.elementToBeClickable(locator)).click();
            return;
        } catch (StaleElementReferenceException | ElementClickInterceptedException e) {
            if (i == attempts - 1) throw e;
        }
    }
}
```
</details>

<details><summary>Write a REST Assured test that logs in, extracts a token, and calls a protected endpoint</summary>

```java
@Test
public void protectedEndpointTest() {
    String token = given().contentType(ContentType.JSON)
        .body("{\"username\":\"user\",\"password\":\"pass\"}")
        .when().post("/login")
        .then().statusCode(200).extract().path("token");

    given().header("Authorization", "Bearer " + token)
        .when().get("/profile")
        .then().statusCode(200).body("username", equalTo("user"));
}
```
</details>

<details><summary>Write a Singleton DriverManager using ThreadLocal</summary>

```java
public final class DriverManager {
    private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();

    private DriverManager() {}

    public static WebDriver getDriver() { return DRIVER.get(); }

    public static void setDriver(WebDriver driver) { DRIVER.set(driver); }

    public static void quitDriver() {
        if (DRIVER.get() != null) {
            DRIVER.get().quit();
            DRIVER.remove();
        }
    }
}
```
</details>

</details>

------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------

```
Sample Xpaths:
 //select[@id='groupSelect']/option[@value='data' and . = 'First value']
 //select[1]/option[1]

https://jqueryui.com/tooltip/
<a href="/" title="jQuery UI ToolTip">jQuery UI</a>
```

```
Browser b = new Browser( LocalBrowser.CHROME );
RemoteWebDriver driver = b.getWebDriver();

driver.get("https://www.w3schools.com/");
driver.manage().window().maximize(); //Maximize browser window
driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);

String xpathExpression = "//div[@style='overflow: auto; height: auto;']";
WebElement findElement = driver.findElement(By.xpath(xpathExpression));
System.out.println("Text : "+findElement.getText());

// Text : No results found, click tab to use entered text
avascriptExecutor jse = (JavascriptExecutor) driver;
String jsPath = "//div[@style='overflow: auto; height: auto;']/.";
String innerValue = (String) jse.executeScript("document.evaluate('arguments[0]', window.document, null, 9, null ).singleNodeValue;", jsPath);
System.out.println("Text : "+innerValue);

driver.close();
driver.quit();
```

https://github.com/Yash-777/SeleniumDriverAutomation/blob/master/src/com/github/web/automation/PageActions.java
```
public void quitDriver() {
  driver.close();
  driver.quit();
}

public PageActions( RemoteWebDriver driver, boolean takeElementScreenShot, LocalBrowser browserName ) {
  this.driver = driver;
  jse = (JavascriptExecutor) driver;
  takeScreenShot = takeElementScreenShot;
  this.browserName = browserName;
  
  // driver.manage().timeouts().implicitlyWait(0, TimeUnit.SECONDS);
  driver.manage().timeouts().pageLoadTimeout(3, TimeUnit.MINUTES);
  driver.manage().timeouts().setScriptTimeout(1, TimeUnit.MINUTES);
  
  Integer ELEMENT_WAIT_TIME_SEC = 10;
  explicitWait = new WebDriverWait(driver, ELEMENT_WAIT_TIME_SEC);
  
  fluentWait = new FluentWait<WebDriver>(driver)
    .pollingEvery(5, TimeUnit.SECONDS)
    .withTimeout(30, TimeUnit.SECONDS)
    .ignoring( NoSuchElementException.class ) // We need to ignore this exception.
    .ignoring(TimeoutException.class);
    //.ignoring( StaleElementReferenceException.class );

- CheckBox, RadioButton, Button.
public boolean clickOnElement(String locator, ByType locatorType) {
  boolean isElementClicked = false;
  
  isElementClicked = webElementClick(locator, locatorType);
  if (!isElementClicked) { // Actions
  	isElementClicked = actionsClick(locator, locatorType);
  }
  if (!isElementClicked) { // JavaScript
  	System.out.println("Javascript XPath Click.");
  	isElementClicked = clickUsingJavaScript(locator);
  }
  return isElementClicked;
}

public boolean webElementClick( String locator, ByType locatorType ) {
  By findBy = findBy(locator, locatorType);
  try {
    WebElement element = explicitWait.until(ExpectedConditions.elementToBeClickable( findBy ));
    if( element != null ) {
      if ( takeScreenShot ) {
        drawBorder(locator, locatorType, "Blue");
        takeElementScreenshot(element);
      }
      element.click();
      return true;
    }
  } catch (ElementNotVisibleException e) {
    WebElement webElement = getWebElement(locator, locatorType);
    jse.executeScript("arguments[0].click()", webElement);
    return true;
  }
  return false;
}
```

https://github.com/Yash-777/SeleniumDriverAutomation/blob/master/src/com/github/web/automation/Keyboard_Mouse_Actions.java
```
public boolean slider( String locator, ByType locatorType, int xOffset, int yOffset ) {
  By findBy = findBy(locator, locatorType);
  WebElement sliderElement = explicitWait.until(ExpectedConditions.elementToBeClickable( findBy ));
  Actions moveSlider = new Actions(driver);
  Action action6 = moveSlider.dragAndDropBy(sliderElement, xOffset, yOffset).build();
  action6.perform();
```

https://github.com/Yash-777/SeleniumDriverAutomation/blob/master/src/com/github/web/automation/ScreenShot.java
```
public class ScreenShot extends Javascript_Actions {
  
  public LocalBrowser browserName;
  public File captureScreenAsFile() {
    return ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
  }
  public String getFileName() {
    Long startTime = System.currentTimeMillis();
    String newFileName = System.getProperty("user.dir")+"/images/"+browserName+"_"+getSessionID()+"_"+startTime.toString()+".png";
    return newFileName;
  }
  public File takeElementScreenshot(WebElement element) {
    File screen = null, tempScreen = null;
    
    try {
      try {
        
      //Point windowPosition = driver.manage().window().getPosition();
      Point viewPoint = ((Locatable) element).getCoordinates().inViewPort();
      System.out.format("Window View Location : [%d - %d] \n",
          viewPoint.x, viewPoint.y);
      
      Point elementLocation = element.getLocation();
      System.out.format("Element Location : [%d - %d] \n",
          elementLocation.x, elementLocation.y);
      
      switch ( browserName ) {
      
      case CHROME:
        if( viewPoint.y != elementLocation.y ) {
          jse.executeScript("arguments[0].scrollIntoView(true);", element);
        }
        tempScreen = captureScreenAsFile();
        break;
        
      default:
        WrapsDriver wrapsDriver = (WrapsDriver) element;
        tempScreen = ((TakesScreenshot) wrapsDriver.getWrappedDriver()).getScreenshotAs(OutputType.FILE);
        Rectangle rectangle = new Rectangle(element.getSize().width, element.getSize().height);
        
        BufferedImage bufferedImage = ImageIO.read(tempScreen);
        
        BufferedImage cropImage = bufferedImage.getSubimage(
            elementLocation.x, elementLocation.y, rectangle.width, rectangle.height);
        ImageIO.write(cropImage, "png", tempScreen);
        break;
        
      }
      
      } catch (WebDriverException e) {
        // Exception in thread "main" org.openqa.selenium.WebDriverException: unknown error: cannot focus element
        System.err.println("Screenshot Exception : "+e.getMessage());
        if ( e.getMessage().contains("cannot focus element") ) {
          try {
            tempScreen = captureScreenAsFile();
          } catch ( WebDriverException e2 ) { // stale element reference: element is not attached to the page document
            System.err.println("Screenshot Exception : "+e2.getMessage());
            if ( e2.getMessage().contains("element is not attached to the page document") ) {
              tempScreen = captureScreenAsFile();
            }
          }
        }
      }
      screen = new File( getFileName() );
      FileUtils.copyFile(tempScreen, screen);
```

------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------


<details><summary>Chatgpt: Senior Software Engineer – Interview Questions & Short Answers</summary>

## 1. Core Java

### Java fundamentals

<details>
<summary>1. What are the main features of Java?</summary>

Java is an object-oriented, platform-independent, strongly typed programming language. Its key features include:

- Platform independence (Write Once, Run Anywhere).
- Object-oriented programming.
- Automatic memory management (Garbage Collection).
- Multithreading.
- Robust exception handling.
- Security.
- Rich standard library and ecosystem.

</details>

<details>
<summary>2. Explain JDK, JRE, and JVM.</summary>

- **JVM:** Executes Java bytecode and manages memory, threads, and garbage collection.
- **JRE:** Provides the JVM and runtime libraries required to run Java applications.
- **JDK:** Includes the JRE/runtime components and development tools such as `javac`.

</details>

<details>
<summary>3. How does Java achieve platform independence?</summary>

Java source code is compiled into platform-independent bytecode (`.class`). The JVM on each operating system executes that bytecode, making Java platform-independent.

</details>

<details>
<summary>4. Primitive vs reference data types?</summary>

- **Primitive:** Stores the actual value, e.g., `int`, `char`, `boolean`, `double`.
- **Reference:** Stores a reference to an object, e.g., `String`, arrays, and custom classes.

Primitive types have fixed language-defined sizes, while reference variables refer to objects whose memory requirements vary.

</details>

<details>
<summary>5. Explain pass-by-value in Java.</summary>

Java is always pass-by-value.

- For primitives, a copy of the value is passed.
- For objects, a copy of the reference value is passed.

Therefore, modifying an object's state through the copied reference is visible to the caller, but reassigning the reference does not change the caller's reference.

</details>

<details>
<summary>6. Difference between == and equals()?</summary>

- `==` compares primitive values or object references.
- `equals()` compares logical object equality when the class overrides it.

For example, two different String objects containing `"Java"` may have different references but are equal using `equals()`.

</details>

<details>
<summary>7. String vs StringBuilder vs StringBuffer?</summary>

- **String:** Immutable; modifications create new objects.
- **StringBuilder:** Mutable and not synchronized; generally faster for single-threaded string modifications.
- **StringBuffer:** Mutable and synchronized; suitable when synchronized access is required.

</details>

<details>
<summary>8. What is the String Constant Pool?</summary>

The String Constant Pool (SCP) is a JVM-managed pool that stores canonical String instances.

String literals with the same content generally reuse the same pooled instance. `String.intern()` returns the canonical pooled reference.

</details>

<details>
<summary>9. What happens when we create a String using new?</summary>

`new String("Java")` creates a new String object on the heap, while the literal `"Java"` is resolved through the String Constant Pool.

The heap object and pooled object can have the same content but different references.

</details>

<details>
<summary>10. Compile-time vs runtime polymorphism?</summary>

- **Compile-time polymorphism:** Method overloading; the compiler determines which method to call.
- **Runtime polymorphism:** Method overriding; the actual object's type determines which overridden method executes.

</details>

### OOP concepts

<details>
<summary>11. Explain the four pillars of OOP.</summary>

1. **Encapsulation:** Bundling data and methods together and controlling access.
2. **Inheritance:** Reusing properties and behavior from another class.
3. **Polymorphism:** One interface or method name can have different implementations.
4. **Abstraction:** Hiding implementation details and exposing essential functionality.

</details>

<details>
<summary>12. Abstraction vs encapsulation?</summary>

- **Abstraction:** Hides implementation complexity and exposes required functionality.
- **Encapsulation:** Protects internal data by controlling access through methods.

Abstraction focuses on what an object does; encapsulation focuses on how its data is protected.

</details>

<details>
<summary>13. Method overloading vs method overriding?</summary>

- **Overloading:** Same method name with different parameter lists, usually in the same class.
- **Overriding:** A subclass provides its own implementation of an inherited method with a compatible signature.

Overloading is compile-time polymorphism; overriding enables runtime polymorphism.

</details>

<details>
<summary>14. Abstract class vs interface?</summary>

| Abstract class                         | Interface                                              |
| -------------------------------------- | ------------------------------------------------------ |
| Can have constructors                  | Cannot have constructors                               |
| Can have instance variables            | Fields are implicitly public, static, final            |
| Supports abstract and concrete methods | Supports abstract, default, static and private methods |
| A class can extend one class           | A class can implement multiple interfaces              |

Use an abstract class for shared state and implementation; use an interface to define a contract.

</details>

<details>
<summary>15. Can an interface have default and static methods?</summary>

Yes. Since Java 8, interfaces support default and static methods.

- Default methods provide inherited implementations.
- Static methods belong to the interface and are called using its name.

Java 9 also introduced private interface methods.

</details>

<details>
<summary>16. Can we override a static method?</summary>

No. Static methods belong to the class, not an instance. A subclass can define a static method with the same signature, which is called method hiding, not overriding.

</details>

<details>
<summary>17. What is constructor chaining?</summary>

Constructor chaining means calling one constructor from another.

- `this()` calls another constructor in the same class.
- `super()` calls a constructor of the parent class.

The constructor invocation must be the first statement, subject to Java version-specific constructor rules.

</details>

<details>
<summary>18. Composition vs inheritance?</summary>

- **Inheritance:** Represents an IS-A relationship.
- **Composition:** Represents a HAS-A relationship where one object contains or uses another object.

Composition generally provides looser coupling and greater flexibility.

</details>

<details>
<summary>19. IS-A vs HAS-A relationship?</summary>

- **IS-A:** Inheritance. Example: `Dog extends Animal`.
- **HAS-A:** Composition or association. Example: `Car` has an `Engine`.

</details>

<details>
<summary>20. Explain SOLID principles.</summary>

- **S – Single Responsibility:** A class should have one reason to change.
- **O – Open/Closed:** Open for extension, closed for modification.
- **L – Liskov Substitution:** Subtypes should be substitutable for their base types.
- **I – Interface Segregation:** Prefer small, specific interfaces.
- **D – Dependency Inversion:** Depend on abstractions, not concrete implementations.

</details>

### Collections

<details>
<summary>21. Explain Java Collections Framework.</summary>

The Java Collections Framework provides interfaces and implementations to store and manipulate groups of objects.

Main interfaces:

- List: Ordered, allows duplicates.
- Set: Prevents duplicates.
- Queue: Processes elements based on ordering rules.
- Map: Stores key-value pairs; Map is not a subtype of Collection.

</details>

<details>
<summary>22. ArrayList vs LinkedList?</summary>

- **ArrayList:** Dynamic array; fast random access, typically O(1), but insertion/removal in the middle requires shifting elements.
- **LinkedList:** Doubly linked list; O(n) indexed access, but insertion/removal at a known node is O(1).

</details>

<details>
<summary>23. HashMap vs Hashtable vs ConcurrentHashMap?</summary>

- **HashMap:** Not thread-safe; allows one null key and multiple null values.
- **Hashtable:** Synchronized; does not allow null keys or values.
- **ConcurrentHashMap:** Thread-safe with finer-grained concurrency; does not allow null keys or values.

ConcurrentHashMap is generally preferred for concurrent access.

</details>

<details>
<summary>24. How does HashMap work internally?</summary>

HashMap uses an array of buckets.

1. Calculates the key's hash.
2. Determines the bucket index.
3. Stores the key-value entry in that bucket.
4. Handles collisions using linked nodes.
5. In Java 8+, sufficiently large collision chains can become red-black trees under specified capacity and threshold conditions.

Average lookup complexity is O(1), assuming good hash distribution.

</details>

<details>
<summary>25. What happens when two keys have the same hashcode?</summary>

A hash collision occurs. HashMap stores both entries in the same bucket and uses `equals()` to distinguish their keys.

Different keys can have the same hashcode.

</details>

<details>
<summary>26. Why override equals() and hashCode() together?</summary>

Because equal objects must have equal hashcodes.

Hash-based collections use `hashCode()` to locate buckets and `equals()` to identify matching keys. Violating this contract can cause incorrect lookup behavior.

</details>

<details>
<summary>27. HashSet vs TreeSet vs LinkedHashSet?</summary>

- **HashSet:** No guaranteed iteration order; average O(1) operations.
- **LinkedHashSet:** Maintains insertion order.
- **TreeSet:** Maintains sorted order; typically O(log n) operations.

</details>

<details>
<summary>28. Comparable vs Comparator?</summary>

- **Comparable:** Defines natural ordering inside the class using `compareTo()`.
- **Comparator:** Defines external/custom ordering using `compare()`.

Comparator is useful for multiple sorting strategies.

</details>

<details>
<summary>29. Fail-fast vs fail-safe iterators?</summary>

- **Fail-fast:** Detects structural modification during iteration and may throw `ConcurrentModificationException`, e.g., ArrayList iterator.
- **Weakly consistent or snapshot-based:** Concurrent collections may allow iteration without throwing this exception.

"Fail-safe" is an informal term, not an official Java iterator category.

</details>

<details>
<summary>30. How does ConcurrentHashMap achieve thread safety?</summary>

In Java 8+, ConcurrentHashMap uses CAS operations and synchronized locking on individual bins when needed instead of locking the entire map.

This allows multiple threads to access different parts concurrently.

</details>

### Java 8+ features

<details>
<summary>31. What is a functional interface?</summary>

An interface containing exactly one abstract method is called a functional interface. It can contain default and static methods.

Example: `Runnable`, `Callable`, and `Predicate`.

`@FunctionalInterface` optionally enforces this rule at compile time.

</details>

<details>
<summary>32. What are lambda expressions?</summary>

Lambda expressions provide a concise way to implement functional interfaces.

Example:

```java
(a, b) -> a + b
```

They reduce boilerplate code and are commonly used with streams and collections.

</details>

<details>
<summary>33. Explain Stream API.</summary>

Stream API processes collections of data using functional-style operations.

Common operations:

- Intermediate: `filter()`, `map()`, `sorted()`.
- Terminal: `collect()`, `forEach()`, `reduce()`, `count()`.

Streams do not store data; they process elements from a source.

</details>

<details>
<summary>34. map() vs flatMap()?</summary>

- `map()` transforms each element into one result.
- `flatMap()` transforms each element into a stream and flattens the resulting streams into one stream.

Example: Converting a list of lists into a single list.

</details>

<details>
<summary>35. filter() vs peek()?</summary>

- `filter()` selects elements that satisfy a condition.
- `peek()` performs an intermediate side-effect operation, commonly for debugging.

`peek()` should not be used for essential business logic.

</details>

<details>
<summary>36. findFirst() vs findAny()?</summary>

- `findFirst()` returns the first element according to encounter order, if present.
- `findAny()` returns any element and may be more flexible in parallel streams.

Both return `Optional`.

</details>

<details>
<summary>37. orElse() vs orElseGet()?</summary>

- `orElse(value)` evaluates its argument eagerly, even when a value is present.
- `orElseGet(supplier)` evaluates the supplier only when the Optional is empty.

Use `orElseGet()` when fallback creation is expensive.

</details>

<details>
<summary>38. How does Collectors.groupingBy() work?</summary>

`groupingBy()` groups stream elements based on a classifier function and returns a Map.

Example:

```java
Map<String, List<Employee>> result =
    employees.stream()
        .collect(Collectors.groupingBy(Employee::getDepartment));
```

</details>

<details>
<summary>39. What is Optional? Why use it?</summary>

Optional is a container that may or may not contain a non-null value.

It helps represent potentially missing return values and encourages explicit handling using methods such as `orElse()`, `orElseGet()`, and `ifPresent()`.

</details>

<details>
<summary>40. What are method references?</summary>

Method references are shorthand for lambdas that call an existing method.

Examples:

```java
System.out::println
String::toUpperCase
Employee::getName
```

</details>

<details>
<summary>41. Sequential vs parallel streams?</summary>

- **Sequential:** Processes elements in one execution flow.
- **Parallel:** Splits work across multiple threads, commonly using the ForkJoinPool common pool.

Parallel streams can improve performance for suitable CPU-intensive tasks but may add overhead and create concurrency concerns.

</details>

<details>
<summary>42. How do you handle duplicate elements in a stream?</summary>

Use `distinct()` for removing duplicates based on `equals()` and `hashCode()`.

```java
List<Integer> result = numbers.stream()
    .distinct()
    .toList();
```

</details>

<details>
<summary>43. How do you find the second-highest salary using Stream API?</summary>

```java
Optional<Integer> secondHighest =
    employees.stream()
        .map(Employee::getSalary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst();
```

`distinct()` ensures the second-highest distinct salary is returned.

</details>

### Exception handling

<details>
<summary>44. Checked vs unchecked exceptions?</summary>

- **Checked:** Checked at compile time; must be caught or declared. Example: IOException.
- **Unchecked:** Runtime exceptions; not required to be caught or declared. Example: NullPointerException and IllegalArgumentException.

</details>

<details>
<summary>45. throw vs throws?</summary>

- `throw`: Explicitly throws an exception from a method or block.
- `throws`: Declares exceptions that a method may propagate to its caller.

</details>

<details>
<summary>46. final vs finally vs finalize()?</summary>

- `final`: Restricts reassignment, overriding, or inheritance depending on usage.
- `finally`: Block used for cleanup after try/catch execution.
- `finalize()`: Deprecated and unreliable object-finalization mechanism; should not be used.

</details>

<details>
<summary>47. Can we have multiple catch blocks?</summary>

Yes. A try block can have multiple catch blocks to handle different exceptions.

More specific exception types must appear before their parent exception types.

</details>

<details>
<summary>48. What happens when an exception occurs in a finally block?</summary>

An exception thrown from finally can replace an exception already propagating from try or catch.

This may hide the original exception. Try-with-resources is preferred for managing closeable resources.

</details>

<details>
<summary>49. How do you create custom exceptions?</summary>

Extend `Exception` for a checked exception or `RuntimeException` for an unchecked exception.

```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}
```

</details>

<details>
<summary>50. How does exception propagation work?</summary>

When a method throws an exception and does not handle it, the exception travels up the call stack to its caller until a matching handler is found. If no handler exists, the thread terminates with an uncaught exception.

</details>

## 2. Multithreading and Concurrency

<details>
<summary>1. What is a thread?</summary>

A thread is the smallest unit of execution within a process. Multiple threads can execute concurrently and share the process's memory.

</details>

<details>
<summary>2. Process vs thread?</summary>

- **Process:** Independent executing program with its own memory space.
- **Thread:** Execution unit inside a process that shares the process's memory and resources.

</details>

<details>
<summary>3. Thread class vs Runnable interface?</summary>

- Extending `Thread` creates a thread by subclassing Thread.
- Implementing `Runnable` separates the task from the thread and allows the class to extend another class.

Runnable is generally preferred.

</details>

<details>
<summary>4. Runnable vs Callable?</summary>

- `Runnable`: Has `run()`, returns no result and cannot declare checked exceptions.
- `Callable`: Has `call()`, returns a result and can throw checked exceptions.

Callable is commonly used with ExecutorService and Future.

</details>

<details>
<summary>5. What is ExecutorService?</summary>

ExecutorService manages thread execution using thread pools. It provides methods such as `execute()`, `submit()`, and `shutdown()`.

It avoids manually creating a new thread for every task.

</details>

<details>
<summary>6. submit() vs execute()?</summary>

- `execute()`: Accepts Runnable and returns no result.
- `submit()`: Accepts Runnable or Callable and returns a Future.

Exceptions from submitted tasks can be retrieved through Future.

</details>

<details>
<summary>7. What is synchronization?</summary>

Synchronization controls concurrent access to shared resources to prevent race conditions and provide memory visibility guarantees.

</details>

<details>
<summary>8. Synchronized method vs synchronized block?</summary>

- Synchronized method locks the method's associated monitor.
- Synchronized block locks a specific object for a limited section of code.

A synchronized block offers finer control over the locking scope.

</details>

<details>
<summary>9. What is volatile?</summary>

`volatile` ensures visibility of updates to a variable across threads and establishes relevant memory-ordering guarantees.

It does not make compound operations such as `count++` atomic.

</details>

<details>
<summary>10. wait() vs notify() vs notifyAll()?</summary>

- `wait()`: Releases the object's monitor and waits.
- `notify()`: Wakes one waiting thread.
- `notifyAll()`: Wakes all threads waiting on that object's monitor.

They must be called while owning the object's monitor.

</details>

<details>
<summary>11. What is deadlock? How do you prevent it?</summary>

Deadlock occurs when threads wait indefinitely for locks held by one another.

Prevention techniques include consistent lock ordering, avoiding unnecessary nested locks, and using timed locking where appropriate.

</details>

<details>
<summary>12. What is ThreadLocal?</summary>

ThreadLocal provides a separate variable copy for each thread.

It is useful for thread-specific context, but in thread pools it should be cleaned up using `remove()` to avoid retaining stale values.

</details>

<details>
<summary>13. What is CompletableFuture?</summary>

CompletableFuture supports asynchronous and non-blocking task composition.

Methods such as `thenApply()`, `thenCompose()`, `thenCombine()`, and `exceptionally()` help build asynchronous workflows.

</details>

<details>
<summary>14. What is a race condition?</summary>

A race condition occurs when multiple threads access shared data concurrently and the result depends on the timing or order of execution.

Use synchronization, locks, atomic variables, or thread-safe data structures to prevent it.

</details>

<details>
<summary>15. How does ConcurrentHashMap work internally?</summary>

Java 8+ ConcurrentHashMap uses CAS and synchronized locking at individual bin level when necessary. It supports concurrent reads and updates without locking the entire map.

</details>

## 3. Java Coding Questions

### String and Array problems

<details>
<summary>1. Reverse a String without built-in reverse methods.</summary>

```java
String input = "Java";
StringBuilder result = new StringBuilder();

for (int i = input.length() - 1; i >= 0; i--) {
    result.append(input.charAt(i));
}

System.out.println(result);
```

</details>

<details>
<summary>2. Check whether a String is a palindrome.</summary>

```java
String input = "madam";

boolean palindrome = input.equals(
    new StringBuilder(input).reverse().toString()
);

System.out.println(palindrome);
```

</details>

<details>
<summary>3. Find duplicate characters in a String.</summary>

```java
String input = "programming";

Map<Character, Long> duplicates =
    input.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
            Function.identity(), Collectors.counting()));

duplicates.entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .forEach(System.out::println);
```

</details>

<details>
<summary>4. Find the first non-repeated character.</summary>

```java
String input = "swiss";

Character result = input.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result);
```

</details>

<details>
<summary>5. Count character occurrences using Stream API.</summary>

```java
String input = "banana";

Map<Character, Long> count = input.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(
        Function.identity(), Collectors.counting()));

System.out.println(count);
```

</details>

<details>
<summary>6. Find the second-highest number in an array.</summary>

```java
int[] numbers = {10, 20, 30, 30, 40};

Integer result = Arrays.stream(numbers)
    .boxed()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result);
```

</details>

<details>
<summary>7. Find duplicate numbers in a list.</summary>

```java
List<Integer> numbers =
    Arrays.asList(1, 2, 3, 2, 4, 1);

Set<Integer> seen = new HashSet<>();

Set<Integer> duplicates = numbers.stream()
    .filter(n -> !seen.add(n))
    .collect(Collectors.toSet());

System.out.println(duplicates);
```

</details>

<details>
<summary>8. Sort employees by salary.</summary>

```java
employees.stream()
    .sorted(Comparator.comparing(Employee::getSalary))
    .forEach(System.out::println);
```

For descending order, use `.reversed()`.

</details>

<details>
<summary>9. Find the highest-paid employee in each department.</summary>

```java
Map<String, Optional<Employee>> result =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.maxBy(
                Comparator.comparing(Employee::getSalary))));
```

</details>

<details>
<summary>10. Group employees by department.</summary>

```java
Map<String, List<Employee>> result =
    employees.stream()
        .collect(Collectors.groupingBy(Employee::getDepartment));
```

</details>

<details>
<summary>11. Find the second-highest employee salary.</summary>

```java
Integer salary = employees.stream()
    .map(Employee::getSalary)
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElse(null);
```

</details>

<details>
<summary>12. Remove duplicates from a list.</summary>

```java
List<Integer> unique = numbers.stream()
    .distinct()
    .toList();
```

</details>

<details>
<summary>13. Merge two lists and sort them.</summary>

```java
List<Integer> merged = Stream.concat(
        list1.stream(), list2.stream())
    .sorted()
    .toList();
```

</details>

<details>
<summary>14. Find missing numbers in an array.</summary>

```java
int[] numbers = {1, 2, 4, 6};
int max = 6;

Set<Integer> existing = Arrays.stream(numbers)
    .boxed()
    .collect(Collectors.toSet());

List<Integer> missing = IntStream.rangeClosed(1, max)
    .filter(n -> !existing.contains(n))
    .boxed()
    .toList();

System.out.println(missing);
```

</details>

<details>
<summary>15. Check whether two strings are anagrams.</summary>

```java
String a = "listen";
String b = "silent";

boolean result = a.chars().sorted().boxed().toList()
    .equals(b.chars().sorted().boxed().toList());

System.out.println(result);
```

This example is case-sensitive and considers spaces.

</details>

<details>
<summary>16. Generate Fibonacci series.</summary>

```java
int a = 0, b = 1;

for (int i = 0; i < 10; i++) {
    System.out.print(a + " ");
    int next = a + b;
    a = b;
    b = next;
}
```

</details>

<details>
<summary>17. Check whether a number is prime.</summary>

```java
int number = 17;

boolean prime = number >= 2;

for (int i = 2; prime && i <= number / i; i++) {
    if (number % i == 0) {
        prime = false;
    }
}

System.out.println(prime);
```

</details>

<details>
<summary>18. Find frequency of words in a sentence.</summary>

```java
String input = "java spring java boot";

Map<String, Long> frequency =
    Arrays.stream(input.split("\\s+"))
        .collect(Collectors.groupingBy(
            Function.identity(), Collectors.counting()));

System.out.println(frequency);
```

</details>

<details>
<summary>19. Implement a custom immutable class.</summary>

```java
public final class Employee {
    private final String name;
    private final List<String> skills;

    public Employee(String name, List<String> skills) {
        this.name = name;
        this.skills = List.copyOf(skills);
    }

    public String getName() {
        return name;
    }

    public List<String> getSkills() {
        return skills;
    }
}
```

Use a final class, private final fields, no setters, and defensive copies of mutable data.

</details>

<details>
<summary>20. Implement a thread-safe Singleton.</summary>

```java
public enum Singleton {
    INSTANCE;

    public void execute() {
        System.out.println("Executing");
    }
}
```

Enum Singleton provides thread safety and protects against ordinary serialization and reflection-based duplication.

</details>

## 4. Spring Framework and Spring Boot

### Spring fundamentals

<details>
<summary>1. What is the Spring Framework?</summary>

Spring is a Java application framework that provides dependency injection, transaction management, web development, security integration, and other enterprise application capabilities.

</details>

<details>
<summary>2. What is Inversion of Control (IoC)?</summary>

IoC means the responsibility of creating and managing objects is transferred from application classes to an external container, such as the Spring IoC container.

</details>

<details>
<summary>3. What is Dependency Injection (DI)?</summary>

DI is a technique where an object's dependencies are supplied externally rather than created inside the class.

Spring commonly performs DI through constructor, setter, or field injection. Constructor injection is generally preferred.

</details>

<details>
<summary>4. What is a Spring Bean?</summary>

A Spring Bean is an object created, configured, and managed by the Spring IoC container.

Beans can be registered using annotations such as `@Component` or through `@Bean` methods.

</details>

<details>
<summary>5. Explain the Spring Bean lifecycle.</summary>

Typical lifecycle:

1. Instantiate bean.
2. Inject dependencies.
3. Execute aware callbacks.
4. Execute BeanPostProcessor before initialization.
5. Run initialization callbacks such as `@PostConstruct`.
6. Execute BeanPostProcessor after initialization.
7. Bean is ready for use.
8. Execute destruction callbacks such as `@PreDestroy` when the context closes.

</details>

<details>
<summary>6. What are the different bean scopes?</summary>

- Singleton: One instance per Spring IoC container (default).
- Prototype: New instance each time requested.
- Request: One instance per HTTP request.
- Session: One instance per HTTP session.
- Application: One instance per ServletContext.
- WebSocket: One instance per WebSocket session.

</details>

<details>
<summary>7. @Component vs @Service vs @Repository?</summary>

All three register Spring-managed beans.

- `@Component`: General-purpose component.
- `@Service`: Represents the service/business logic layer.
- `@Repository`: Represents the persistence layer and supports persistence exception translation.

</details>

<details>
<summary>8. @Autowired vs constructor injection?</summary>

`@Autowired` is an annotation used for dependency injection. Constructor injection is a preferred injection approach because it supports mandatory dependencies, immutability, and easier unit testing.

A single constructor does not require `@Autowired` in modern Spring.

</details>

<details>
<summary>9. What is ApplicationContext?</summary>

ApplicationContext is Spring's central IoC container. It manages beans and provides services such as dependency injection, events, resource loading, and internationalization.

</details>

<details>
<summary>10. BeanFactory vs ApplicationContext?</summary>

- BeanFactory provides basic bean creation and dependency management.
- ApplicationContext extends BeanFactory with enterprise features such as events, internationalization, and automatic post-processor registration.

</details>

<details>
<summary>11. What is component scanning?</summary>

Component scanning automatically discovers classes annotated with `@Component`, `@Service`, `@Repository`, and `@Controller`, and registers them as Spring beans.

</details>

<details>
<summary>12. @Configuration vs @Bean?</summary>

- `@Configuration`: Marks a class containing Spring bean definitions.
- `@Bean`: Marks a method whose returned object should be registered as a Spring bean.

</details>

### Spring Boot

<details>
<summary>13. What is Spring Boot? Why use it?</summary>

Spring Boot simplifies Spring application development through auto-configuration, starter dependencies, embedded servers, and production-ready features.

It reduces boilerplate configuration.

</details>

<details>
<summary>14. Spring Framework vs Spring Boot?</summary>

Spring Framework provides the core application infrastructure. Spring Boot builds on Spring and simplifies configuration, dependency management, and application deployment.

</details>

<details>
<summary>15. What is auto-configuration?</summary>

Spring Boot automatically configures beans based on the classpath, existing beans, and application properties.

Auto-configuration can be customized or excluded when required.

</details>

<details>
<summary>16. What is @SpringBootApplication?</summary>

It combines three annotations:

- `@Configuration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

It is commonly placed on the main application class.

</details>

<details>
<summary>17. What are Spring Boot starters?</summary>

Starters are dependency descriptors that group commonly required libraries.

For example, `spring-boot-starter-web` provides dependencies for building web applications and REST APIs.

</details>

<details>
<summary>18. How does embedded Tomcat work?</summary>

Spring Boot can package an embedded servlet container such as Tomcat inside an executable JAR.

The application starts the server directly without requiring an externally installed application server.

</details>

<details>
<summary>19. application.properties vs application.yml?</summary>

Both configure Spring Boot applications.

- Properties uses key-value notation.
- YAML supports hierarchical and nested configuration.

The choice is mainly based on readability and team preference.

</details>

<details>
<summary>20. How do you maintain Dev, QA, and Production configurations?</summary>

Use Spring profiles such as `dev`, `qa`, and `prod`, with profile-specific configuration files.

Activate a profile through `spring.profiles.active` or deployment environment variables. Keep secrets in a secure secret manager rather than source control.

</details>

<details>
<summary>21. What is Spring Boot Actuator?</summary>

Actuator provides production monitoring and management endpoints, such as health, metrics, and application information.

Common endpoints include `/actuator/health` and `/actuator/metrics`.

</details>

<details>
<summary>22. How do you implement global exception handling?</summary>

Use `@RestControllerAdvice` with `@ExceptionHandler` methods to handle exceptions centrally and return consistent API error responses.

</details>

<details>
<summary>23. What is @ControllerAdvice?</summary>

`@ControllerAdvice` provides cross-cutting functionality across multiple controllers, commonly for global exception handling and binding customization.

</details>

<details>
<summary>24. @Controller vs @RestController?</summary>

- `@Controller`: Typically returns view names for MVC applications.
- `@RestController`: Combines `@Controller` and `@ResponseBody`, returning response data directly, commonly JSON.

</details>

<details>
<summary>25. @RequestParam vs @PathVariable vs @RequestBody?</summary>

- `@RequestParam`: Reads query parameters or form parameters.
- `@PathVariable`: Reads values from the URL path.
- `@RequestBody`: Maps the HTTP request body to a Java object.

</details>

### Spring Security

<details>
<summary>26. How does Spring Security work?</summary>

Spring Security processes HTTP requests through a security filter chain. It handles authentication, authorization, security context management, and other security concerns.

</details>

<details>
<summary>27. Authentication vs authorization?</summary>

- Authentication verifies who the user is.
- Authorization determines what the authenticated user is allowed to access.

</details>

<details>
<summary>28. Explain JWT authentication.</summary>

JWT consists of three parts: Header, Payload, and Signature.

The server validates the token's signature and relevant claims, such as expiration and issuer, before allowing access to protected resources.

</details>

<details>
<summary>29. How do you secure REST APIs?</summary>

Use HTTPS, authentication, authorization, input validation, secure token handling, appropriate CORS configuration, rate limiting, and safe error handling.

</details>

<details>
<summary>30. What is Security Filter Chain?</summary>

SecurityFilterChain defines the sequence of security filters applied to incoming HTTP requests. It handles operations such as authentication, authorization, CSRF, and exception translation.

</details>

<details>
<summary>31. How do you implement role-based authorization?</summary>

Define roles or authorities for users and apply authorization rules using request matchers or method-level annotations such as `@PreAuthorize`.

</details>

<details>
<summary>32. CORS vs CSRF?</summary>

- **CORS:** Controls which origins are allowed to access resources through browsers.
- **CSRF:** Protects against unauthorized actions performed using a victim's authenticated browser session.

They address different security concerns.

</details>

### Spring Data JPA / Hibernate

<details>
<summary>33. What is ORM?</summary>

Object Relational Mapping maps Java objects to relational database tables, allowing developers to work with objects instead of writing every SQL operation manually.

</details>

<details>
<summary>34. JPA vs Hibernate?</summary>

- **JPA:** Java specification defining ORM standards and APIs.
- **Hibernate:** An ORM framework and a popular implementation of JPA.

</details>

<details>
<summary>35. CrudRepository vs JpaRepository?</summary>

`CrudRepository` provides basic CRUD operations. `JpaRepository` extends repository capabilities with JPA-specific functionality, pagination, sorting, and batch-related operations.

</details>

<details>
<summary>36. Lazy loading vs eager loading?</summary>

- **Lazy:** Loads related data when accessed.
- **Eager:** Loads related data immediately according to the fetch strategy.

Lazy loading can reduce unnecessary queries, but must be managed carefully to avoid N+1 problems.

</details>

<details>
<summary>37. What is the N+1 query problem?</summary>

It occurs when one query loads parent records and additional queries are executed for each parent's related data.

Solutions include fetch joins, entity graphs, batch fetching, and suitable projections.

</details>

<details>
<summary>38. First-level cache vs second-level cache?</summary>

- **First-level cache:** Associated with the Hibernate Session / JPA persistence context; enabled by default.
- **Second-level cache:** Shared across sessions within a SessionFactory and requires configuration.

</details>

<details>
<summary>39. save() vs saveAndFlush()?</summary>

- `save()`: Persists or merges an entity; SQL may execute later during flush or transaction commit.
- `saveAndFlush()`: Saves the entity and immediately flushes pending changes to the database.

Flush does not necessarily mean transaction commit.

</details>

<details>
<summary>40. What is @Transactional?</summary>

`@Transactional` defines transaction boundaries around methods or classes.

Spring manages transaction begin, commit, and rollback according to transaction rules. By default, unchecked exceptions trigger rollback, while checked exceptions do not.

</details>

<details>
<summary>41. What are transaction propagation levels?</summary>

Propagation defines how a transactional method interacts with an existing transaction.

Common types:

- REQUIRED: Join existing or create new.
- REQUIRES_NEW: Always create a new transaction.
- SUPPORTS: Join if available; otherwise execute without one.
- MANDATORY: Require an existing transaction.
- NOT_SUPPORTED: Execute without a transaction.
- NEVER: Fail if a transaction exists.
- NESTED: Use a nested transaction where supported.

</details>

<details>
<summary>42. What is transaction isolation?</summary>

Isolation controls how concurrent transactions interact and which intermediate changes they can observe.

Common levels are READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, and SERIALIZABLE.

</details>

## 5. Selenium WebDriver with Java

### Selenium fundamentals

<details>
<summary>1. What is Selenium?</summary>

Selenium is an open-source suite of tools used to automate web browsers for functional and regression testing.

</details>

<details>
<summary>2. What are the components of Selenium?</summary>

- Selenium WebDriver: Browser automation.
- Selenium IDE: Record-and-playback tool.
- Selenium Grid: Distributed and parallel browser execution.

Selenium RC is a legacy component and is no longer part of modern Selenium usage.

</details>

<details>
<summary>3. Selenium 3 vs Selenium 4?</summary>

Selenium 4 introduced W3C WebDriver standard compliance, relative locators, improved Grid architecture, and features for interacting with browser DevTools.

</details>

<details>
<summary>4. What is WebDriver?</summary>

WebDriver is an API that allows automation programs to interact with browsers through browser-specific drivers or supported browser automation implementations.

</details>

<details>
<summary>5. What are the different locator strategies?</summary>

Selenium supports:

- ID
- Name
- Class name
- Tag name
- Link text
- Partial link text
- CSS selector
- XPath

</details>

<details>
<summary>6. findElement() vs findElements()?</summary>

- `findElement()`: Returns the first matching element; throws `NoSuchElementException` if none exists.
- `findElements()`: Returns a list of matching elements; returns an empty list if none exists.

</details>

<details>
<summary>7. XPath vs CSS Selector?</summary>

Both locate web elements.

- CSS selectors are often concise and readable.
- XPath supports parent and ancestor navigation and complex relationships.

Choose the most stable and maintainable locator.

</details>

<details>
<summary>8. Absolute XPath vs Relative XPath?</summary>

- Absolute XPath starts from the root HTML element and follows the complete hierarchy.
- Relative XPath starts from anywhere in the document using conditions.

Relative XPath is generally more maintainable.

</details>

<details>
<summary>9. How do you handle dynamic elements?</summary>

Use stable attributes, relative XPath, CSS selectors, and explicit waits. Avoid relying on dynamically generated IDs or fixed positions.

</details>

<details>
<summary>10. How do you handle dropdowns?</summary>

For HTML select elements, use Selenium's `Select` class.

For custom dropdowns, click the element and locate/select the required option.

</details>

<details>
<summary>11. How do you handle alerts?</summary>

Use `driver.switchTo().alert()`.

Methods include `accept()`, `dismiss()`, `getText()`, and `sendKeys()` for prompt alerts.

</details>

<details>
<summary>12. How do you handle multiple browser windows?</summary>

Use `getWindowHandle()` for the current window and `getWindowHandles()` for all windows. Switch using `driver.switchTo().window(handle)`.

</details>

<details>
<summary>13. How do you handle iframes?</summary>

Use `driver.switchTo().frame()` to enter an iframe and `driver.switchTo().defaultContent()` to return to the main page.

</details>

<details>
<summary>14. How do you perform mouse and keyboard actions?</summary>

Use Selenium's `Actions` class for mouse and keyboard interactions such as hover, right-click, drag-and-drop, and key combinations.

</details>

<details>
<summary>15. What is JavaScriptExecutor?</summary>

JavaScriptExecutor allows JavaScript execution inside the browser through Selenium.

It is useful for specific browser-side operations when standard WebDriver interactions are insufficient.

</details>

<details>
<summary>16. driver.get() vs driver.navigate().to()?</summary>

Both navigate to a URL. `navigate()` additionally provides browser navigation operations such as `back()`, `forward()`, and `refresh()`.

</details>

<details>
<summary>17. How do you take screenshots when a test fails?</summary>

Use `TakesScreenshot` and `getScreenshotAs(OutputType.FILE)`. Integrate screenshot capture with TestNG listeners or test framework failure hooks.

</details>

### Wait mechanisms

<details>
<summary>18. Implicit wait vs explicit wait vs fluent wait?</summary>

- **Implicit:** Global element-location wait configured on WebDriver.
- **Explicit:** Waits for a specific condition.
- **Fluent:** Explicit wait with configurable polling interval and ignored exceptions.

</details>

<details>
<summary>19. Thread.sleep() vs WebDriverWait?</summary>

- `Thread.sleep()` pauses execution for a fixed duration.
- `WebDriverWait` waits until a specific condition is satisfied or the timeout expires.

Explicit waits are generally preferred.

</details>

<details>
<summary>20. How do you handle StaleElementReferenceException?</summary>

The element reference is no longer attached to the current DOM.

Re-locate the element after the DOM changes and use an appropriate explicit wait.

</details>

<details>
<summary>21. How do you handle NoSuchElementException?</summary>

Check the locator, page state, iframe context, and timing. Use explicit waits and ensure the correct window or frame is selected.

</details>

<details>
<summary>22. How do you handle ElementClickInterceptedException?</summary>

It occurs when another element prevents the target element from receiving the click.

Wait until the overlay disappears, scroll appropriately, and click when the element is interactable.

</details>

### Selenium coding

<details>
<summary>23. Write a Selenium script to launch Chrome.</summary>

```java
WebDriver driver = new ChromeDriver();
driver.manage().window().maximize();
driver.get("https://example.com");
driver.quit();
```

</details>

<details>
<summary>24. Write a script to log in to an application.</summary>

```java
driver.findElement(By.id("username"))
    .sendKeys("user");

driver.findElement(By.id("password"))
    .sendKeys("password");

driver.findElement(By.id("login"))
    .click();
```

In real automation, use secure test credentials and verify the login result.

</details>

<details>
<summary>25. Write a script to select a dropdown value.</summary>

```java
Select select = new Select(
    driver.findElement(By.id("country")));

select.selectByVisibleText("India");
```

</details>

<details>
<summary>26. Write a script to handle multiple windows.</summary>

```java
String parent = driver.getWindowHandle();

for (String window : driver.getWindowHandles()) {
    if (!window.equals(parent)) {
        driver.switchTo().window(window);
        break;
    }
}
```

</details>

<details>
<summary>27. Write a script to capture a screenshot.</summary>

```java
File screenshot = ((TakesScreenshot) driver)
    .getScreenshotAs(OutputType.FILE);

Files.copy(
    screenshot.toPath(),
    Path.of("screenshot.png"),
    StandardCopyOption.REPLACE_EXISTING
);
```

</details>

<details>
<summary>28. Wait until an element becomes clickable.</summary>

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement element = wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("submit")));

element.click();
```

</details>

## 6. Automation Framework Development

<details>
<summary>1. What is an automation framework?</summary>

An automation framework is a structured approach to developing and executing automated tests. It provides reusable components, test data management, reporting, logging, and execution configuration.

</details>

<details>
<summary>2. What are the different types of automation frameworks?</summary>

- Linear scripting framework.
- Modular framework.
- Data-driven framework.
- Keyword-driven framework.
- Hybrid framework.
- Behavior-driven development (BDD) framework.

</details>

<details>
<summary>3. Explain Page Object Model (POM).</summary>

POM is a design pattern where each application page is represented by a separate class containing its locators and page-related actions.

It improves code reusability and maintainability.

</details>

<details>
<summary>4. What is PageFactory?</summary>

PageFactory is a Selenium support utility that initializes page elements, commonly using `@FindBy` annotations and `PageFactory.initElements()`.

</details>

<details>
<summary>5. How do you design a Selenium automation framework?</summary>

Separate test cases, page objects, base classes, utilities, configuration, test data, listeners, and reporting.

Use Maven for dependency management and TestNG or JUnit for test execution.

</details>

<details>
<summary>6. How do you maintain reusable methods?</summary>

Create utility classes for common operations such as waits, screenshots, browser actions, API calls, and data handling. Keep page-specific behavior inside page classes.

</details>

<details>
<summary>7. How do you manage test data?</summary>

Use external sources such as JSON, CSV, Excel, databases, or TestNG DataProviders. Keep test data separate from test logic.

</details>

<details>
<summary>8. How do you manage environment-specific configurations?</summary>

Use property or YAML files and environment profiles to manage URLs, browser settings, credentials references, and timeouts.

</details>

<details>
<summary>9. How do you implement logging?</summary>

Integrate a logging framework such as Log4j2 or SLF4J with Logback. Log test execution, failures, and useful debugging details.

</details>

<details>
<summary>10. How do you capture screenshots for failed test cases?</summary>

Implement a TestNG `ITestListener` and capture screenshots inside `onTestFailure()`. Attach them to the test report.

</details>

<details>
<summary>11. How do you generate test execution reports?</summary>

Use TestNG reports, ExtentReports, or Allure Reports to display test status, execution details, failures, screenshots, and logs.

</details>

<details>
<summary>12. How do you execute test cases in parallel?</summary>

Configure TestNG parallel execution using `parallel="methods"`, `parallel="classes"`, or `parallel="tests"`.

Use independent WebDriver instances per thread, commonly through ThreadLocal.

</details>

<details>
<summary>13. How do you integrate Selenium with Jenkins?</summary>

Configure Jenkins to check out source code, execute Maven test commands, manage browser or Grid infrastructure, and publish test reports and artifacts.

</details>

<details>
<summary>14. How do you manage browser drivers?</summary>

Use Selenium Manager in modern Selenium versions or WebDriverManager where required. Configure browser versions and execution environments consistently.

</details>

<details>
<summary>15. How do you handle flaky test cases?</summary>

Use reliable locators, explicit waits, independent test data, proper cleanup, stable environments, and failure analysis. Avoid using retries to hide actual defects.

</details>

<details>
<summary>16. How do you maintain test scripts when UI elements change?</summary>

Centralize locators in Page Object classes, prefer stable attributes, and update reusable page methods rather than modifying every test case.

</details>

<details>
<summary>17. How do you implement retry logic?</summary>

Use TestNG's `IRetryAnalyzer` to retry failed tests selectively. Track retry counts and investigate recurring failures instead of treating retries as a permanent fix.

</details>

<details>
<summary>18. How do you manage dependencies using Maven?</summary>

Define dependencies, plugins, versions, and build configurations in `pom.xml`. Use dependency scopes to control availability during compile, test, and runtime.

</details>

### Typical automation framework architecture

```text
Automation Framework
│
├── src/test/java
│   ├── tests/
│   ├── pages/
│   ├── base/
│   ├── utilities/
│   ├── listeners/
│   └── testdata/
│
├── src/test/resources
│   ├── config.properties
│   └── testng.xml
│
├── pom.xml
└── test-reports/
```

## 7. TestNG and JUnit

<details>
<summary>1. What is TestNG?</summary>

TestNG is a Java testing framework inspired by JUnit. It supports annotations, grouping, parameterization, parallel execution, dependencies, and test reporting.

</details>

<details>
<summary>2. TestNG vs JUnit?</summary>

Both are Java testing frameworks.

- TestNG provides built-in grouping, dependencies, DataProviders, and flexible suite configuration.
- JUnit 5 provides modern extension mechanisms, parameterized tests, and a modular testing architecture.

</details>

<details>
<summary>3. What are TestNG annotations?</summary>

TestNG annotations define the test execution lifecycle, including `@BeforeSuite`, `@BeforeClass`, `@BeforeMethod`, `@Test`, and corresponding `@After` annotations.

</details>

<details>
<summary>4. Explain @BeforeSuite, @BeforeTest, @BeforeClass, and @BeforeMethod.</summary>

- `@BeforeSuite`: Runs before the entire TestNG suite.
- `@BeforeTest`: Runs before a `<test>` section in testng.xml.
- `@BeforeClass`: Runs before the first test method in a class.
- `@BeforeMethod`: Runs before each test method.

</details>

<details>
<summary>5. What is @DataProvider?</summary>

`@DataProvider` supplies multiple sets of data to a test method, enabling data-driven testing.

</details>

<details>
<summary>6. What is @Parameters?</summary>

`@Parameters` injects values defined in TestNG XML into test methods or configuration methods.

</details>

<details>
<summary>7. What is dependsOnMethods?</summary>

It defines dependencies between test methods. A dependent test normally runs only after its prerequisite test succeeds.

</details>

<details>
<summary>8. What is priority?</summary>

The `priority` attribute controls the execution order of TestNG test methods. Lower priority values execute before higher values.

</details>

<details>
<summary>9. How do you execute tests in parallel?</summary>

Configure the `parallel` attribute and `thread-count` in testng.xml or use parallel DataProviders.

</details>

<details>
<summary>10. How do you skip a test?</summary>

Use `enabled = false`, throw `SkipException`, or configure test dependencies that result in a skipped test.

</details>

<details>
<summary>11. What are TestNG listeners?</summary>

Listeners intercept test lifecycle events and allow custom reporting, screenshots, logging, and execution control.

Examples include `ITestListener` and `ISuiteListener`.

</details>

<details>
<summary>12. How do you implement retry analyzers?</summary>

Implement `IRetryAnalyzer` and override `retry()`. Return true when the retry count is within the configured limit.

</details>

<details>
<summary>13. What are assertions?</summary>

Assertions verify expected results against actual results. A failed assertion marks the test as failed.

</details>

<details>
<summary>14. Hard assertion vs soft assertion?</summary>

- **Hard assertion:** Stops the current test method when an assertion fails.
- **Soft assertion:** Collects assertion failures and reports them when `assertAll()` is called.

</details>

<details>
<summary>15. How do you group test cases?</summary>

Use TestNG's `groups` attribute to categorize tests such as smoke, regression, and sanity tests.

</details>

<details>
<summary>16. What is parameterized testing in JUnit?</summary>

Parameterized tests execute the same test method with multiple input values using annotations such as `@ParameterizedTest` and `@ValueSource`.

</details>

<details>
<summary>17. Explain JUnit 5 lifecycle annotations.</summary>

- `@BeforeAll`: Once before all tests in a class.
- `@BeforeEach`: Before every test.
- `@Test`: Marks a test method.
- `@AfterEach`: After every test.
- `@AfterAll`: Once after all tests.

</details>

## 8. REST API Development and Testing

### REST fundamentals

<details>
<summary>1. What is REST?</summary>

REST is an architectural style for designing network-based APIs. It uses resources, standard HTTP methods, stateless communication, and representations such as JSON.

</details>

<details>
<summary>2. REST vs SOAP?</summary>

- REST is an architectural style commonly using JSON over HTTP.
- SOAP is a protocol using XML-based structured messages.

REST is generally simpler and more lightweight; SOAP provides standardized messaging and enterprise protocol features.

</details>

<details>
<summary>3. What are HTTP methods?</summary>

Common HTTP methods include GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS. They define the intended operation on a resource.

</details>

<details>
<summary>4. GET vs POST vs PUT vs PATCH vs DELETE?</summary>

- GET: Retrieve a resource.
- POST: Create a resource or trigger processing.
- PUT: Replace a resource; generally idempotent.
- PATCH: Partially update a resource.
- DELETE: Remove a resource; generally idempotent.

</details>

<details>
<summary>5. What are HTTP status codes?</summary>

- 2xx: Success.
- 3xx: Redirection.
- 4xx: Client errors.
- 5xx: Server errors.

Examples: 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, and 500 Internal Server Error.

</details>

<details>
<summary>6. What is idempotency?</summary>

An operation is idempotent when repeating the same request produces the same intended effect as executing it once.

GET, PUT, and DELETE are generally idempotent by HTTP semantics. POST is not inherently idempotent, but can be made idempotent using an idempotency key.

</details>

<details>
<summary>7. Stateless vs stateful APIs?</summary>

- **Stateless:** Each request contains the information required to process it; the server does not rely on client session state.
- **Stateful:** The server maintains client-specific session state across requests.

</details>

<details>
<summary>8. What are request headers and response headers?</summary>

Headers carry metadata about HTTP requests and responses.

Examples include `Authorization`, `Content-Type`, `Accept`, and `Cache-Control`.

</details>

<details>
<summary>9. What is content negotiation?</summary>

Content negotiation allows the client and server to agree on the response representation using headers such as `Accept` and `Content-Type`.

</details>

<details>
<summary>10. What is JSON serialization and deserialization?</summary>

- Serialization converts Java objects into JSON.
- Deserialization converts JSON into Java objects.

Libraries such as Jackson are commonly used in Spring Boot.

</details>

<details>
<summary>11. How do you implement pagination and sorting?</summary>

Accept page number, page size, and sorting parameters. Use Spring Data's `Pageable`, `PageRequest`, and `Sort` to retrieve the required data efficiently.

</details>

<details>
<summary>12. How do you version REST APIs?</summary>

Common approaches include URL versioning (`/api/v1/users`), custom request headers, and media-type versioning.

Choose a consistent strategy and maintain backward compatibility.

</details>

### Spring Boot REST APIs

<details>
<summary>13. How do you develop a REST API using Spring Boot?</summary>

Create a controller for HTTP endpoints, a service for business logic, and a repository for persistence. Use DTOs for request and response models and configure validation and exception handling.

</details>

<details>
<summary>14. How do you validate request payloads?</summary>

Use Bean Validation annotations such as `@NotNull`, `@NotBlank`, `@Size`, and `@Email`, along with `@Valid` or `@Validated`.

</details>

<details>
<summary>15. How do you implement global exception handling?</summary>

Use `@RestControllerAdvice` and `@ExceptionHandler` to convert exceptions into consistent HTTP error responses.

</details>

<details>
<summary>16. How do you secure REST endpoints?</summary>

Use Spring Security with authentication and authorization mechanisms such as JWT, OAuth 2.0, or session-based authentication.

</details>

<details>
<summary>17. How do you handle API timeouts?</summary>

Configure connection and response/read timeouts in HTTP clients. Use appropriate timeout handling, retries with backoff, and circuit breakers where suitable.

</details>

<details>
<summary>18. How do you implement logging and tracing?</summary>

Use structured application logging and distributed tracing. Correlate requests using Trace IDs and Span IDs and avoid logging sensitive information.

</details>

<details>
<summary>19. How do you handle duplicate API requests?</summary>

Use an idempotency key, store the request/result against that key, and enforce uniqueness or atomic processing at the persistence layer.

</details>

<details>
<summary>20. How do you document APIs using Swagger/OpenAPI?</summary>

Use springdoc-openapi to generate OpenAPI specifications and Swagger UI documentation from Spring Boot controllers and annotations.

</details>

### API testing

<details>
<summary>21. How do you test REST APIs?</summary>

Test status codes, response headers, response payloads, schema, authentication, authorization, validation, negative scenarios, and performance.

</details>

<details>
<summary>22. What is Postman?</summary>

Postman is a tool used to create, send, organize, and test HTTP API requests. It supports environments, variables, scripts, and automated collections.

</details>

<details>
<summary>23. What is Rest Assured?</summary>

Rest Assured is a Java library used for REST API automation testing. It supports request creation, authentication, response validation, and JSON/XML assertions.

</details>

<details>
<summary>24. How do you validate response status codes?</summary>

Use HTTP assertions or Rest Assured's `statusCode()` method.

</details>

<details>
<summary>25. How do you validate JSON response fields?</summary>

Use JSONPath, Jackson, or Rest Assured's `body()` assertions to verify response values and structure.

</details>

<details>
<summary>26. How do you test negative scenarios?</summary>

Send invalid input, missing fields, invalid tokens, unauthorized requests, unsupported methods, and nonexistent resource IDs. Verify appropriate error responses.

</details>

<details>
<summary>27. How do you test authentication and authorization?</summary>

Test valid and invalid credentials, expired tokens, missing tokens, insufficient roles, and access to protected resources.

</details>

<details>
<summary>28. How do you validate response time?</summary>

Measure the API response duration and compare it with the defined performance threshold. Use performance tools for load and stress testing.

</details>

<details>
<summary>29. How do you automate API testing using Java?</summary>

Use Rest Assured with JUnit or TestNG. Organize reusable request specifications, test data, assertions, authentication, and reporting.

</details>

<details>
<summary>30. How do you integrate API tests into CI/CD?</summary>

Execute automated tests during the build pipeline using Maven or Gradle. Publish reports and fail the pipeline when critical tests fail.

</details>

## 9. SQL and Database Concepts

### SQL fundamentals

<details>
<summary>1. SQL vs NoSQL?</summary>

- SQL databases are relational and typically use structured tables and SQL.
- NoSQL databases support models such as document, key-value, graph, and wide-column storage.

The choice depends on data structure, consistency, scalability, and query requirements.

</details>

<details>
<summary>2. Primary key vs unique key?</summary>

- Primary key uniquely identifies each row and cannot contain NULL.
- Unique constraints prevent duplicate values; NULL handling depends on the database.

A table has one primary key constraint but can have multiple unique constraints.

</details>

<details>
<summary>3. Foreign key vs primary key?</summary>

- Primary key uniquely identifies a record in its table.
- Foreign key references a primary or unique key in another or the same table to enforce referential integrity.

</details>

<details>
<summary>4. DELETE vs TRUNCATE vs DROP?</summary>

- DELETE: Removes selected rows and supports WHERE.
- TRUNCATE: Removes all rows without row-by-row deletion.
- DROP: Removes the table structure itself.

Transaction and rollback behavior varies by database.

</details>

<details>
<summary>5. WHERE vs HAVING?</summary>

- WHERE filters rows before grouping.
- HAVING filters grouped results after GROUP BY.

</details>

<details>
<summary>6. GROUP BY vs ORDER BY?</summary>

- GROUP BY groups rows for aggregation.
- ORDER BY sorts the result set.

</details>

<details>
<summary>7. INNER JOIN vs LEFT JOIN vs RIGHT JOIN?</summary>

- INNER JOIN: Returns matching records from both tables.
- LEFT JOIN: Returns all left-table records and matching right-table records.
- RIGHT JOIN: Returns all right-table records and matching left-table records.

</details>

<details>
<summary>8. UNION vs UNION ALL?</summary>

- UNION combines results and removes duplicate rows.
- UNION ALL combines results and retains duplicates.

UNION ALL is generally faster because it avoids duplicate elimination.

</details>

<details> <summary>9. What are indexes?</summary>

Indexes are database structures that improve data retrieval speed by reducing the need for full table scans.

They consume storage and can increase insert, update, and delete costs.

</details>

<details> <summary>10. Clustered vs non-clustered indexes?</summary>

- Clustered index determines the physical or logical organization of table data, depending on the database.
- Non-clustered index stores separate index entries pointing to table rows.

Implementation differs between database engines.

</details>

<details> <summary>11. What is database normalization?</summary>

Normalization organizes data into related tables to reduce duplication and improve consistency.

Common forms include 1NF, 2NF, and 3NF.

</details>

<details> <summary>12. What are ACID properties?</summary>

- Atomicity: All operations succeed or none do.
- Consistency: Transactions preserve database rules.
- Isolation: Concurrent transactions are controlled.
- Durability: Committed changes persist.

</details>

<details> <summary>13. What is a database transaction?</summary>

A transaction is a logical unit of database operations that is committed or rolled back as a unit.

</details>

<details> <summary>14. What is a stored procedure?</summary>

A stored procedure is a reusable database-side program containing SQL statements and procedural logic.

</details>

<details> <summary>15. What is a view?</summary>

A view is a virtual table based on a SQL query. It simplifies queries and can help restrict access to selected data.

</details>

### SQL coding questions

<details> <summary>1. Find the second-highest salary.</summary>

```sql
SELECT MAX(salary)
FROM employee
WHERE salary < (
    SELECT MAX(salary)
    FROM employee
);
```

</details>

<details> <summary>2. Find duplicate records in a table.</summary>

```sql
SELECT email, COUNT(*)
FROM employee
GROUP BY email
HAVING COUNT(*) > 1;
```

</details>

<details> <summary>3. Find employees who earn more than their manager.</summary>

```sql
SELECT e.name, e.salary
FROM employee e
JOIN employee m
    ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

</details>

<details> <summary>4. Find the highest salary in each department.</summary>

```sql
SELECT department_id, MAX(salary)
FROM employee
GROUP BY department_id;
```

</details>

<details> <summary>5. Find departments having more than five employees.</summary>

```sql
SELECT department_id, COUNT(*)
FROM employee
GROUP BY department_id
HAVING COUNT(*) > 5;
```

</details>

<details> <summary>6. Delete duplicate records while retaining one record.</summary>

For databases supporting `ROW_NUMBER()` and a CTE:

```sql
WITH duplicates AS (
    SELECT id,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY id
           ) AS rn
    FROM employee
)
DELETE FROM employee
WHERE id IN (
    SELECT id
    FROM duplicates
    WHERE rn > 1
);
```

The exact DELETE syntax varies by database. Take a backup and verify the rows before deletion.

</details>

<details>
<summary>7. Find employees who joined in the last 30 days.</summary>

```sql
SELECT *
FROM employee
WHERE joining_date >= CURRENT_DATE - INTERVAL '30' DAY;
```

Interval syntax varies between database engines.

</details>

<details>
<summary>8. Find the nth-highest salary.</summary>

```sql
SELECT salary
FROM (
    SELECT DISTINCT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS rnk
    FROM employee
) ranked
WHERE rnk = 3;
```

Replace `3` with the required rank. This returns the third-highest distinct salary.

</details>

<details>
<summary>9. Retrieve records present in one table but not another.</summary>

```sql
SELECT a.*
FROM table_a a
WHERE NOT EXISTS (
    SELECT 1
    FROM table_b b
    WHERE b.id = a.id
);
```

</details>

<details>
<summary>10. Find customers who have never placed an order.</summary>

```sql
SELECT c.*
FROM customer c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

</details>

## 10. Git, Maven and Build Tools

<details>
<summary>1. What is Git?</summary>

Git is a distributed version control system used to track source-code changes, maintain branches, collaborate, and manage project history.

</details>

<details>
<summary>2. Git merge vs rebase?</summary>

- Merge combines branch histories and typically creates a merge commit.
- Rebase replays commits onto another base, creating new commit hashes and a linear history.

</details>

<details>
<summary>3. What is cherry-pick?</summary>

`git cherry-pick` applies the changes introduced by a specific commit onto the current branch as a new commit.

</details>

<details>
<summary>4. What is git stash?</summary>

Git stash temporarily saves uncommitted changes so you can switch branches or work on another task.

Common commands: `git stash`, `git stash list`, `git stash apply`, and `git stash pop`.

</details>

<details>
<summary>5. How do you resolve merge conflicts?</summary>

Identify conflicted files, inspect conflict markers, resolve the differences, test the changes, stage the files, and complete the merge or rebase.

</details>

<details>
<summary>6. git fetch vs git pull?</summary>

- `git fetch`: Downloads remote changes without integrating them into the current branch.
- `git pull`: Fetches and integrates remote changes, generally through merge or rebase.

</details>

<details>
<summary>7. What is Maven?</summary>

Maven is a Java build and dependency management tool. It manages project builds, dependencies, plugins, testing, and packaging.

</details>

<details>
<summary>8. Explain Maven lifecycle phases.</summary>

Important default lifecycle phases:

- validate
- compile
- test
- package
- verify
- install
- deploy

Executing a later phase runs the preceding phases in that lifecycle.

</details>

<details>
<summary>9. compile vs test vs package vs install?</summary>

- `compile`: Compiles main source code.
- `test`: Runs unit tests.
- `package`: Creates a JAR or WAR.
- `install`: Installs the packaged artifact into the local Maven repository.

</details>

<details>
<summary>10. What is pom.xml?</summary>

`pom.xml` is Maven's Project Object Model file. It defines project metadata, dependencies, plugins, build settings, and other configurations.

</details>

<details>
<summary>11. What are Maven dependencies?</summary>

Dependencies are external libraries required by the project. Maven resolves and downloads them from configured repositories.

</details>

<details>
<summary>12. What is dependency scope?</summary>

Dependency scope determines when a dependency is available.

Common scopes include compile, provided, runtime, test, and system.

</details>

<details>
<summary>13. Dependency vs plugin?</summary>

- Dependency provides libraries used by the application.
- Plugin provides build or development functionality, such as compilation, testing, and packaging.

</details>

<details>
<summary>14. How do you resolve dependency conflicts?</summary>

Use `mvn dependency:tree` to identify conflicting versions. Manage versions using dependency management, exclusions, or explicit version declarations.

</details>

<details>
<summary>15. What is mvn clean install?</summary>

`clean` removes previous build output, and `install` executes the required lifecycle phases and installs the resulting artifact into the local Maven repository.

</details>

## 11. Real-time Scenario-Based Questions

<details>
<summary>1. Your Spring Boot application takes 10 seconds to respond. How would you investigate?</summary>

Check application logs, distributed traces, endpoint timings, database query performance, external API latency, thread usage, and connection pools.

Use metrics and profiling to identify the bottleneck before optimizing.

</details>

<details>
<summary>2. An API works locally but fails in production. How would you debug it?</summary>

Compare environment configurations, profiles, secrets, network connectivity, database access, dependency versions, permissions, and logs. Reproduce the issue using production-like settings.

</details>

<details>
<summary>3. How would you handle multiple requests updating the same database record?</summary>

Use database transactions with appropriate locking, optimistic versioning, or atomic SQL updates depending on the concurrency requirements.

</details>

<details>
<summary>4. How would you prevent duplicate payment or transaction processing?</summary>

Use an idempotency key, enforce uniqueness at the database level, process updates transactionally, and ensure retries return the previously recorded result.

</details>

<details>
<summary>5. Your Selenium test passes locally but fails in Jenkins. How would you investigate?</summary>

Compare browser and driver versions, headless configuration, environment variables, test data, network access, screen resolution, and timing. Inspect Jenkins logs and screenshots.

</details>

<details>
<summary>6. An element is present but Selenium cannot click it. What would you do?</summary>

Check whether the element is visible, enabled, covered by an overlay, or inside an iframe. Use explicit waits, scroll when necessary, and inspect the DOM.

</details>

<details>
<summary>7. Your automation tests are flaky. How would you improve reliability?</summary>

Remove fixed sleeps, use explicit waits, isolate test data, avoid test dependencies, use stable locators, and investigate environmental instability.

</details>

<details>
<summary>8. How would you design a reusable automation framework for multiple applications?</summary>

Create reusable base components, shared utilities, page objects, application-specific page modules, external configuration, test-data providers, and reporting integrations.

</details>

<details>
<summary>9. How would you execute 500 Selenium test cases efficiently?</summary>

Use parallel execution with Selenium Grid or a cloud browser provider, appropriate thread pools, independent test data, and controlled browser concurrency.

</details>

<details>
<summary>10. How would you handle test data isolation during parallel execution?</summary>

Use unique test data per test or thread, independent database records, controlled cleanup, and avoid shared mutable state.

</details>

<details>
<summary>11. How would you test an API that returns different responses based on user roles?</summary>

Create test users with different roles and test authorized and unauthorized operations for each endpoint. Verify both status codes and returned data.

</details>

<details>
<summary>12. How would you identify and optimize a slow SQL query?</summary>

Use execution plans, query profiling, indexes, query restructuring, and database statistics. Check join conditions and avoid unnecessary data retrieval.

</details>

<details>
<summary>13. How would you handle database connection pool exhaustion?</summary>

Check connection leaks, slow queries, transaction duration, pool sizing, and application concurrency. Ensure connections are released and tune the pool based on actual workload.

</details>

<details>
<summary>14. How would you design exception handling across multiple Spring Boot services?</summary>

Use service-specific custom exceptions, centralized exception handlers, consistent error response formats, correlation IDs, and appropriate HTTP status codes.

</details>

<details>
<summary>15. How would you integrate Selenium and API automation into a CI/CD pipeline?</summary>

Execute unit tests, API tests, and selected UI regression tests in pipeline stages. Publish reports, capture artifacts, and enforce quality gates before deployment.

</details>

## 12. Project and Experience-Based Questions

<details>
<summary>1. Explain your current project architecture.</summary>

Explain the business purpose, architecture style, technology stack, application modules, integrations, database, deployment process, and your responsibilities.

Use a request-flow diagram to explain how a request moves through the system.

</details>

<details>
<summary>2. What are your responsibilities in your current project?</summary>

Describe your ownership of development, design, implementation, code reviews, debugging, unit testing, database changes, deployment support, and production issue resolution.

Use actual examples from your project.

</details>

<details>
<summary>3. Explain the request flow from controller to database.</summary>

A typical Spring Boot request flows through:

Controller → Service → Repository → JPA/Hibernate → Database.

The response returns through the same layers, with DTO mapping and exception handling where appropriate.

</details>

<details>
<summary>4. How do you structure a Spring Boot microservices application?</summary>

Separate responsibilities into controller, service, repository, domain/entity, DTO, configuration, exception, and integration packages. Keep business logic independent of transport and persistence concerns.

</details>

<details>
<summary>5. How do you handle communication between microservices?</summary>

Use synchronous communication through REST or gRPC, or asynchronous communication through Kafka or RabbitMQ, depending on latency, reliability, and coupling requirements.

</details>

<details>
<summary>6. How do you handle exceptions across services?</summary>

Use centralized exception handling, standardized error contracts, meaningful logs, correlation IDs, and appropriate retry or fallback strategies.

</details>

<details>
<summary>7. How do you implement logging and monitoring?</summary>

Use structured logging with SLF4J and Logback or Log4j2. Integrate metrics, health checks, distributed tracing, and dashboards using tools such as Micrometer and Grafana.

</details>

<details>
<summary>8. What challenging production issue have you resolved?</summary>

Explain the issue, business impact, investigation, root cause, solution, and prevention.

Use a real example and quantify the improvement where possible.

</details>

<details>
<summary>9. Explain a performance optimization you implemented.</summary>

Describe the original performance problem, how you measured it, the bottleneck, the optimization, and the measured result.

Examples include SQL indexing, query optimization, caching, or reducing unnecessary API calls.

</details>

<details>
<summary>10. How do you ensure code quality?</summary>

Use coding standards, code reviews, static analysis, unit testing, integration testing, SonarQube, and CI/CD quality gates.

</details>

<details>
<summary>11. How do you write unit tests for service classes?</summary>

Use JUnit and Mockito. Mock repository and external dependencies, execute service methods, and verify returned values, interactions, and exception scenarios.

</details>

<details>
<summary>12. How do you mock dependencies using Mockito?</summary>

Use `@Mock` to create mock dependencies and `@InjectMocks` to inject them into the class under test.

Use `when().thenReturn()` for stubbing and `verify()` to validate interactions.

</details>

<details>
<summary>13. How do you approach code reviews?</summary>

Check correctness, readability, maintainability, security, performance, exception handling, test coverage, and adherence to coding standards.

</details>

<details>
<summary>14. How do you handle deployment failures?</summary>

Inspect pipeline logs, deployment configurations, application startup logs, environment variables, dependencies, and infrastructure health. Roll back to a stable version when necessary.

</details>

<details>
<summary>15. How do you ensure backward compatibility when changing APIs?</summary>

Avoid breaking existing contracts, introduce optional fields carefully, maintain API versions when necessary, and run regression and contract tests against existing clients.

</details>

---

## Final interview preparation checklist

- [ ] Core Java and OOP
- [ ] Collections and HashMap internals
- [ ] Java 8 Stream API and coding problems
- [ ] Multithreading and concurrency
- [ ] Spring Framework and Spring Boot
- [ ] Spring Security and REST APIs
- [ ] Selenium WebDriver
- [ ] Page Object Model and automation framework
- [ ] TestNG and JUnit
- [ ] SQL queries and database concepts
- [ ] Git and Maven
- [ ] Real-time scenarios
- [ ] Current project architecture and responsibilities

</details>

----

