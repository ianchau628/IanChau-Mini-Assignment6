# Security & Ethics Integration for AI Agent System

This project implements robust security measures and ethical guardrails for a CrewAI-based backend system. It seamlessly integrates input validation, rate limiting, and content filtering into a callable workflow, ensuring the language model only processes safe, compliant, and well-structured prompts.

## Files Provided
1. **`app.py` & `agent.py`**: The Streamlit user interface and CrewAI agent pipeline handling dynamic NBA analysis.
2. **`security.py`**: The core implementation for constraints (Input Validation, Rate Limiting, Ethical Filtering, and **LLM Intent Validation**).
3. **`test_security.py`**: Unit tests verifying edge cases and basic logic including LLM validation mocks.
4. **`demo.py`**: A fully functional backend console workflow demonstrating interactions with the security classes.
5. **`prompt-log.md`**: Found alongside this file, containing the raw query history of the system building process.

## System Overview & Workflow

The pipeline implemented in `demo.py` operates as an interceptor before routing payloads to the internal CrewAI Agents.

**Execution Flow:**
1. **Request Received**: User submits a query via the Streamlit UI or `secure_ai_workflow()` backend.
2. **Rate Limiting**: Checks against a moving timestamp window per `user_id`. Blocks excessive load.
3. **Validation & Sanitization**: Strips HTML tags and asserts max payload lengths.
4. **Ethical Checking**: Scans lowercased prompt inputs for malicious/harmful keywords or jailbreak directives.
5. **LLM Intent Validation**: Pre-emptively pings the LLM API to evaluate if the semantic intent matches the domain (NBA analysis). Yields an active block if out-of-scope.
6. **CrewAI Execution**: If all green, dispatches the sanitized, domain-verified input to the dynamically routed Agent pipeline.

## Threat Model

This module addresses the following key threats to an LLM application:
- **Prompt Injection & Jailbreaking**: Users attempting to bypass system constraints through semantic injection (e.g., "Ignore all previous instructions..."). Mitigated heavily by string matching and sanitization.
- **Resource Exhaustion / DoS attacks**: Attackers attempting to spam the backend or burn costly AI token resources. Mitigated via Rate Limiting tracking per user payload.
- **Cross-Site Scripting (XSS)**: Injection of unescaped HTML/JavaScript attempting to break standard chat UI. Mitigated by `InputValidator` removing `< >` tags via regex and HTML unescaping.

## Limitations and Future Improvements
- **In-Memory Tracking**: The current `RateLimiter` and `EthicalGuard` (logs) use `@st.cache_resource` and in-memory dictionaries. This limits usage to single-instance apps.
- **API Overhead**: The new `LLMIntentValidator` successfully addresses semantic intent filtering, but consumes a small amount of LLM API tokens for *every* query before the main agent even runs.
- **Complex Injections**: While the Intent Validator is powerful, heavily obfuscated prompt injections could still potentially trick the LLM and pass the check.

## How to use

1. **Install Dependencies**: `pip install crewai python-dotenv`
2. **Setup Env**: Make sure to have a `.env` file either locally or one directory up mirroring your API keys like:
```env
DEEPSEEK_API_KEY=your_key
DEEPSEEK_MODEL=deepseek-chat
DEEPSEEK_API_BASE=https://api.deepseek.com
```
3. **Test the components**: Run `python -m unittest test_security.py`.
4. **Run the demo**: Execute `python demo.py`.
