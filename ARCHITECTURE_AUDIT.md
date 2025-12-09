# Architecture Analysis Report: apache-camel

## 1. The Authoring Experience (Friction Analysis)
* **Identity:** The specific class representing a "Custom Node" (pluggable integration component) is `org.apache.camel.Component` (which creates `org.apache.camel.Endpoint` instances). For simple custom logic, it is `org.apache.camel.Processor`.
* **Boilerplate Requirement:** To add a "Hello World" component, a developer must create:
    1. A class extending `org.apache.camel.support.DefaultComponent`.
    2. A class extending `org.apache.camel.support.DefaultEndpoint`.
    3. A class extending `org.apache.camel.support.DefaultProducer` (containing the actual logic).
    4. Annotated with `@org.apache.camel.spi.annotations.Component`.
* **Input Definition:** Inputs are defined as URI parameters on the `Endpoint` class using fields annotated with `@org.apache.camel.spi.UriParam`, and path parameters using `@org.apache.camel.spi.UriPath`.

## 2. Discovery & Loading
* **Mechanism:** *Dynamic/Static Hybrid.* The engine becomes aware of new logic via the Java Service Provider Interface (SPI) mechanism, specifically reading files in `META-INF/services/org/apache/camel/component/`.
* **Binding:** The user references the node in a workflow by a String ID (the URI scheme), e.g., `log:info` where `log` maps to `LogComponent`.

## 3. The Execution Model (Physics)
* **Isolation Strategy:** *Thread/Shared.* The custom node code runs in the same JVM and usually on the same thread as the calling route (unless asynchronous processing is explicitly configured).
* **Invocation:** Data crosses the boundary via a direct Java method call, typically `producer.process(exchange)` or `processor.process(exchange)`.
* **Payload:** The specific object carrying the data is `org.apache.camel.Exchange`, which wraps `org.apache.camel.Message`.

## 4. Operational Limits
* **Stability Risk:** *High.* Since execution is in the same JVM, an infinite loop in custom node code will block the execution thread. Unhandled errors (unchecked exceptions) can propagate up and potentially disrupt the route or error handler, though Camel has robust error handling capabilities to catch them. A crash (e.g., OOM) brings down the entire engine instance.
* **Versioning:** The architecture does not inherently support running two versions of the same node logic (same class/component name) simultaneously in the same `CamelContext` without classloader isolation or renaming the component (e.g., `my-comp-v1`, `my-comp-v2`).

## 5. Evidence Summary
| Feature | Implementation Detail | File/Class Evidence |
| :--- | :--- | :--- |
| **Interface** | Component Interface | `core/camel-api/src/main/java/org/apache/camel/Component.java` |
| **Discovery** | META-INF Service File | `components/camel-log/src/generated/resources/META-INF/services/org/apache/camel/component/log` |
| **Isolation** | Processor Interface | `core/camel-api/src/main/java/org/apache/camel/Processor.java` |
| **Payload** | Exchange Object | `core/camel-api/src/main/java/org/apache/camel/Exchange.java` |
