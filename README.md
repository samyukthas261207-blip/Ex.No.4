# EXPERIMENT 4: GENERATE AND EVALUATE DIFFERENT PROMPT PATTERNS
## NAME:SAMYUKTHA.S

## REG.NO:21225040363

## DATE:09-12-2026
## 1. AIM

To implement and evaluate different prompt engineering techniques such as Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting using engineering case studies. To compare their outputs based on reasoning, correctness, and token usage.

## 2. INTRODUCTION

Prompt Engineering is the process of designing effective instructions or questions to obtain accurate and useful responses from Artificial Intelligence models. Different prompt patterns help improve the quality, accuracy, and reasoning ability of AI-generated outputs.

In this experiment, seven different prompting techniques are implemented using a Smart Irrigation System as an engineering case study.

## 3. TYPES OF PROMPTING AND THEIR DEFINITIONS

### 1. Zero-shot Prompting

**Definition:**

Zero-shot prompting is a technique in which an AI model is given a direct instruction without providing any examples. The model generates an answer using its existing knowledge.

**Example Prompt:**

"Explain how a smart irrigation system works and how it saves water."

**Prompt Executed:**

"Explain how a smart irrigation system uses soil moisture sensors to control water supply to agricultural fields."

**Output:**

A smart irrigation system uses soil moisture sensors to measure the water content in the soil. When the moisture level falls below a predefined threshold, the controller activates the water pump. When sufficient moisture is reached, the pump is automatically switched off. This reduces water wastage and improves crop growth.

**Observation:**

The model generated a relevant answer without requiring any examples. It was simple and quick but provided limited technical details.

---

### 2. Few-shot Prompting

**Definition:**

Few-shot prompting is a technique in which a model is provided with a few examples before receiving the actual task. These examples help the model understand the expected output format and pattern.

**Example Prompt:**

"Example 1:
Input: Soil moisture is 20%.
Output: Turn ON the water pump.

Example 2:
Input: Soil moisture is 70%.
Output: Turn OFF the water pump.

Now determine the action for soil moisture of 15%."

**Prompt Executed:**

"Follow the given examples:

Example 1:
Moisture = 20% → Pump ON.

Example 2:
Moisture = 75% → Pump OFF.

Example 3:
Moisture = 35% → Pump ON.

Now predict the pump action when soil moisture is 15%. Maintain the same output format."

**Output:**

Input: Soil Moisture = 15%

Output: Turn ON the water pump.

Reason: The moisture level is below the required threshold.

**Observation:**

The model followed the given examples and generated the expected output format. It improved consistency and reduced ambiguity.

---

### 3. Chain of Thought Prompting

**Definition:**

Chain of Thought prompting encourages an AI model to solve a problem through a sequence of logical steps before producing the final answer. It is useful for solving complex engineering problems.

**Example Prompt:**

"Analyze the soil moisture level, compare it with the required threshold, and determine whether irrigation is necessary. Provide a brief explanation of the decision."

**Prompt Executed:**

"A smart irrigation system has a soil moisture level of 18%. The minimum required moisture level is 40%.

Analyze the situation step by step and determine whether the water pump should be ON or OFF. Provide a short explanation and final result."

**Output:**

1. Current soil moisture = 18%.
2. Required moisture level = 40%.
3. The current moisture is below the required level.
4. Therefore, irrigation is necessary.

Final Result: Turn ON the water pump.

**Observation:**

The model provided a logical sequence of calculations and a clear conclusion. It was useful for understanding the decision-making process.

---

### 4. Persona Pattern

**Definition:**

Persona prompting is a technique in which the AI model is assigned a specific role or identity. This helps generate responses according to the knowledge and responsibilities of that role.

**Example Prompt:**

"Act as an agricultural engineer and explain the importance of smart irrigation."

**Prompt Executed:**

"Act as an experienced agricultural engineer. Design a basic smart irrigation system using soil moisture sensors, a microcontroller, and a water pump. Explain its working and advantages in simple technical language."

**Output:**

As an agricultural engineer, I recommend a smart irrigation system consisting of:

1. Soil Moisture Sensor – Measures the water content in the soil.
2. Microcontroller – Processes the sensor readings.
3. Water Pump – Supplies water to the agricultural field.
4. Power Supply – Provides electrical energy to the system.

