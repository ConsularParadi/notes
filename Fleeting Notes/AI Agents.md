---
tags:
  - ai/gen
---
```mermaid
graph LR
id1([Query])-->id2[Plan/Think]-->id3[Act]-->id4[Observe]
id4-->id5{Output}
id4-->id2
```
**Intelligent Decision Making**: in comparison to RAG where the LLM is only called once while generating response, in agentic workflow LLM takes an active role and makes decisions about the relevance and accuracy of the retrieved data.
The model uses its language understanding capabilities to understand query and plan its actions for better response, such as accessing the relevant database.

```mermaid
---
title: "Vacation Days"
---
graph LR
id1([Query])
subgraph RAG
id2[Search DB]
id3[Generate Context]
end
subgraph AGENT
id4[Generate Seach Query for DB]
id5[Generate Context]
end
id6{Output}
id1-->id2
id1-->id4
id2-->id3
id3-->id6
id4-- fetch data from db -->id5
id5-->id6
```

#### Failsafe
- If query asked is completely out of field, a custom response can be given to the user. Similar to `404 Not Found`.

#### How it works

1. LLM handles the control logic (similar to how a human creates a program).
2. Makes the system modular (`Compound system >> Fine-tuned model`). 
3. Can easily adapt to more dynamic and complex systems.
4. LLM agent can **plan**, **reason** about it, **act** and **access memory**.
5. An autonomous approach to problem solving with observation on results from actions.

```md title:Temp
**Intelligent Decision Making**

In comparison to RAG (Retrieval-Augmented Generation), where the LLM is only called once while generating a response, an agentic workflow enables the LLM to take an **active role** in decision-making. The model evaluates the **relevance and accuracy** of the retrieved data, plans its next steps, and acts accordingly.

Instead of simply retrieving data and responding, the **LLM plans actions dynamically** for a more effective response—such as generating refined search queries or selecting the most relevant database.

---

### Agentic Workflow vs. RAG

#### **Agentic Workflow Execution**

The agentic workflow follows an iterative process of thinking, acting, and observing the results before making a final decision.

**Process Flow:**

![Agentic Workflow](https://chatgpt.com/c/agentic_workflow.png)

1. **Query**: User asks a question.
    
2. **Plan/Think**: LLM analyzes the query and formulates a strategy.
    
3. **Act**: Executes an action (e.g., fetching data, running a command).
    
4. **Observe**: Evaluates the response from the system.
    
5. **Decision**:
    
    - If the result is satisfactory, return the output.
        
    - Otherwise, refine the approach and retry.
        

---

#### **Comparison: RAG vs. Agentic Workflow**

Both methods retrieve information but handle it differently:

**Visualization:**

![RAG vs. Agentic Workflow](https://chatgpt.com/c/rag_vs_agentic.png)

1. **RAG (Retrieval-Augmented Generation):**
    
    - **User query → Search database → Retrieve context → Generate response.**
        
    - LLM only works **once** when producing the final output.
        
2. **Agentic Workflow:**
    
    - **User query → Generate refined search → Retrieve & refine context → Generate response.**
        
    - LLM **iteratively refines** the search and adjusts the response dynamically.
        

---

### **Failsafe Mechanism**

A **failsafe system** ensures the workflow can handle unexpected scenarios:

- If a query is **irrelevant** or outside the model’s knowledge, a predefined fallback response (e.g., `404 Not Found`) is provided.
    
- This prevents the system from generating misleading or inaccurate responses.
    

---

### **Key Benefits of Agentic Workflows**

1. **LLM handles control logic** (similar to how a human writes a program).
    
2. **Modular system** – Composable components are preferred over a single fine-tuned model.
    
3. **Adaptive to dynamic systems** – Can be applied to evolving environments like Kubernetes diagnosis, where troubleshooting requires multiple steps.
    
4. **Cognitive Abilities** – The LLM can **plan**, **reason**, **act**, and **access memory** as needed.
    
5. **Autonomous Problem Solving** – It evaluates results, refines approaches, and iterates to find solutions.
    

This approach is highly beneficial for complex, multi-step tasks such as **Kubernetes issue diagnosis and resolution**, where problems require **continuous adaptation and decision-making**.
```
