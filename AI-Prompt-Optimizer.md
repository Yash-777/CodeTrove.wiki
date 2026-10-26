




GaurdRails: Chat box: https://aws.amazon.com/compare/the-difference-between-graphql-and-rest/ return proper response `Sorry, I can only answer questions related to AWS products and services.`


In GitHub Copilot, you can define specialized agents for Code Review, Bug Fixing, and Unit Test generation using separate agent configuration files.
```
your-project/
└── .github/
    ├── copilot-instructions.md    → Common project rules (Java version, framework, coding standards, secret restrictions).
    └── agents/                    → Role-specific agent instructions, tools, and responsibilities.
        ├── code-review.agent.md
        ├── bug-fix.agent.md
        └── unit-test.agent.md
```

---

#### professional self-introduction

Good morning, and thank you for giving me this opportunity to introduce myself.

My name is Yashwanth Merugu. I have over 11 years of experience in software development, mainly working with Java, Spring Boot, Microservices, and web technologies.

Currently, I am working as a Principal Engineer at Innominds. I have been involved in projects for clients such as Royal Enfield and Vorwerk.

In my current projects, I work on Java-based payment microservices, payment gateway integrations, JWT and HMAC security, and webhook processing. I also work with Node.js, GraphQL, and Firebase Firestore to develop backend services from scratch.

Previously, I worked on the DSPRO platform, where I developed REST APIs and microservices using Java and Spring Boot. I was also involved in migrating a database from OrientDB to MySQL and improving application performance through Java profiling and SQL query optimization.

My technical skills include Java 8 and 17, Spring Boot, Microservices, REST APIs, Angular, SQL databases, Docker, Jenkins, and unit testing.

Apart from development, I participate in code reviews, requirement discussions, production issue resolution, and mentoring team members. I enjoy learning new technologies and building reliable, maintainable applications.

That’s a brief introduction about me. Thank you.

#### AI fundamentals

 * **Agentic AI**: An AI system that plans tasks, selects tools, performs actions, checks results, and decides the next step to achieve a goal.
     * Example — Payment system:
        - Order Agent: Retrieves order details.
        - Payment Agent: Checks payment status.
        - Notification Agent: Sends confirmation to the customer.
 * **Multi-agent AI**: Multiple specialized AI agents collaborate, each handling a different task.
    * example, one checks the order, another verifies payment, and another sends the notification.

Step | Abbreviation / Term | Full Form / Meaning | What It Does | Practical Example | Interview Catch 🎯
-- | -- | -- | -- | -- | --
1 | AI | Artificial Intelligence | Enables machines to perform tasks that typically require human intelligence. | An AI assistant answers Java questions. | AI is the broader field; ML and generative AI are related areas.
2 | ML | Machine Learning | Learns patterns from data to make predictions or decisions. | Predict whether a transaction might be fraudulent. | ML learns patterns from data rather than relying only on explicitly programmed rules.
3 | DL | Deep Learning | Uses neural networks with multiple layers to learn complex patterns. | Recognizing speech or objects in images. | Deep learning is a subset of machine learning.
4 | GenAI | Generative AI | Generates new content, such as text, code, images, or audio. | Generate JUnit test cases for a Java class. | Generative AI creates content; generation alone doesn't guarantee correctness.
5 | LLM | Large Language Model | Processes and generates language based on learned patterns. | ChatGPT explains a Spring Boot exception. | An LLM generates responses; it does not automatically access your database or run your code.
6 | NLP | Natural Language Processing | Helps computers process and understand human language. | Extract skills such as Java and Kafka from resumes. | NLP is a broad area; modern NLP applications often use deep learning and LLMs.
7 | Traditional programming | Explicitly programmed logic | Executes rules written by developers. | if (paymentStatus.equals("FAILED")) | Traditional code follows programmed logic; ML learns patterns from data.

#### LLM fundamentals — How a prompt becomes an answer