Working:

The sensor continuously measures soil moisture. The microcontroller compares the measured value with the predefined threshold. If the moisture level is low, the pump is activated. Otherwise, the pump remains OFF.

Advantages:
- Reduces water wastage.
- Saves human effort.
- Improves irrigation efficiency.
- Supports automatic farming.

**Observation:**

The model generated a structured technical response according to the assigned engineering role. It was useful for obtaining domain-specific explanations.

---

### 5. Reverse Prompting

**Definition:**

Reverse prompting is a technique in which the AI model is asked to generate or improve a suitable prompt based on a given objective or desired output. The generated prompt can then be used to obtain a better response.

**Example Prompt:**

"I want to develop a smart irrigation system. Generate an effective prompt that can be used to obtain a complete technical design."

**Prompt Executed:**

"I want to develop an automatic smart irrigation system for agricultural fields using IoT technology. First, generate a detailed and effective AI prompt that covers the components, working process, sensor integration, control logic, and water-saving benefits."

**Output:**

Generated Prompt:

"Act as an IoT engineering expert and design an automatic smart irrigation system for agricultural fields. Include the following:

1. Required hardware components.
2. Soil moisture sensor integration.
3. Microcontroller operation.
4. Automatic water pump control.
5. System working process.
6. Advantages and applications.

Explain the design in simple technical language."

**Observation:**

The model generated a structured prompt based on the given objective. It helped convert a general idea into a more detailed instruction.

---

### 6. Graph Prompting

**Definition:**

Graph prompting is a technique in which information is represented through nodes and relationships (edges). It helps the AI model understand the connections between different components of a system.

**Example Prompt:**

"Represent the working process of a smart irrigation system as a graph showing the relationship between sensors, controllers, pumps, and agricultural fields."

**Prompt Executed:**

"Create a graph-based representation of a smart irrigation system using the following components:

Soil Moisture Sensor → Microcontroller → Decision Making → Water Pump → Agricultural Field.

Explain the relationship between each component and describe the complete working process."

**Output:**

Graph Representation:

Soil Moisture Sensor → Microcontroller → Decision Making → Water Pump → Agricultural Field

Explanation:

1. Soil Moisture Sensor collects moisture information.
2. Microcontroller receives and processes sensor data.
3. Decision Making compares moisture with the required threshold.
4. Water Pump supplies water when the moisture level is low.
5. Agricultural Field receives the required water supply.

**Observation:**

The model represented the system using connected components. It helped understand the relationship and flow of information between different parts.

---

### 7. Active Prompting

**Definition:**

Active prompting is a technique in which the AI model identifies missing information or uncertainty and asks relevant questions before generating the final response. It improves the accuracy of the generated answer.

**Example Prompt:**

"Help me design a smart irrigation system. Ask me the necessary questions about the agricultural field, soil moisture level, and water requirements before suggesting a design."

**Prompt Executed:**

"Design a smart irrigation system for an agricultural field. Before providing the final design, ask me three important questions about the field size, crop type, and soil moisture requirements. Use my answers to suggest a suitable system."

**Output:**

The model asks the following questions:

1. What is the size of the agricultural field?
2. Which type of crop is being cultivated?
3. What is the required soil moisture level?

After receiving the answers, the model can suggest suitable sensors, a controller, pump capacity, and irrigation logic.

**Observation:**

The model identified missing information and requested clarification before providing a final solution. It helped produce more relevant and accurate recommendations.

---

## 4. COMPARISON TABLE OF DIFFERENT PROMPT TYPES

| Prompt Type | Prompt | Output | Observation |
|---|---|---|---|
| Zero-shot | Explain smart irrigation using soil moisture sensors. | Direct explanation of automatic irrigation. | Simple and quick response. |
| Few-shot | Predict pump action using given moisture examples. | Pump ON for 15% moisture. | Follows examples and output format. |
| Chain of Thought | Analyze 18% moisture against a 40% threshold. | Pump ON with logical explanation. | Provides structured reasoning. |
| Persona Pattern | Act as an agricultural engineer and design a system. | Technical design with components and working. | Produces role-based responses. |
| Reverse Prompting | Generate an effective prompt for smart irrigation design. | A detailed prompt with design requirements. | Improves prompt quality. |
| Graph Prompting | Represent system components and relationships as a graph. | Connected sequence of system components. | Shows relationships clearly. |
| Active Prompting | Ask questions before designing the irrigation system. | Questions about field, crop, and moisture. | Reduces missing information. |

