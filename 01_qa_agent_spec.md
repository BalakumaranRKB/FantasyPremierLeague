# Spec: FPL Question-Answering Agent (Project 1)

Written: 15 Nov 2026
Status: not started

## 1. What we are building

A small command-line program. You type an FPL question in plain English. One agent decides which of a few Python functions to call, calls them against the FPL API, and prints a short answer.

That is all. No web page, no database, no second agent.

### What a session should look like

```
$ python main.py
FPL agent ready. Type a question, or 'quit' to exit.

You: Who are the top 5 midfielders under 7.0m by total points?
  [tool] search_players(position=MID, max_price=7.0, sort_by=total_points, limit=5)
Agent: The top five are ...

You: What are Arsenal's next 3 fixtures?
  [tool] get_team_fixtures(team=Arsenal, count=3)
Agent: Arsenal play ...

You: quit
```

## 2. How we work on this

The point is for you to write the code by hand. So:

- You type every line. I do not hand over finished code.
- When you are stuck, ask for a hint and say which level you want:
  - Level 1: a direction ("look at how the model reports that it wants a tool").
  - Level 2: a pointer (which doc page, which function, which field).
  - Level 3: pseudo-code, or a 3 to 5 line fragment at most.
- When a sub-task is done, paste your code and I review it: what works, what to tighten, what question to think about.
- One sub-task at a time. Do not start the next until the "done when" check passes.

## 3. Out of scope for project 1

- Web UI or FastAPI (comes at deployment time)
- More than one agent
- Predictions or ML
- Memory that survives closing the program
- Your own FPL team or mini-league data
- Web search for news and injuries

## 4. The pieces

Four small files, each with one job.

| File | Job | Knows about the LLM? |
|---|---|---|
| fpl_client.py | Fetch raw JSON from the FPL API and cache it | No |
| fpl_queries.py | Plain Python functions that answer specific questions from that data | No |
| agent.py | The model, the tool definitions, the system prompt | Yes |
| main.py | The input loop in the terminal | Barely |

The flow:

```
you type  ->  main.py  ->  agent  ->  picks a tool  ->  fpl_queries  ->  fpl_client  ->  FPL API
                              ^                              |
                              +------ small result ---------+
                         agent writes the answer  ->  printed
```

The most important design rule: **the LLM never sees the raw API response.** bootstrap-static is about 1.8 MB. Your Python functions do the filtering and sorting, and hand back a few rows. The LLM only chooses which function to call and words the answer.

### Suggested folder layout

```
E:\FPL_Agentic_AI\
  00_project_ideas.md
  01_qa_agent_spec.md
  qa_agent\
    fpl_client.py
    fpl_queries.py
    agent.py
    main.py
    scratch\          (throwaway exploration scripts)
    .env              (API key, never committed)
    .gitignore
    requirements.txt
    README.md
```

## 5. Sub-tasks

Eleven small steps. Tasks 1 to 4 involve no LLM at all, and that is deliberate.

### Task 0: Set up
**Goal:** an empty project that runs.
- Create the folder, a virtual environment, and a git repository.
- Add a .gitignore that excludes the virtual environment and .env.
- Install only an HTTP library for now (requests or httpx). Add other packages when a task needs them.

**Done when:** a one-line script that prints "hello" runs inside the virtual environment.

### Task 1: Look at the data by hand
**Goal:** know what the API returns before writing any real code.
- Open https://fantasy.premierleague.com/api/bootstrap-static/ in a browser first.
- Then write a scratch script that fetches it and prints the top-level keys.
- Write the answers to these in a notes file:
  - How many players are there? How many teams?
  - Which key holds players? Teams? Gameweeks? Positions?
  - Pick one player you know. What does their record look like?
  - What unit is the price field in? (It is not pounds.)
  - Which fields that look like numbers are actually strings?
  - How does a player record point to their team and position?
- Do the same for fixtures/ and for element-summary/{id}/ with one player ID.

**Nudge:** if you get a 403, look at what headers a browser sends that your script does not.

**Done when:** your notes answer every question above.

### Task 2: fpl_client.py
**Goal:** three functions that return raw data, one per endpoint: bootstrap, fixtures, one player's summary.
- Keep the base URL in one place.
- Think about what should happen on a timeout or a non-200 response.

**Done when:** a scratch script imports the module and prints the number of players.

### Task 3: Add caching
**Goal:** running the program ten times in a minute hits the API once.
- Simplest version: save the JSON to a file with the time it was fetched, and reuse it if it is younger than some limit.
- Decide the limit per endpoint. Does player data change as often as fixtures?

**Done when:** the second run is visibly faster, and deleting the cache file forces a fresh fetch.

### Task 4: fpl_queries.py
**Goal:** answer real questions in plain Python, with no LLM.

Start with small helpers:
- team ID to team name, and back
- position ID to GKP / DEF / MID / FWD
- find a player by name (think about case, partial names, and two players with the same surname)

