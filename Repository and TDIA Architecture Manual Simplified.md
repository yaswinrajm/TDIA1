Please read through [[Repository Manual]]
### Phase Build Guide
#### Phase Zero: The Sandbox & Manual Wiring
**Goal:** Prove that we can visualize relationships inside a graph database.
- **Step 0.1 [Shared]:** Create `tdia-sandbox-ecosystem`. Write a tiny Java service (`OrderService`) that makes a mock HTTP call to a tiny Python service (`PaymentService`).
- **Step 0.2 [Java Engine]:** Set up Spring Boot and start a local Neo4j database instance.
- **Step 0.3 [Java Engine]:** Manually write a few database inputs to create a node for `OrderService`, a node for `PaymentService`, and a line (`RETURNS_DATA_TO`) connecting them to make sure Neo4j visualizes it properly.
#### Phase Two: Micro Parsing (Deep-Dive into Code)
**Goal:** Scan the actual lines of code to map out specific methods and functions.
- **Step 2.1 [Java Engine]:** Integrate **JavaParser**. Write a parser that opens `.java` files, extracts class names and method signatures, and finds Spring annotations like `@Autowired` or `@RestController`.
- **Step 2.2 [Python Extractor]:** Use Python's native `ast` library to scan `.py` files. Extract all function names, function arguments, and internal module imports.
- **Step 2.3 [The JSON Contract Exchange]:**
    - _The Rule:_ The Python extractor must convert its data into a clean text file formatted exactly like the Java engine expects (a standardized JSON template).
    - _The Delivery:_ The Python script saves this JSON file into a specific target folder, which the Java engine automatically reads and saves into Neo4j.

#### Phase Three: The Math Analytics Engine
**Goal:** Use pure math algorithms to calculate breaking changes and tracking.
- **Step 3.1 [Java Engine]:** Combine the internal Java maps and the incoming Python JSON maps inside Neo4j. Match up network API strings (e.g., if Java calls `/process-payment` and Python defines `/process-payment`, draw a cross-language line between them).
- **Step 3.2 [Java Engine]:** Implement **Tarjan's Algorithm** to flag circular dependencies across projects.
- **Step 3.3 [Java Engine]:** Implement a **Breadth-First Search (BFS)** or **Matrix Multiplier** routine. If a user marks a specific method as "Changed," trace backwards through the graph to instantly flag every downstream class or file in both languages that will break because of that change.