## 5. COMPARISON BASED ON PURPOSE AND DEMERITS

| Prompt Type | Main Purpose | Demerits |
|---|---|---|
| Zero-shot | Generate direct answers without examples. | May produce general or incomplete answers. |
| Few-shot | Improve output using examples. | Requires suitable examples. |
| Chain of Thought | Improve logical problem-solving. | Can produce lengthy or incorrect reasoning explanations. |
| Persona Pattern | Generate role-based responses. | Assigned roles do not guarantee expert-level correctness. |
| Reverse Prompting | Generate or improve prompts. | Generated prompts may require further modification. |
| Graph Prompting | Understand relationships between components. | Complex relationships may be difficult to represent correctly. |
| Active Prompting | Collect missing information before answering. | Requires additional interaction and time. |

## 6. COMPARISON OF OUTPUTS IN DIFFERENT AI TOOLS

The following table provides representative examples of how the same seven prompt patterns may be handled by three popular AI tools.

| Prompt Type | ChatGPT, Claude and Gemini Outputs | Overall Review |
|---|---|---|
| Zero-shot | ChatGPT: Direct explanation of sensor-based irrigation. Claude: Clear descriptive explanation. Gemini: Short explanation of automatic water control. | All three can answer direct instructions effectively. |
| Few-shot | ChatGPT: Predicts pump ON based on examples. Claude: Follows the given pattern. Gemini: Produces the expected input-output format. | All three can learn simple patterns from examples. |
| Chain of Thought | ChatGPT: Gives a structured decision summary. Claude: Explains the comparison clearly. Gemini: Provides an organized solution. | Useful for logical engineering problems, but correctness must be checked. |
| Persona Pattern | ChatGPT: Gives a technical design. Claude: Provides a detailed engineering explanation. Gemini: Gives a structured component description. | Helps generate responses according to the assigned role. |
| Reverse Prompting | ChatGPT: Generates a detailed design prompt. Claude: Suggests a well-structured prompt. Gemini: Creates an instruction with key requirements. | Useful for improving prompt quality and clarity. |
| Graph Prompting | ChatGPT: Shows component relationships. Claude: Explains connections between components. Gemini: Provides a structured flow representation. | Useful for understanding system architecture and relationships. |
| Active Prompting | ChatGPT: Asks about field size and crop type. Claude: Requests additional system requirements. Gemini: Identifies missing design information. | Improves responses by collecting additional information. |

**Note:** This is a qualitative illustrative comparison, not a measured benchmark. Actual outputs may vary depending on model versions, settings, and exact prompts.

## 7. EVALUATION PARAMETERS

The different prompt patterns can be evaluated using the following parameters:

| Evaluation Parameter | Description |
|---|---|
| Reasoning | Measures how logically and clearly the model explains the problem. |
| Correctness | Checks whether the generated output is factually and technically correct. |
| Token Usage | Measures the number of tokens required to generate the response. |

## 8. FINAL COMPARISON TABLE

| Prompt Type | Reasoning | Correctness | Token Usage |
|---|---|---|---|
| Zero-shot | Basic | Depends on prompt clarity | Low |
| Few-shot | Moderate | Good for demonstrated patterns | Medium |
| Chain of Thought | Detailed | Depends on logical accuracy | High |
| Persona Pattern | Context-based | Depends on domain knowledge | Medium |
| Reverse Prompting | Prompt-focused | Depends on generated prompt quality | Medium |
| Graph Prompting | Relationship-based | Depends on correct connections | Medium |
| Active Prompting | Context-aware | Improves with additional information | High |

**Note:** Token usage is a qualitative estimate. Actual token counts depend on the model, prompt length, and response length.

## 9. RESULT

Thus, the seven prompt engineering techniques namely Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting were studied and implemented using a Smart Irrigation System case study.

Their outputs were compared based on reasoning, correctness, and token usage. Each prompting technique has its own advantages and limitations depending on the application.

The experiment demonstrates that selecting an appropriate prompt pattern helps improve the quality, clarity, and usefulness of AI-generated responses in engineering applications.