Then three query functions:
- **search_players**: filter by position, maximum price and team; sort by a chosen field; return the top N.
- **get_player_details**: one player's key numbers plus their last few gameweeks.
- **get_team_fixtures**: a team's next N fixtures with opponent, home or away, and difficulty.

Rules for all three:
- Return small, clean results: a short list of dictionaries with readable names, prices in millions, team names instead of IDs.
- Return something sensible when nothing matches. Do not crash.

**Done when:** you can answer "top 5 midfielders under 7.0m by points" and "Arsenal's next 3 fixtures" by calling your functions from a scratch script, and the answers match the FPL website.

### Task 5: First LLM call
**Goal:** send one message to a model and print the reply. No tools yet.
- Pick a provider and get an API key. Put the key in .env and load it from there.
- Install langchain and the provider's integration package.
- Look up `init_chat_model` in the LangChain docs.
- Print the whole response object, not just the text. What else is in there?

**Done when:** you ask "what is FPL?" from a script and get a reply.

### Task 6: Tool calling by hand
**Goal:** understand what an agent actually does, by doing its loop yourself once. This is the most valuable task in the project.
- Turn search_players into a tool. Look up the `@tool` decorator. The docstring and type hints matter: find out why.
- Bind the tool to the model and ask a question that needs it.
- Print the response. The model did not answer. What did it send back instead?
- Run the function yourself with the arguments the model asked for.
- Send the result back to the model in the right message type and print the final answer.

Questions to answer in your notes:
- Who executes the tool, the model or your code?
- What does the message list look like at the end? How many messages, of what types?
- What happens if you ask a question that needs no tool?

**Done when:** one question goes the full round trip (question, tool request, tool result, answer) with you driving every step.

### Task 7: Let the framework run the loop
**Goal:** replace your hand-written loop with `create_agent`.
- Give it the model, all three tools, and a system prompt.
- Write the system prompt yourself. What should the agent do when it has no tool for a question? Should it ever guess a statistic?
- Compare the message list it produces with the one from Task 6.

**Done when:** the agent answers a question that needs two different tools in one go.

### Task 8: main.py, the terminal loop
**Goal:** the session shown in section 1.
- A loop that reads input, calls the agent, prints the answer, and exits on "quit".
- Follow-up questions should work ("and what about defenders?"). Work out what you need to keep between turns for that.

**Done when:** you can hold a five-question conversation with at least one follow-up.

### Task 9: Streaming
**Goal:** the answer appears word by word, and each tool call is shown as it happens.
- Read the LangGraph streaming docs. There are several stream modes: find which gives tokens and which gives step updates.
- Print the tool name and arguments on a line of their own, as in section 1.

**Done when:** a long answer visibly types itself out, and tool calls show up before the answer.

### Task 10: Test and wrap up
**Goal:** know where it works and where it does not.
- Run the test questions in section 6 and record pass or fail with a note for each.
- For each failure, decide the cause: the tool, the tool description, the system prompt, or the model.
- Write a short README: what it does, how to run it, known gaps.

**Done when:** the acceptance checks in section 7 pass.

## 6. Test questions

1. Who are the top 5 midfielders under 7.0m by total points?
2. Which forwards cost less than 6.0m?
3. How has Saka done in the last 3 gameweeks?
4. What are Liverpool's next 5 fixtures?
5. Who is the most selected goalkeeper?
6. Which Arsenal defender has the most points? (filter by team and position)
7. Is Haaland worth his price? (needs judgement on top of data)
8. Compare Palmer and Saka. (needs two tool calls)
9. Follow-up after question 1: "And what about defenders?"
10. Who will win the league? (no tool for this: it should say so, not invent an answer)
11. Tell me about a player who does not exist. (should fail politely)
12. Which cheap defenders have easy fixtures coming up? (needs players and fixtures together: expect this to be hard)

## 7. Acceptance checks

- It starts with one command and exits cleanly on "quit".
- At least 9 of the 12 test questions get a correct, sensible answer.
- Every number in an answer came from a tool call, not from the model's memory.
- Each tool call is visible in the terminal.
- A second run within the cache window makes no request for bootstrap-static.
- The API key is not in the code or in git.
- You can explain, without notes, what happens between typing a question and seeing the answer.

## 8. What comes next

**Small extension to this project:** add a checkpointer with a thread ID, so the framework holds the conversation history instead of your own list. That is stage 3 of the roadmap and a small change once Task 8 works.

**Next project: two agents.** Two shapes worth considering:

- **Stats agent plus News agent.** The stats agent is what you have just built. The news agent searches the web for injuries and team news. A small router decides who answers, or asks both and merges. This adds a new data source and the idea of routing.
- **Analyst plus Critic.** The analyst answers as now. The critic checks the answer against the tool results and sends it back if a number is unsupported. This adds no new data, so it is the smaller step, and it teaches loops in a graph.

Either one is the point where you rebuild the agent as an explicit StateGraph (stage 2 of the roadmap).