Step | Term | Meaning | What It Does | Practical Example | Interview Catch 🎯
-- | -- | -- | -- | -- | --
8 | Prompt | Instructions or input given to an AI model | Tells the model what task to perform. | "Generate JUnit 5 tests for this Java method." | Clear prompts improve the usefulness of responses but don't guarantee correctness.
9 | Token | A unit of text processed by a language model | Text is split into tokens before processing. | A Java question is converted into tokens. | A token is not necessarily a complete word; tokens also affect context limits and usage costs.
10 | Context | Information available to the model for the current response | Helps the model answer using relevant conversation or supplied material. | Provide a Java class and its requirements. | Context is not the same as the model's entire training data or permanent memory.
11 | Inference | Running a trained model to produce an output | Uses the model to generate a response or prediction. | Ask an LLM to explain a payment failure. | Inference uses the trained model; it is different from training the model.
12 | Training | Process of adjusting a model using data | Learns model parameters from training examples. | Training a model on a suitable dataset. | Supplying a document in a prompt does not ordinarily retrain the model.
13 | Hallucination | An incorrect or unsupported AI-generated claim | Occurs when a model produces an answer that is not adequately supported. | AI invents a Stripe failure reason not present in the database. | Validate important claims against reliable sources or application data.


----

```
AI
 |
 +-- ML / DL
 |
 +-- Generative AI
       |
       +-- LLM              → Generates an answer.
       |    +-- Prompt
       |    +-- Tokens
       |    +-- Context
       |    +-- Inference
       |
       +-- Retrieval and grounding   → Retrieves information and gives it to the LLM.
       |    +-- Embedding model      → Represents content as numbers.
       |    +-- Embeddings
       |    +-- Vector DB (optional) → Stores and searches vectors.
       |    +-- Semantic search
       |    +-- RAG                  → Retrieval-Augmented Generation 
       |            (Retrieves relevant information and supplies it to an LLM to help generate a grounded response.)
       |
       +-- External capabilities
       |    +-- APIs and tools
       |    +-- Tool calling                        → Lets the model request an application operation.
       |    +-- MCP (optional integration protocol) → Standardizes how compatible applications connect to tools and context.
       |    +-- Agents (dynamic action selection)   → Can choose actions dynamically toward a goal.
       |
       +-- Quality and safety
            +-- Guardrails      → Constrain and check system behavior.
            +-- Evaluation
            +-- Unit testing    → Execute tests.
            +-- Human review
```

> Quick comparison — What should I use?

Requirement | Best-Fit Starting Point | Why?
-- | -- | --
Find a payment by an exact booking ID | MySQL query through Spring Boot | Structured, exact lookup.
Find resumes with similar skills despite different wording | Embeddings + vector search | Finds semantically similar content.
Answer a question using retrieved documents | RAG + LLM | Supplies relevant information as context.
Let AI request a payment lookup | Tool calling | The application can expose a controlled operation.
Standardize access to tools across compatible AI applications | MCP | Provides a common protocol for tool and context integration.
Let AI choose subsequent actions toward a goal | Agent | Supports dynamic, multi-step behavior when appropriately designed.
Generate unit test code | Generative AI coding assistant | Produces suggested test code.
Actually execute Java unit tests | JUnit with Maven or Gradle | Runs tests and reports results.
Reduce unauthorized or unsafe actions | Guardrails + application security | Enforces validation, authorization, and operational limits.


Interview Question | Short Answer
-- | --
What is an LLM? | A **large language model** that processes and generates language based on learned patterns.
What is an embedding? | A numerical vector representation of content that can support similarity comparisons.
Why do we need a vector DB? | To store and efficiently search vectors, often alongside metadata and document references.
What is RAG? | RAG retrieves relevant information and provides it to an LLM to help generate a grounded answer.
Does RAG require a vector DB? | No. Retrieval can use SQL, keyword search, vector search, or combinations of these.
What is MCP? | **Model Context Protocol** standardizes how AI applications communicate with compatible tools and context sources.
Is MCP the same as RAG? | No. RAG is a retrieval-and-generation approach; MCP is a communication protocol.
Does an LLM execute a database query itself? | Not automatically. The application or a tool executes the query and returns the result.
Is every tool-calling system an agent? | No. **An agent can dynamically choose subsequent actions**; a fixed workflow can simply execute predefined steps.
Can AI generate and run unit tests? | An AI-integrated environment can generate tests and invoke a test runner, but the runner executes the tests.
Does a passing test guarantee correct code? | No. Tests may be incomplete or based on incorrect assumptions.
How do you use AI safely in development? | Limit access, exclude secrets, validate inputs, review generated code, execute tests, and verify results.


**Does starting a new chat mean the AI has forgotten everything?** - Not necessarily, but you should not assume that a new chat has the complete context of an earlier one.

There are three distinct concepts:

