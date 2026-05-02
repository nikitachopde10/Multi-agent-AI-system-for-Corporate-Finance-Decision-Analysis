# 🚀 Multi-Agent Corporate Finance Decision Analysis System

A powerful, production-ready **multi-agent AI system** that performs deep **corporate finance decision analysis** using LangGraph and OpenAI. Designed to mirror real-world finance workflows, it delivers **scenario-driven insights** through clean, structured Markdown outputs.

---

## ✨ Key Features

🔹 **Multi-Agent Intelligence**
8 specialized agents collaborate to simulate real finance decision-making workflows

🔹 **Decision-Type Aware**
5 tailored decision frameworks with custom metrics, prompts, and sensitivities

🔹 **Scenario Modeling**
Analyze **Downside / Base / Upside** cases for robust decision-making

🔹 **Structured Outputs Only**
📊 Clean Markdown tables — no vague narrative dumps

🔹 **LangSmith Integration**
Full tracing for debugging, observability, and optimization

🔹 **Type-Safe Architecture**
Strict TypeScript with strong typing across the system

🔹 **Resilient Error Handling**
Graceful degradation + transparent error reporting

---

## 🧠 System Architecture

```text
Start Node (Validation)
    ↓
Strategy/Fundamentals Node (Define what matters)
    ↓
Risk Node - Assumption Challenge (Eliminate false precision)
    ↓
Finance Lead Node (Lock assumptions)
    ↓
Financial Modeling Node (Translate to metrics)
    ↓
Risk Node - Stress Testing (Reveal drivers)
    ↓
Decision/Integration Node (Make recommendation)
    ↓
Completion Node (Generate final file)
```

---

## ⚙️ Prerequisites

* 🟢 Node.js 20+ (LTS recommended)
* 📦 npm
* 🔑 OpenAI API Key

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Corporate-Financial-Analysis-Agent
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

⚠️ The `.env` file is **not auto-created** for security reasons.

👉 See `SETUP.md` for full setup instructions.

---

### 🔍 Optional: Enable LangSmith Tracing

```env
LANGCHAIN_API_KEY=your_langsmith_api_key_here
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=corporate-finance-analysis
```

---

## 🛠 Configuration

Modify `config.json` to customize:

* Scenario labels (Downside / Base / Upside)
* Required metrics
* Sensitivity ranges
* OpenAI model settings (`gpt-4o` default)
* Output paths and naming

📌 Decision-specific behavior lives in:

```
src/decision-config.ts
```

---

## ▶️ Usage

All **3 arguments are required**.

### Basic Run

```bash
npm run build
npm start -- "<business_problem>" "<strategic_objective>" "<decision_type>"
```

### Dev Mode

```bash
npm run dev -- "<business_problem>" "<strategic_objective>" "<decision_type>"
```

---

## 📥 CLI Arguments

| # | Argument              | Required | Description                     |
| - | --------------------- | -------- | ------------------------------- |
| 1 | `business_problem`    | ✅        | Finance decision (min 10 chars) |
| 2 | `strategic_objective` | ✅        | Measurable goal                 |
| 3 | `decision_type`       | ✅        | One of 5 supported types        |

---

## 🧭 Decision Types

| Type                     | Use Case               | Example                     |
| ------------------------ | ---------------------- | --------------------------- |
| `acquisition_vs_organic` | Buy vs build           | Acquire vs grow to $50M ARR |
| `capital_budgeting`      | Investment evaluation  | $15M manufacturing line     |
| `debt_vs_equity`         | Capital structure      | Bonds vs equity issuance    |
| `market_entry`           | New market expansion   | Enter Southeast Asia        |
| `cost_reduction`         | Efficiency initiatives | Automation ROI              |

---

## 💡 Example Commands

### Acquisition vs Organic Growth

```bash
npm start -- \
"FlowOps must choose between acquiring TaskPilot or pursuing organic growth to reach $50M ARR within 24 months while keeping burn controllable." \
"Reach $50M ARR within 24 months while keeping burn controllable and maintaining product quality" \
"acquisition_vs_organic"
```

### Capital Budgeting

```bash
npm start -- \
"TechCorp is evaluating a $15M investment in a new automated manufacturing line..." \
"Achieve IRR > 15% and payback < 3 years" \
"capital_budgeting"
```

### Debt vs Equity

```bash
npm start -- \
"GlobalTech must raise $50M via bonds or equity..." \
"Minimize WACC and limit dilution <10%" \
"debt_vs_equity"
```

---

## 📄 Run from Case Study File

```bash
npm run run-case -- <case-study.md>
```

### What Happens:

1. 📖 Reads file
2. 🤖 Extracts required inputs (1 LLM call)
3. 👀 Shows preview
4. ✏️ Lets you edit
5. 🚀 Runs full pipeline

---

## 📊 Output

Generated Markdown file includes:

* 📌 Value Drivers
* 📌 Assumptions & Scenarios
* 📌 Metric Comparisons
* 📌 Cash Flow Summary
* 📌 Sensitivity Analysis
* 📌 Decision Fragility
* 📌 Scenario Decisions
* 📌 Final Recommendation

📁 Stored in:

```
outputs/
```

🐞 Debug logs:

```
debug/
```

---

## 📁 Project Structure

```text
src/
├── index.ts
├── types.ts
├── config.ts
├── graph.ts
├── decision-config.ts
├── nodes/
└── utils/

scripts/
TEST_CASES/
outputs/
debug/
dist/
```

---

## 🧪 Development

### Build

```bash
npm run build
```

### Type Check

```bash
npm run type-check
```

---

## 🔐 Environment Variables

| Variable             | Required | Description    |
| -------------------- | -------- | -------------- |
| OPENAI_API_KEY       | ✅        | OpenAI API Key |
| LANGCHAIN_API_KEY    | ❌        | LangSmith Key  |
| LANGCHAIN_TRACING_V2 | ❌        | Enable tracing |
| LANGCHAIN_PROJECT    | ❌        | Project name   |
| NODE_ENV             | ❌        | dev / prod     |

---

## ⚠️ Error Handling

| Type       | Behavior                    |
| ---------- | --------------------------- |
| Fatal      | Stops execution immediately |
| Validation | Retry once                  |
| Logic      | Warn + continue             |

✔ All errors logged and included in output

---

## 📈 LangSmith Tracing

When enabled:

* 🔍 Inspect each node
* 🧠 View prompts/responses
* ⚡ Identify bottlenecks
* 💰 Track token usage

---

## 📜 License

MIT

---

## 🤝 Contributing

Contributions welcome!

✔ Follow strict TypeScript
✔ Add proper error handling
✔ Maintain consistency with architecture

---

## 🏁 Final Note

This system is designed to feel like working with a **real finance team**, not just an AI tool. Use it to **pressure-test decisions, explore scenarios, and reduce risk with structured clarity.**
