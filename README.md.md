### Temporal Dependency Impact Analyzer
(Java and Python Environment)
Goal: Track changes between repositories (Max 2 -3) with multiple modules inside each. 
#### Important Note (Architecture)
Hybrid Solution: 
	Design a unified graph schema with different language parsers.
	Both parsers emit same data structure irrespective of the language built.
#### Probable Outline for the Project (Refer to [[Repository and TDIA Architecture Manual Simplified]])
Phase Zero: 
	Create dummy sandbox with two separate but interlinked projects.
	Build basic parser to extract dependencies like class and method names.
	Create a storage using graphs and understand how nodes interact. 
	_Define the unique identifier for a node._ In a single codebase, a class identifier is its fully qualified name (`com.example.service.UserService`). But across time, `UserService` in commit `A` might be different from commit `B`. You need to decide if your nodes will be bound to specific Git commit hashes or tracking a living "main" branch.
Phase One:
	Create parsers for build files like .xml, .gradle, .toml to extract coordinates of the dependencies and internal module to module dependencies.
Phase Two:
	Create parsers for the microscopic details using AST or ASM/Bytecode Analysis (This is for Java).
	Write rules for annotations.
Phase Three:
	Build graphs for storing the dependencies.
#### Probable Research Needed for the Project
How does Neo4J's cypher handle **merge** statements?
How does AST represents code structures?
Look into **OpenAPI/Swagger specs** or shared network contracts. If Repo A calls an endpoint `/api/v1/users`, and Repo B defines that endpoint, your graph engine must match those string keys to draw an edge across the two repositories.
#### Probable Conflicts between Modules, Projects and Repository
Research: 
	API Contract Breaking Change
	Semantic Version Mismatch
	Hidden Circular Dependencies
	Spring Context Shadowing
	Type Erasure & Dynamic Typing
		How to bridge Java’s strict static types with Python’s dynamic type inference.
		If a Python microservice returns a JSON payload `{"id": 101, "status": "active"}`, and your Java Spring service maps this to a POJO (Plain Old Java Object) using Jackson ObjectMapper, your graph needs an abstract way to say `PythonAttribute(status) -> mapsTo -> JavaField(status)`.
	Maven's Conflict Resolution Mathematics\
		Nearest Wins Strategy.
		When a Diamond Dependency occurs, Maven resolves conflicts deterministically by choosing the dependency that is _closest_ to the root of the project tree. You must research this algorithm so your Phase One parser mimics Maven's exact choice, allowing your graph to accurately predict which version of a library will actually load at runtime.
#### Mathematics Injection
This is to exclude the use of any ML for analyzing the graph. 
Graph Theory and Discrete Mathematics is a better choice.
	Directed Acyclic Graphs and Cycles - Tarjan's Strongly connected components algorithm or Kosaraju's Algorithm
	Graph Traversals and Impact Scoring 
		Transitive Closure or Breadth-First Search (BFS) - the exact subgraph of all downstream nodes affected by a single upstream mutation
		Assign weights to edges based on relationship types
#### Critical Architecture Additions (Temporal & Git)
 **The Commit Anchor:** Decide how to version nodes. (Recommendation: Node IDs should follow the format `repo:commit:module:package:class:method` to ensure temporal uniqueness).
 **Ingestion Layer:** Build a utility in Spring Boot to download/clone target repositories dynamically into a sandboxed directory for parsing.

#### Advanced Mathematical Patterns (No-AI)
**Adjacency Matrix Topology:** Track change propagation density using Matrix exponentiation ($A^k$) to discover hidden deep-coupling paths between remote modules.
**Maven "Nearest Wins" Simulation:** Write a deterministic tree-depth calculator in Phase One to accurately predict which jar version Maven throws out during a Diamond Conflict.

#### The Network Boundary Challenge
 **Contract Serialization Tracking:** Research how data types transform across the wire (e.g., Python Dict/JSON string representation to Java Jackson/Gson POJO mapping) to ensure edge continuity across languages.