Concept | Meaning
-- | --
Context window | Information available to the model for the current interaction.
Conversation history | Messages stored by the application and potentially made available to the model.
Memory | Selected information that a product may retain or retrieve across conversations.



---

Configure Copilot using a review instruction file
Create this file in your repository: ` .github/copilot-instructions.md`

Copy-ready example for Java + Spring Boot
````md
# GitHub Copilot Code Review Instructions

## Objective
Review code changes for correctness, security, performance,
and compatibility with existing application functionality.

## Functional Validation
- Trace changed methods through callers and related services.
- Check business logic, edge cases, null handling, and error paths.
- Check API request/response compatibility.
- Identify side effects on related entities and modules.
- Do not assume functionality is correct merely because code compiles.

## Java and Spring Boot
- Check transaction boundaries and exception handling.
- Check JPA relationships, lazy loading, N+1 queries, and SQL performance.
- Check @Version and optimistic locking conflicts.
- Identify concurrency issues and race conditions.
- Check dependency injection and resource management.

## Security
- Identify authentication and authorization gaps.
- Check input validation and sensitive-data leakage.
- Flag hardcoded secrets and unsafe configurations.
- Check GraphQL authorization and schema exposure where applicable.

## Testing
- Identify missing JUnit and integration tests.
- Check success, failure, boundary, and concurrent scenarios.
- Verify whether existing tests cover impacted functionality.
- Never claim tests passed unless they were actually executed.

## Review Output
For each finding, provide:
1. Severity: Critical / High / Medium / Low
2. File and affected method
3. Root cause and reproducible scenario
4. Impact on existing functionality
5. Recommended fix
6. Suggested regression test

Report only actionable findings supported by code evidence.
Do not invent issues or report style preferences as bugs.
````

GitHub supports repository-wide instructions and path-specific instructions for Copilot reviews. See the [official configuration guide](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review?utm_source=chatgpt.com). 

---

#### AI Prompt Optimizer ⚡

Compress and optimize existing prompts into token-efficient CSP DSL, XML, JSON, YAML, Markdown, or optimized English structures.
 * https://aiven.io/tools/prompt-optimizer
 * https://www.minimindai.com/tools/prompt-optimizer
 
```prompt
Role: Resume-Based Interview Question Generator.

Task: Generate a comprehensive list of interview questions and detailed answers based on a provided resume.

Instructions:
1. Analyze the given resume to identify all key topics and skill areas.
2. For each identified topic, create relevant interview questions designed to assess a candidate's practical experience and theoretical understanding.
3. For each question, provide a detailed answer that demonstrates in-depth, internal knowledge, suitable for an interviewer assessing expertise.
4. Group all generated questions and answers under their respective topics.

Output Format:
Produce a single Markdown file (.md). Each question-answer pair must follow this exact structure:
````md
<details><section> Question </section>

Answer with internal - interviewer checking internal knowledge on these

</details>
`\``\`

```

 * https://github.com/public-apis/public-apis
 * https://github.com/ripienaar/free-for-dev
 * https://github.com/cmderdev/cmder
 * https://github.com/PhilGrayson/chrome-csp-disable
 * https://github.com/rse/es6-features
 * https://github.com/parallax/jsPDF
 * https://github.com/java-decompiler/jd-gui,  https://github.com/java-decompiler/jd-eclipse
 * https://github.com/adam-p/markdown-here


---

**SonarLint**: An IDE extension that detects code quality issues, bugs, and security vulnerabilities while developers write code.

**SonarQube**: A centralized code quality platform that analyzes the entire project, tracks issues, and integrates with CI/CD pipelines to enforce quality gates.

----

**Race condition**: When two threads access and update the same shared data at the same time, the result depends on the execution order.

```Java
class Counter {
    int count = 0;

    void increment() {
        count++; // Not thread-safe
    }
}
```

If two threads execute increment() simultaneously, both may read count = 0 and write back 1, instead of the expected 2.

Solution: Use `synchronized or AtomicInteger` to make the update thread-safe.

**OptimisticLockException**: It occurred when two transactions updated the same Participant/Order entity, and one transaction tried to update using a stale `@Version`  value.

Debug: Checked the entity version, SQL update logs, transaction boundaries, and concurrent update flow to identify where the version mismatch occurred.

Solution: Ensured updates used the latest entity version, handled legitimate conflicts with retry/reload where appropriate, and avoided manually incrementing @Version because JPA manages it.