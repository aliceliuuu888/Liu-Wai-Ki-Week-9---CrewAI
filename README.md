# Mini-Assignment 3: CrewAI Electric Vehicle Market Analysis

## Business Problem
Hongtu Automotive Group, a traditional automaker, is considering entering the Electric Vehicle (EV) market. They need a comprehensive assessment of market opportunities, competitive landscape, and actionable entry strategies to present to the board of directors.

## How the 3 Agents Collaborate

1. **Market Researcher**: Gathers primary data including market size, growth rates, competitor analysis, consumer preferences, and policy environment. This agent establishes the factual foundation.

2. **Business Analyst**: Takes the researcher's findings and applies analytical frameworks (SWOT, GE Matrix) to identify opportunities, risks, and strategic options. This agent transforms raw data into business intelligence.

3. **Report Writer**: Synthesizes both research data and analytical conclusions into a professional executive summary tailored for C-suite executives. This agent ensures the final output is clear, concise, and actionable.

The context dependency chain (`task1 → task2 → task3`) ensures each agent builds upon previous work, creating a coherent data flow: Research → Analysis → Report.

## Challenges Encountered and Solutions

| Challenge | Solution |
|-----------|----------|
| DeepSeek API requires explicit base_url parameter | Added `base_url` parameter when initializing LLM |
| Output format inconsistencies between tasks | Specified detailed expected_output with Markdown structure |
| Context data not being passed properly | Verified all task contexts are correctly set as lists: `context=[task1]` |

## What I Would Change With More Time

With additional time, I would:
- Add custom **Tools** (e.g., web search, data scraping) to enable the researcher to fetch real-time market data instead of relying on AI knowledge cutoff
- Implement **output validation** to ensure task outputs match expected format before passing to next agent
- Add **parallel tasks** where appropriate to improve execution efficiency

## Running the Project

```bash
# Install dependencies
pip install -r requirements.txt

# Set up .env file with your DeepSeek API key
# Then run:
python crew.py
