# Hermi: Intent-Driven Architecture

Hermi is a lightweight, opinionated framework for building Java applications where business intent is protected from infrastructure complexity. It transforms the way we build systems by shifting the focus from data-processing to **declaring intent and fulfilling it**.

> [!NOTE]
> **The Hermi Manifesto**: In Hermi, you declare an **Intent** — an **Action** within a specific **Context** to achieve a definitive **Result**. This semantic focus on **Intent-Driven Architecture** is our cornerstone: we protect the **Intent**, we ignore the Delivery.

By enforcing a strict boundary between business intent and infrastructure delivery, Hermi ensures your system remains:
- **Independent of Delivery Layers**: Swap a Web API for a CLI, a Kafka Consumer, or an AI MCP server without touching a single line of business logic.
- **Independent of Frameworks**: Treat Spring, Quarkus, or Micronaut as tools, not constraints. 
- **Independent of Persistence**: Business actions know nothing about SQL or NoSQL; they only specify state intentions.
- **100% Testable**: Verify the most complex business scenarios in milliseconds using stateful local adapters—no mocks, no databases, no network.

## Table of Contents
1. [Core Philosophy](#1-core-philosophy)
2. [Architectural Responsibilities](#2-architectural-responsibilities)
3. [The Discovery Lifecycle](#3-the-discovery-lifecycle)
4. [Progressive Tutorial: Realizing the Discovery](#4-progressive-tutorial-realizing-the-discovery)
5. [Naming Conventions](#5-naming-conventions)
6. [Validation Rules](#6-validation-rules)
7. [Project Structure](#7-project-structure)


## 1. Core Philosophy

The framework is built on a single, uncompromising principle: **The Use Case is the Sovereign of the domain.** Everything else — databases, APIs, message brokers — is subordinate. We maintain this sovereignty through **The Three Pillars of Integrity**:

1. **Boundary Integrity**: Strict physical separation via Maven modules. The Use Case is pure Java and knows absolutely nothing of the infrastructure; Localized domain models (**Scoped Models**) ensure the Core remains independent and evolves without friction.
2. **Protocol Integrity**: Mandatory validation on every boundary crossing. Data entering the Core via `Context` or returning as a `Result` is strictly policed by Jakarta Bean Validation constraints. 
3. **Semantic Integrity**: Rigid naming conventions (**Action-Resource**, **Notify-Fact**) and Just-In-Time (JIT) contract discovery ensure the code is a precise mirror of the business intention, preventing technical "bleed" into the mental model.

**Key Tenets:**
- **The Intent Contract**: Every Use Case layer component is an `Intent` — callers declare what must happen through `fulfill()`, while the `Executor` machinery enforces the validation and audit lifecycle behind it.
- **Intent-Driven Discovery**: Contracts are defined *exactly* when business logic reveals a need — never before.
- **Empirical Proof (No Mocks)**: Verification uses stateful, technology-agnostic **Main Shells**, proving logic against real-world state transitions rather than fragile mocks.

## 2. Architectural Responsibilities

The framework divides your application into two distinct, non-overlapping domains:

- **Use Case (The Core)**: Dictates _**What**_ the system does. This layer owns **Context** validation, business rules, **Action** orchestration, and domain models. 
- **Shell (The Infrastructure)**: Dictates _**How**_ the system does it. Opting for specific technologies, vendors, or frameworks (e.g., Spring Data JPA, REST clients, Kafka) to implement the I/O contracts defined by the Use Case.

> [!IMPORTANT]
> The Use Case knows absolutely nothing about the Shell. The Shell depends entirely on the contracts defined by the Use Case.

## 3. The Discovery Lifecycle

In Hermi, we avoid speculative design. We follow a **Discovery Lifecycle** where the business logic *reveals* its needs, and the infrastructure simply fulfills that revelation.

### Blueprint-First Orchestration

Phase 1 follows a **Blueprint-First Orchestration** (Top-Down, Breadth-First traversal). Instead of drilling into implementation details, you focus on completing the **holistic orchestration** of the business intent first.

This **Narrative-First Discovery** approach ensures that the business intent remains the source of truth. The engineer begins by defining the **Context** and the **Result** of the action. From this boundary, the orchestration logic is written as a complete narrative, treating collaborators as if they already exist. External dependencies — for retrieval, persistence, or notification — are only formalized at the exact moment the business logic reveals a need for them.

In Hermi, **we build the 'whole' (The Blueprint) before the 'details' (The Implementation)**: the business logic drives the discovery of its dependencies, ensuring the architecture remains a pure reflection of intent.

### Phase 1: Discovery & Verification (The Core)

Phase 1 is about revealing and proving the system's behavior. We answer _"What"_ the system does using exclusively pure Java:

0. **Identify the Business Intent**: Determine the `{Action}` (e.g., `Find`, `Create`, `Update`, `Delete`) and `{Resource}` (e.g., `User`, `Order`, `Payment`).
1. **Establish the Boundary**: Define your `UseCase` contract (`Context` and `Result`).
2. **Initialize Core Implementation**: Create a skeletal `DefaultUseCase` class.
3. **The Main Shell**: Build a minimal Java `main` execution environment as a "Play Button" for continuous validation.
4. **JIT I/O Discovery**: Write logic; define I/O contracts the moment a specific behavior is revealed, categorizing them by architectural intent (Client, Repository, or Messenger).
5. **Holistic Orchestration**: Finalize the narrative flow between the discovered I/O contracts.
6. **The Phase 1 Gate**: Verify the logic against real-world state transitions in the Main Shell. Phase 1 is complete when all intents are proven.

### Phase 2: Realization & Delivery (The Shell)

Phase 2 is about materializing the discovered intents. We answer _"How"_ the system delivers value by mapping contracts to specific technologies:

7. **Implement Production Implementations**: For each I/O contract discovered in Phase 1, build the technology-specific implementation (e.g., `JpaUserRepository`).
8. **Expose via Entry Points**: Wire the adapters into the chosen delivery mechanism (e.g., REST Controller, Kafka Consumer, or AI MCP Server).

## 4. Progressive Tutorial: Realizing the Discovery

The following tutorial demonstrates the implementation of a Use Case step-by-step. By the end, you will have a complete, fully testable Use Case with three I/O contracts — all verified in isolation before a single line of infrastructure is written.

**Scenario**: We want to build a feature to retrieve a user by their SSN from a 3rd-party API, save them to a local database, and publish a notification.

### Phase 1: Use Case (The Core)
#### Step 0: Identify the Business Intent
Find a User by SSN
#### Step 1: Establish the Boundary
Everything starts with defining the exact context (`Context`) and result (`Result`) representing the Use Case.

> [!NOTE]
> The framework's base `fulfill()` method automatically invokes Jakarta validation on the context before ever delegating to your `doFulfill()` core logic. Your business logic is guaranteed to receive safe data.

```java
import org.hermi.usecase.standard.UseCase;

public abstract class FindUserUseCase extends UseCase<FindUserUseCase.Context, FindUserUseCase.Result> {
  public static record Context(@NotNull @NotBlank String ssn) {}
  public static record Result(String name, String email) {}
}
```

#### Step 2: Skeletal Implementation
Establish the core Use Case implementation. Initially, it simply defines a local domain model scoped strictly to this logic.

```java
/** Domain Model scoped strictly to this use case. */
public record User(String ssn, String name, String email) {}

public class DefaultFindUserUseCase extends FindUserUseCase {
  @Override
  protected Result doFulfill(Context context) {
    // Business logic goes here
    return new Result(null, null);
  }
}
```

#### Step 3: The Execution Harness: Pure Java Main Shell
Establish the execution harness to enable continuous execution and debugging during development. By using a standard `public static void main` method, we completely avoid external framework dependencies (like JUnit) in Phase 1, keeping the core purely Java.

```java
import java.nio.file.Path;
import org.hermi.commons.audit.FileAuditor;

public class FindUserMain {
  public static void main(String[] args) throws Exception {
    var useCase = new DefaultFindUserUseCase();
    // Execute this locally to verify the logic
    var result = useCase.fulfill(new FindUserUseCase.Context("123-456-789"));
    System.out.println("Result: " + result);~
  }
}
```

#### Step 4: Just-In-Time Discovery (Fetching the User)
When the core logic requires external data retrieval, do not implement a protocol-specific client (e.g., HTTP). Instead, define a pure Java contract tailored precisely to the required data.

```java
import org.hermi.usecase.standard.Client;
// Define the required client contract:
public abstract class FindUserClient extends Client<FindUserClient.Context, FindUserClient.Result> {
  public record Context(String ssn) {}
  public record Result(String name, String email) {}
}
```

Inject this contract into the Use Case to process the external data:

```java
public class DefaultFindUserUseCase extends FindUserUseCase {
  private final FindUserClient findUserClient;

  public DefaultFindUserUseCase(FindUserClient findUserClient) {
    this.findUserClient = findUserClient;
  }

  @Override
  protected Result doFulfill(Context context) {
    // 1. Fetch user data via the client contract
    var apiResult = findUserClient.fulfill(new FindUserClient.Context(context.ssn()));
    var user = new User(context.ssn(), apiResult.name(), apiResult.email());
    
    return new Result(user.name(), user.email());
  }
}
```

#### Step 5: Just-In-Time Discovery (Saving the User)
When the logic requires data persistence, define a repository contract.

```java
import org.hermi.usecase.standard.Repository;
// Define the required repository contract:
public abstract class SaveUserRepository extends Repository<SaveUserRepository.Context, SaveUserRepository.Result> {
  public record Context(String name, String email) {}
  public record Result(String id) {}
}
```

Update the Use Case orchestration to implement the persistence flow:

```java
public class DefaultFindUserUseCase extends FindUserUseCase {
  private final FindUserClient findUserClient;
  private final SaveUserRepository saveUserRepository;

  public DefaultFindUserUseCase(FindUserClient findUserClient, SaveUserRepository saveUserRepository) {
    this.findUserClient = findUserClient;
    this.saveUserRepository = saveUserRepository;
  }

  @Override
  protected Result doFulfill(Context context) {
    var apiResult = findUserClient.fulfill(new FindUserClient.Context(context.ssn()));
    var user = new User(context.ssn(), apiResult.name(), apiResult.email());
    
    // 2. Save the user via the repository contract
    saveUserRepository.fulfill(new SaveUserRepository.Context(user.name(), user.email()));
    
    return new Result(user.name(), user.email());
  }
}
```

#### Step 6: Just-In-Time Discovery (Sending Notification)
If an outbound event is required upon completion, define a messenger contract and finalize the orchestration.

```java
import org.hermi.usecase.standard.Messenger;
// Define the required messenger contract:
public abstract class NotifyUserFoundMessenger extends Messenger<NotifyUserFoundMessenger.Context, NotifyUserFoundMessenger.Result> {
    public record Context(String email, String message) {}
    public record Result(String messageId) {}
}
```

#### Step 7: Holistic Orchestration
Once the individual I/O intents are discovered, the Use Case orchestration is finalized:

```java
public class DefaultFindUserUseCase extends FindUserUseCase {
  private final FindUserClient findUserClient;
  private final SaveUserRepository saveUserRepository;
  private final NotifyUserFoundMessenger messenger;

  public DefaultFindUserUseCase(FindUserClient findUserClient, 
                                SaveUserRepository saveUserRepository, 
                                NotifyUserFoundMessenger messenger) {
    this.findUserClient = findUserClient;
    this.saveUserRepository = saveUserRepository;
    this.messenger = messenger;
  }

  @Override
  protected Result doFulfill(Context context) {
    // 1. Fetch user data
    var apiResult = findUserClient.fulfill(new FindUserClient.Context(context.ssn()));
    var user = new User(context.ssn(), apiResult.name(), apiResult.email());
    
    // 2. Save user
    saveUserRepository.fulfill(new SaveUserRepository.Context(user.name(), user.email()));
    
    // 3. Send notification
    var notificationContext = new NotifyUserFoundMessenger.Context(user.email(), "User found: " + user.name());
    messenger.fulfill(notificationContext);
    
    return new Result(user.name(), user.email());
  }
}
```

#### Step 8: The Phase 1 Gate (Verification)
With the orchestration complete, verify all boundary and edge cases. Unlike mocking frameworks which couple tests to implementation details, state-backed local adapters prove your logic handles real-world state transitions.

```java
// 1. A stateful in-memory repository (Simple Implementation)
class InMemorySaveUserRepository extends SaveUserRepository {
  public final Map<String, String> db = new HashMap<>(); // Standard Java Map for state

  public InMemorySaveUserRepository(Path path) {
    setAuditor(new FileAuditor<>(SaveUserRepository.class, path));
  }

  @Override
  protected Result doFulfill(Context context) {
    db.put(context.email(), context.name());
    return new Result("id-001");
  }
}
 
// 2. A simple console-tracing messenger
class ConsoleNotifyUserFoundMessenger extends NotifyUserFoundMessenger {
  public ConsoleNotifyUserFoundMessenger(Path path) {
    setAuditor(new FileAuditor<>(NotifyUserFoundMessenger.class, path));
  }

  @Override
  protected Result doFulfill(Context context) {
    System.out.println("[Notification] To: " + context.email() + ", Msg: " + context.message());
    return new Result("msg-123");
  }
}
 
// 3. A programmable local client
class LocalFindUserClient extends FindUserClient {
  public final Map<Context, Result> store = new HashMap<>();
  public LocalFindUserClient(Path path){
    store.put(new Context("123-45-6789"), new Result("John Doe", "john@example.com"));
    setAuditor(new FileAuditor<>(FindUserClient.class, path));
  }
  @Override
  protected Result doFulfill(Context context) {
    return store.get(context);
  }
}
```
```java
import java.nio.file.Path;
import org.hermi.commons.audit.FileAuditor;

public class FindUserMain {
  public static void main(String[] args) throws Exception {
    Path log = Path.of("target/hermi-execution.jsonl");
    var client = new LocalFindUserClient(log); 
    var repo = new InMemorySaveUserRepository(log);
    var messenger = new ConsoleNotifyUserFoundMessenger(log);
    
    var useCase = new DefaultFindUserUseCase(client, repo, messenger);
    useCase.setAuditor(new FileAuditor<>(FindUserUseCase.class, log));
    var result = useCase.fulfill(new FindUserUseCase.Context("123-45-6789"));
    
    if (result == null) throw new AssertionError("Result cannot be null");
    System.out.println("✅ Happy Path Verified: " + result.name());
  }
}
```
> [!TIP]
> **Why FileAuditor?** AI agents debug by reading output — but unstructured console
> text requires parsing. FileAuditor writes one JSON line per execution event
> (STARTED/SUCCEEDED/FAILED) to a single file, with masked sensitive fields.
> The agent reads one file, sees the full call tree in execution order, and
> debugs without guessing what happened.

### Phase 2: Building the Shell (Example: Spring Boot)

#### Step 9: Realizing the Shell (Production Implementations)
With Phase 1 complete and the core logic verified, build a technology-specific adapter class for each I/O contract discovered in Phase 1.

Vendor Implementation, can be implemented as soon as we know the vendor
```java
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

public class LexisNexisResponse {
  @NotNull
  @NotBlank
  private String name;
}
```
```java
import org.hermi.commons.audit.Auditor;

@Component
public class LexisNexisUserAuditor extends Auditor<LexisNexisPayload, LexisNexisResponse> {
  private LogAuditor logAuditor = new LogAuditor<LexisNexisPayload, LexisNexisResponse>(LexisNexisUserClient.class);
  @Override
  protected UUID doRecordContext(LexisNexisPayload payload) {
    UUID trackingId = logAuditor.recordContext(payload);
    // Save to audit DB
    return trackingId;
  }
  @Override
  protected void doRecordResult(UUID trackingId, LexisNexisResponse response) {
    this.logAuditor.recordResult(trackingId, response);
    // Update audit DB with output
  }
  @Override
  protected void doRecordError(UUID trackingId, LexisNexisPayload payload, Exception exception) {
    this.logAuditor.recordError(trackingId, payload, exception);
    // Update audit DB with failure
  }
}
```
```java
@Configuration
public class RestTemplateConfiguration {

  @Bean("lexisNexisRestTemplate")
  @Profile("!local")
  public RestTemplate lexisNexisRestTemplate() {
    return new RestTemplate();
  }

  @Bean("lexisNexisRestTemplate")
  @Profile("local")
  public RestTemplate localLexisNexisRestTemplate(RestTemplateBuilder builder, TokenProvider tokenProvider) {
    return builder.basicAuthentication(tokenProvider.getToken(), "secret").build();
  }
}
```
```java
import org.hermi.shell.Client;
@Component
public class LexisNexisUserClient extends Client<LexisNexisPayload, LexisNexisResponse> {

  private RestTemplate restTemplate;

  @Autowired
  public LexisNexisUserClient(@Qualifier("lexisNexisRestTemplate") RestTemplate restTemplate, LexisNexisUserAuditor lexisNexisUserAuditor) {
    super(lexisNexisUserAuditor);
    this.restTemplate = restTemplate;
  }

  @Override
  protected LexisNexisResponse doExchange(LexisNexisPayload payload) {
    return restTemplate.postForObject("/api/users", payload, LexisNexisResponse.class);
  }
}
```
```java
import org.hermi.shell.Messenger;
@Component
public class KafkaUserMessenger extends Messenger<ProducerRecord<String, String>, RecordMetadata> {

  private final KafkaTemplate<String, String> kafkaTemplate;

  @Autowired
  public KafkaUserMessenger(KafkaTemplate<String, String> kafkaTemplate) {
    super();
    this.kafkaTemplate = kafkaTemplate;
  }

  @Override
  protected RecordMetadata doPublish(ProducerRecord<String, String> payload) {
    return kafkaTemplate.send(payload).get().getRecordMetadata();
  }
}

```

> [!TIP]
> **Strategy for Vendor Replacement**: The Production Implementation is the binding point between the Domain Contract and a specific Vendor. If you need to replace or add a new vendor (e.g., swapping LexisNexis for Experian), simply implement a new implementation class following this pattern.

Production Implementation
```java
import org.hermi.shell.Client;
import org.hermi.shell.Mapper;

@Component
public class LexisNexisUserMapper implements Mapper<FindUserClient.Context, FindUserClient.Result, LexisNexisPayload, LexisNexisResponse> {

  @Override
  public LexisNexisPayload toPayload(FindUserClient.Context context) {
    return new LexisNexisPayload(context.ssn());
  }

  @Override
  public Result toResult(LexisNexisResponse result) {
    return new Result(result.getName(), result.getEmail());
  }
}

@Component
public class LexisNexisFindUserClient extends FindUserClient {

  private Client<LexisNexisPayload, LexisNexisResponse> client;
  private Mapper<FindUserClient.Context, FindUserClient.Result, LexisNexisPayload, LexisNexisResponse> mapper;

  @Autowired
  public LexisNexisFindUserClient(
      LexisNexisUserClient lexisNexisUserClient,
      LexisNexisUserMapper lexisNexisUserMapper) {
    this.client = lexisNexisUserClient;
    this.mapper = lexisNexisUserMapper;
  }

  @Override
  protected Result doFulfill(Context context) {
    LexisNexisPayload apiRequest = mapper.toPayload(context);
    LexisNexisResponse apiResponse = client.exchange(apiRequest);
    return mapper.toResult(apiResponse);
  }
}
```
```java
import org.hermi.shell.Mapper;

@Component
public class JpaUserMapper implements Mapper<SaveUserRepository.Context, SaveUserRepository.Result, UserEntity, UserEntity> {
  @Override
  public UserEntity toPayload(SaveUserRepository.Context context) {
    return new UserEntity(context.name(), context.email());
  }

  @Override
  public Result toResult(UserEntity entity) {
    return new Result(entity.getId());
  }
}

@Component
public class JpaSaveUserRepository extends SaveUserRepository {
  private final JpaUserRepository jpaRepository;
  private Mapper<SaveUserRepository.Context, SaveUserRepository.Result, UserEntity, UserEntity> mapper;

  @Autowired
  public JpaSaveUserRepository(
      JpaUserRepository jpaRepository, 
      JpaUserMapper jpaUserMapper) {
    this.jpaRepository = jpaRepository;
    this.mapper = jpaUserMapper;
  }

  @Override
  protected Result doFulfill(Context context) {
    UserEntity entity = mapper.toPayload(context);
    UserEntity savedEntity = jpaRepository.save(entity);
    return mapper.toResult(savedEntity);
  }
}
```
```java
@Component
public class KafkaUserMapper implements Mapper<NotifyUserFoundMessenger.Context, NotifyUserFoundMessenger.Result, ProducerRecord<String, String>, RecordMetadata> {
  @Override
  public ProducerRecord<String, String> toPayload(NotifyUserFoundMessenger.Context context) {
    return new ProducerRecord<>("user.notifications", context.message());
  }

  @Override
  public Result toResult(RecordMetadata result) {
    return new Result(result.toString());
  }
}

@Component
public class KafkaNotifyUserFoundMessenger extends NotifyUserFoundMessenger {

  private Messenger<ProducerRecord<String, String>, RecordMetadata> messenger;
  private Mapper<NotifyUserFoundMessenger.Context, NotifyUserFoundMessenger.Result, ProducerRecord<String, String>, RecordMetadata> mapper;

  @Autowired
  public KafkaNotifyUserFoundMessenger(
      KafkaUserMessenger kafkaUserMessenger,
      KafkaUserMapper kafkaUserMapper) {
    this.messenger = kafkaUserMessenger;
    this.mapper = kafkaUserMapper;
  }

  @Override
  protected Result doFulfill(Context context) {
    ProducerRecord<String, String> record = mapper.toPayload(context);
    RecordMetadata metadata = messenger.publish(record);
    return mapper.toResult(metadata);
  }
}
```

#### Step 10: Final Delivery (Entry Points)
Wire the production implementations into the appropriate entry point for your Shell. The exact mechanism depends on the chosen framework. In this Spring Boot example, a `@RestController` is used, with an intermediate `@Service` layer to support `@Transactional`. If no cross-cutting concerns are required, the `DefaultFindUserUseCase` can be wired directly into the entry point without a dedicated Service class. Other Shell implementations (e.g., Quarkus, CLI runners, message consumers, AI MCP servers) will differ in their wiring approach, but the Use Case core remains unchanged.

```java
@Service
@Transactional
public class FindUserService {
  private final FindUserUseCase findUserUseCase;

  @Autowired
  public FindUserService(LexisNexisFindUserClient client, 
                          JpaSaveUserRepository repo, 
                          KafkaNotifyUserFoundMessenger messenger) {
      // Instantiate the Use Case with production implementations
    this.findUserUseCase = new DefaultFindUserUseCase(client, repo, messenger);
  }

  public FindUserUseCase.Result findUser(FindUserUseCase.Context context) {
    return findUserUseCase.fulfill(context);
  }
}
```

```java
@RestController
@RequestMapping("/users")
public class FindUserController {
  private final FindUserService findUserService;

  @Autowired
  public FindUserController(FindUserService findUserService) {
    this.findUserService = findUserService;
  }

  @GetMapping
  public FindUserUseCase.Result findUser(@RequestBody FindUserUseCase.Context context) {
    return findUserService.findUser(context);
  }
}
```

Alternatively, for event-driven architectures, you can expose the Use Case via a message-driven entry point. In this example, a Spring `@KafkaListener` processes requests from an inbound topic by delegating to the `FindUserService`.

```java
public class Event {
  public String ssn;
}
```
```java
@Component
public class FindUserConsumerAuditor extends Auditor<Event, String>{
  //Save the record of other party to DB before convert them to use case context.
}
```
```java
import org.hermi.shell.Consumer;
@Component
public class FindUserConsumer extends Consumer<Event, String>{
  private final FindUserService findUserService;

  @Autowired
  public FindUserConsumer(FindUserService findUserService, FindUserConsumerAuditor findUserConsumerAuditor) {
    super(findUserConsumerAuditor);
    this.findUserService = findUserService;
  }

  @KafkaListener(topics = "user.find.requests", groupId = "user-service-group")
  public void onUserFound(Event event) {
    consume(event);
  }
  
  @Override
  protected String doConsume(Event event){
    FindUserUseCase.Context context = new FindUserUseCase.Context(event.ssn);
    FindUserUseCase.Result result = findUserService.findUser(context);
    return result.id;
  }
}
```


## 5. Naming Conventions

### The Core Logic: Functional Soul in an OOP Body
Strictly adhering to these naming rules is not just about aesthetics; it is about preserving the **Economic and Semantic Integrity** (as defined in Section 1) of the architecture.

- **Functional Soul**: Though implemented as Classes (to preserve type metadata for validation), every Client, Repository, and Messenger is a Function at heart. Every component is an **Intent** fulfilled through a single `fulfill()` entry point — the **Executor** machinery runs the lifecycle behind it.
- **Temporal Modeling**: We model the codebase after Time and Tense.
  - Action (Future/Present): Client, Repository, and Messenger reflect an Intention (e.g., Find, Save, Notify).
- **Just-In-Time (JIT) Discovery**: Contracts are never designed upfront based on "what the database can do." They are discovered exactly when the business logic reveals a specific need.

### 1. Phase 1: Use Case Layer (Core Logic)
Pure Java, technology-neutral business logic.

| Component | Naming Pattern | Example |
| :--- | :--- | :--- |
| **Project Structure** | `{project}-{action}-{resource}-use-case` | `cdn-find-user-use-case` |
| **Package Structure** | `{org}.{resource}.{action}.usecase` | `org.hermi.user.find.usecase` |
| **UseCase** | `{Action}{Resource}UseCase` | `FindUserUseCase` |
| **UseCase Implementation** | `Default{Action}{Resource}UseCase` | `DefaultFindUserUseCase` |
| **I/O: Client** | `{Action}{Resource}Client` | `FindUserClient` (Initiating Action) |
| **I/O: Repository** | `{Action}{Resource}Repository` | `SaveUserRepository` (Initiating Action) |
| **I/O: Messenger** | **`Notify{Fact}Messenger`** | `NotifyUserFoundMessenger` (Initiating Action) |
| **Inner Model** | `{Resource}` | `User` (Scoped specifically to the UseCase) |
| **Main Shell** | `{Action}{Resource}Main` | `FindUserMain` |
| **Local Implementation** | `{Local\|InMemory\|Console}{ContractName}` | `LocalFindUserClient`, `InMemorySaveUserRepository`, `ConsoleNotifyUserFoundMessenger` |

### 2. Phase 2: Shell Layer (Infrastructure)
Technology-specific implementations (e.g., Spring, JDBC, Kafka).

| Component | Naming Pattern | Example |
| :--- | :--- | :--- |
| **Project Structure** | `{project}-{framework}-{type}-shell` | `cdn-spring-boot-api-shell` |
| **Package Structure** | `{org}.{resource}.{action}.shell` | `org.hermi.user.find.shell` |
| **Production Implementation** | `{Tech\|Vendor}{ActualContractName}` | `JpaSaveUserRepository`, `KafkaNotifyUserFoundMessenger`, `LexisNexisFindUserClient` |
| **Entry Point** | `{Action}{Resource}{Type}` | `FindUserController`, `FindUserConsumer` |
| **Vendor Client** | `{Vendor}{Resource}Client` | `LexisNexisUserClient` |
| **Vendor Messenger** | `{Tech}{Resource}Messenger` | `KafkaUserMessenger` |
| **Vendor Repository** | `{Jpa}{Resource}Repository` | `JpaUserRepository` |
| **Mapper** | `{Vendor}{Resource}Mapper` | `LexisNexisUserMapper`, `JpaUserMapper`, `KafkaUserMapper` |
| **Auditor** | `{Vendor}{Resource}Auditor` | `LexisNexisUserAuditor`, `KafkaUserAuditor` |
| **Service** | `{Action}{Resource}Service` | `FindUserService` |

### 3. The Three Golden Rules

#### Rule 1: The Tense Integrity
Logic drives the tense. Every I/O component is an **Action** and MUST start with a Verb (Find, Save, Notify). Total execution is performed by a single `.fulfill()` method within a specific **Context**, yielding a definitive **Result**. 

#### Rule 2: Prefix Isolation
The Core is pure; the Shell is tech-heavy. Any class containing infrastructure (JDBC, Kafka, etc.) MUST have the technology name as its very first word. No prefix means Pure Java.

#### Rule 3: Single Action Prophecy
If you need a new action, you define a new class. Avoid "Utility", "Manager", or "Service" classes that group multiple unrelated behaviors.


## 6. Validation Rules

To protect the system, validation is restricted strictly to data crossing the boundary from outside our team. This includes:
1. Data entering Use Cases or Handlers from upstream clients/controllers.
2. Data entering our boundary from third-party external vendors via Shell Client responses.

Internal components and abstractions (such as Use Case Client/Repository/Messenger contracts, Repositories, and Messengers) do not require auto-validation.

> [!NOTE]
> **Validation Philosophy**: In the Hermi Framework, backend input validation acts as a strict contract enforcement for data entering from outside our team. If a validation error is triggered, it serves as an explicit signal to the upstream developer/external vendor interface that the incoming data is missing necessary structure or validation. By failing fast, the framework ensures protocol integrity at all ingress boundaries.

| Boundary | Interface | Requirement |
| :--- | :--- | :--- |
| **Entering Use Case** | `UseCase.Context` | Jakarta Bean Validation constraints (Mandatory) |
| **Entering Shell (from Vendor)** | `Client.Result` (in `hermi-shell`) | Jakarta Bean Validation constraints (Mandatory) |
| **Internal** | `Client`/`Repository`/`Messenger` (in `hermi-usecase`), `Repository`/`Messenger` (in `hermi-shell`) | Jakarta Bean Validation constraints (Optional) |


## 7. Project Structure

A pure Java Use Case model coupled with a Framework Shell model dictates a robust multi-module project layout. By breaking the project into strictly separated modules, you physically prevent infrastructure libraries from leaking into business domains.

```text
hermi-user (Parent)
├── pom.xml
│
├── use-cases/hermi-find-user-usecase (Phase 1 Layer: Pure Java)
│   ├── pom.xml
│   ├── src/main/java/org/hermi/user/find/usecase
│   │   ├── FindUserUseCase.java                      (Use Case Contract)
│   │   ├── DefaultFindUserUseCase.java               (Use Case Implementation)
│   │   ├── User.java                                 (Scoped Domain Model)
│   │   ├── FindUserClient.java                       (I/O Contract)
│   │   ├── SaveUserRepository.java                   (I/O Contract)
│   │   └── NotifyUserFoundMessenger.java             (I/O Contract)
│   ├── src/test/java/org/hermi/user/find/usecase
│   │   ├── UserUnitTest.java                         (User Test)
│   │   ├── FindUserUseCaseComponentTest.java         (Use Case Component Test)
│   │   └── FindUserUseCaseUnitTest.java              (Use Case Unit Test)
│   └── src/test/java/org/hermi/user/find/shell
│       ├── FindUserMain.java                         (Main Shell Runner)
│       ├── LocalFindUserClient.java                  (Local Adapter)
│       ├── InMemorySaveUserRepository.java           (Local Adapter)
│       └── ConsoleNotifyUserFoundMessenger.java      (Local Adapter)
│
└── hermi-spring-shell (Phase 2 Layer: Framework)
    ├── pom.xml
    ├── src/main/java/org/hermi/user/shared/jpa
    │   ├── UserEntity.java                           (Spring Data Entity)
    │   └── JpaUserRepository.java                    (Spring Data JPA Repository)   │
    └── src/main/java/org/hermi/user/find/shell
        ├── FindUserController.java                   (Spring RestController)
        ├── FindUserConsumer.java                     (Spring KafkaConsumer)
        ├── FindUserService.java                      (Spring Transactional Service)
        ├── client/ln
        │    ├── LexisNexisFindUserClient.java        (Production Implementation)
        │    ├── LexisNexisUserMapper.java            (Vendor Mapper)
        │    ├── LexisNexisUserAuditor.java           (Vendor Auditor)
        │    └── LexisNexisUserClient.java            (Vendor Client)
        ├── repository
        │    ├── JpaSaveUserRepository.java           (Production Implementation)
        │    └── JpaUserMapper.java                   (Vendor Mapper)
        └── messenger
            ├── KafkaNotifyUserFoundMessenger.java    (Production Implementation)
            ├── KafkaUserMapper.java                  (Vendor Mapper)
            └── KafkaUserMessenger.java               (Vendor Messenger)
```
```text
hermi-user (Single Module Project)
├── pom.xml                                           (Single Project POM)
│
├── src/main/java
│   ├── org/hermi/user/shared/jpa
│   │   ├── UserEntity.java                           (Spring Data Entity)
│   │   └── JpaUserRepository.java                    (Spring Data JPA Repository)
│   │
│   └── org/hermi/user/find
│       ├── usecase                                   (Phase 1 Layer: Pure Java Core & Contracts)
│       │   ├── FindUserUseCase.java                  (Use Case Contract)
│       │   ├── DefaultFindUserUseCase.java           (Use Case Implementation)
│       │   ├── User.java                             (Scoped Domain Model)
│       │   ├── FindUserClient.java                   (I/O Contract)
│       │   ├── SaveUserRepository.java               (I/O Contract)
│       │   └── NotifyUserFoundMessenger.java         (I/O Contract)
│       │
│       └── shell                                     (Phase 2 Layer: Framework & Infrastructure Adapters)
│           ├── FindUserController.java               (Spring RestController)
│           ├── FindUserConsumer.java                 (Spring KafkaConsumer)
│           ├── FindUserService.java                  (Spring Transactional Service)
│           ├── client/ln
│           │   ├── LexisNexisFindUserClient.java     (Production Adapter Implementation)
│           │   ├── LexisNexisUserMapper.java         (Vendor Mapper)
│           │   ├── LexisNexisUserAuditor.java        (Vendor Auditor)
│           │   └── LexisNexisUserClient.java         (Vendor HTTP Client)
│           ├── repository
│           │   ├── JpaSaveUserRepository.java        (Production Adapter Implementation)
│           │   └── JpaUserMapper.java                (Spring Data JPA Repository)
│           └── messenger
│               ├── KafkaNotifyUserFoundMessenger.java (Production Adapter Implementation)
│               ├── KafkaUserMapper.java              (Vendor Mapper)
│               └── KafkaUserMessenger.java           (Spring Kafka Client)
│
└── src/test/java
    └── org/hermi/user/find
        ├── usecase                                   (Phase 1 Unit & Component Tests)
        │   ├── UserUnitTest.java                     (User Test)
        │   ├── FindUserUseCaseComponentTest.java     (Use Case Component Test)
        │   └── FindUserUseCaseUnitTest.java          (Use Case Unit Test)
        │
        └── shell                                     (Phase 1 Local Test Harness & Adapters)
            ├── FindUserMain.java                     (Main Shell Runner)
            ├── LocalFindUserClient.java              (Local In-Memory Adapter)
            ├── InMemorySaveUserRepository.java       (Local Map Adapter)
            └── ConsoleNotifyUserFoundMessenger.java  (Console Output Adapter)
```

Class Diagram
```mermaid
graph TD
    %% Main Shell
    S_Main[FindUserMain] -->|fulfills| U_UseCase

    %% JUnit Shell
    S_JUnit[FindUserTest] -->|verifies logic| U_UseCase
    
    %% API Shell
    S_Api[FindUserController] -->|handles request| U_UseCase

    %% Consumer Shell
    S_Consumer[FindUserConsumer] -->|handles event| U_UseCase

    %% AI Shell
    S_Ai[FindUserMcp] -->|handles AI request| U_UseCase

    %% CLI Shell
    S_Cli[FindUserCli] -->|handles command| U_UseCase

    %% Use Case Interface -> Default Implementation
    U_UseCase[FindUserUseCase] -->|implemented by| U_Default[DefaultFindUserUseCase]
    
    %% Default Implementation -> Contracts
    U_Default -->|requests external data| U_Client[FindUserClient]
    U_Default -->|requests persistence| U_Repo[SaveUserRepository]
    U_Default -->|requests notification| U_Messenger[NotifyUserFoundMessenger]

    %% Local Implementations
    U_Client -->|local implementation| A_LocalClient[LocalFindUserClient]
    U_Repo -->|local implementation| A_LocalRepo[InMemorySaveUserRepository]
    U_Messenger -->|local implementation| A_LocalMessenger[ConsoleNotifyUserFoundMessenger]

    %% Production Implementations
    U_Client -->|production implementation| A_ProdClient[LexisNexisFindUserClient]
    A_ProdClient -->|uses| A_VendorClient[LexisNexisUserClient]
    A_ProdClient -->|uses| A_VendorMapper[LexisNexisUserMapper]
    A_VendorClient -->|uses| A_ClientAuditor[LexisNexisUserAuditor]

    U_Repo -->|production implementation| A_ProdRepo[JpaSaveUserRepository]
    A_ProdRepo -->|uses| A_VendorRepo[JpaUserRepository]
    A_ProdRepo -->|uses| A_RepoMapper[JpaUserMapper]

    U_Messenger -->|production implementation| A_ProdMessenger[KafkaNotifyUserFoundMessenger]
    A_ProdMessenger -->|uses| A_VendorMessenger[KafkaUserMessenger]
    A_ProdMessenger -->|uses| A_MessengerMapper[KafkaUserMapper]
    A_VendorMessenger -->|uses| A_MessengerAuditor[NoopAuditor]

    %% Styling
    classDef s_local fill:#FFFFFF,color:#000000,stroke:#000000,stroke-width:1px
    classDef s_api fill:#4E8F2F,color:#FFFFFF,stroke:#2F5A1C,stroke-width:1.5px
    classDef s_other fill:#2E6A24,color:#FFFFFF,stroke:#1B3F15,stroke-width:1.5px
    classDef core fill:#FFFFFF,color:#000000,stroke:#000000,stroke-width:1px

    %% Assign classes
    class S_Main,A_LocalClient,A_LocalRepo,A_LocalMessenger s_local
    class S_Api s_api
    class S_Consumer,S_Ai,S_Cli s_other
    class S_JUnit core
    class U_UseCase,U_Default,U_Client,U_Repo,U_Messenger core
    class A_ProdClient,A_ProdRepo,A_ProdMessenger s_api
    class A_VendorClient,A_VendorRepo,A_VendorMessenger s_api
    class A_VendorMapper,A_RepoMapper,A_MessengerMapper s_api
    class A_ClientAuditor,A_MessengerAuditor s_api
```
