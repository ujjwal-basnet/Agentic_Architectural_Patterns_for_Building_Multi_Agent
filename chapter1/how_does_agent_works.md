## How an agent works (core modules)

### 1) Goals, objective/target state  
Defines what “success” looks like and what the agent is optimizing for.  
e.g., “recommend best product under ₹X”, “complete checkout”.

### 2) Sense (state observation)  
Collects the current state + context the agent needs to decide. This is the input/context layer.  
Sources: APIs, DB connections, file/web inputs, sensors, logs.  
Example: read user message → query SQL inventory → pull product metadata → fetch user profile/session state.

### 3) Reason, decision/inference  
Interprets the sensed context, applies constraints, and decides what to do next.  
e.g., LLM/classifier chooses: RAG vs SQL vs tool-call; validates constraints.

### 4) Plan, step decomposition  
Turns the goal into an executable sequence (task breakdown + ordering), including checks/branches if needed.  
e.g., (1) get candidates, (2) filter by stock/price, (3) rank, (4) explain.

### 5) Act, tool execution  
Runs the planned steps by invoking tools/APIs and producing outputs that affect the environment.  
e.g., call `add_to_cart()`, `place_order()`, `generate_image()`, `post_to_social()`.

### 6) Memory, persistence/state  
Stores useful state/history so decisions can use past context (short-term + long-term).  
e.g., chat history, user prefs, embeddings store, past actions, cached results.

### 7) Coordinate (multi-agent), comms/sync  
Shares info + aligns work across agents (handoffs, delegation, shared memory, protocols).  
e.g., planner ↔ retriever ↔ executor via messages/shared memory (A2A).
