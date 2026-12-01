# Design an Agentic Chatbot With Tool Calls in Python

#### Problem Statement
[https://codezym.com/question/506-agentic-chatbot-tool-calls](https://codezym.com/question/506-agentic-chatbot-tool-calls)


An agent answers every query in two steps. First it **thinks**: which tools does this query need, and what input should each tool get? Then it **acts**: it calls those tools and builds the reply from their results.


In a real system, an LLM does the thinking and real APIs do the acting. Here, keyword rules and in-memory dictionaries stand in for them. So the key design goal is to keep both behind interfaces, so either one can be swapped without touching the chatbot.


The thinking is one job with many possible ways to do it: keyword rules today, an LLM tomorrow. That is exactly what the **Strategy pattern** is for. A `ToolSelector` interface hides how tools are chosen, and `KeywordToolSelector` is the rule based version.


The acting sits behind a `Tool` interface, with `MockTool` as the in-memory version. `AgenticChatbot` then only runs the fixed flow: access check, calls with retries, and history.


## Basic Version: Everything Inside the Chatbot

The quickest way is to keep all tool details in dictionaries inside `AgenticChatbot`, and write the keyword rules straight into `sendQuery`.

```python
# All tool details live in dictionaries inside the chatbot
self.keywordsByTool = {}   # tool name -> set of keywords
self.dataByTool = {}       # tool name -> {input: output}
self.failuresByTool = {}   # tool name -> failures still to fake
self.toolOrder = []        # registration order

# Inside sendQuery, choosing tools is written right into the flow
selected = []
for word in query.split(" "):
    for toolName in self.toolOrder:
        if word in self.keywordsByTool[toolName] and toolName not in selected:
            selected.append(toolName)

# ...and so is calling a tool
if self.failuresByTool[toolName] > 0:
    self.failuresByTool[toolName] -= 1   # this call fails
else:
    output = self.dataByTool[toolName][input]
```

This works, but it breaks the main requirement of the problem:

- To use a real LLM, we have to rewrite the selection loop inside `sendQuery`.
- To call a real API, we have to rewrite the call code inside `sendQuery` too.
- Each tool is spread over several dictionaries, and all of them must stay in sync.


## Better Version: Strategy Pattern

We move the two parts that will change out of the chatbot, and put each one behind an interface. In Python, an interface is an abstract class: it lists the methods, and every subclass must write them.

```python
class ToolSelector(ABC):
    @abstractmethod
    def selectTools(self, query, tools): ...

    @abstractmethod
    def findInput(self, tool, query, earlierQueries): ...


class Tool(ABC):
    @abstractmethod
    def getName(self): ...

    @abstractmethod
    def getKeywords(self): ...

    @abstractmethod
    def canHandle(self, input): ...

    @abstractmethod
    def call(self, input): ...   # None if the call failed

    @abstractmethod
    def buildSentence(self, input, output): ...
```

`AgenticChatbot` keeps a `ToolSelector` field and never reads keywords or tool data itself.


To use a real LLM later, we write an `LlmToolSelector` that sends the query and the tool list to the model, and assign it to that field. In the same way, a real API client can extend `Tool` and replace `MockTool`.


### The Classes

| Class | Job |
|---|---|
| `Tool` | Anything the chatbot can call |
| `MockTool` | A `Tool` backed by a dictionary from input to output. It also counts the failures it still has to fake |
| `ToolSelector` | The thinking part: which tools a query needs, and which input each tool gets |
| `KeywordToolSelector` | A `ToolSelector` that follows the keyword rules |
| `Conversation` | One chat: its user, its history lines and its queries |
| `AgenticChatbot` | Runs the flow. Keeps the settings, tools, access rules and conversations |


`AgenticChatbot` keeps the tools twice: `toolsByName` to find a tool fast in setup methods like `addToolData`, and `tools`, a list in registration order, which the selector needs to break ties.


`Conversation` keeps the queries in their own list, apart from the history lines. So getting the 5 most recent queries is a short slice from the end of that list.


### Answering a Query

`sendQuery` reads the 5 most recent earlier queries, records the `USER` line and asks the selector for the tools. Then each tool adds one sentence, built by `answerWithTool` with three checks in the order the problem gives:

```python
if not self.canUse(conversation.userId, name):
    return "Sorry, you do not have access to " + name + "."
input = self.toolSelector.findInput(tool, query, earlierQueries)
if input is None:
    return "Please share more details for " + name + "."
output = self.callWithRetries(conversation, tool, input)
if output is None:
    return "Sorry, " + name + " is unavailable right now."
return tool.buildSentence(input, output)
```

Here the chatbot only talks to `toolSelector` and `tool`, never to keywords or data dictionaries.


### Choosing the Tools

`KeywordToolSelector.selectTools` walks the query word by word. For each word, it checks the tools in registration order, and adds every tool that has this word as a keyword and is not picked yet.

This one loop covers all three ordering rules:

- A tool is added at the first word where one of its keywords appears, so tools come out in order of first position.
- At the same word, tools are checked in registration order, so the earlier tool goes first.
- `tool not in selected` makes sure a tool is handled only once.


Query words and keywords are both lowercase letters and digits. So "appears as a whole word" just means a query word is equal to a keyword, and a set lookup is enough.


`findInput` returns the first word of the query that the tool can handle. If there is none, it tries the earlier queries, newest first.


### Calling With Retries

At the start of each query, `callsLeft` is set to `maxToolCallsPerQuery`. All tools in the query share it, and every call takes one from it, retries included.

```python
for _ in range(self.maxRetries + 1):   # the first call, then up to maxRetries retries
    if self.callsLeft == 0:
        break
    self.callsLeft -= 1
```

So a tool gets at most `maxRetries + 1` calls. Before each call, the loop checks `callsLeft` and stops if it is `0`. If it is already `0` before the first call, no `TOOL` line is recorded and the tool is reported as unavailable.


Here is Example 3, query `hotel seaview price and gate for flight ai202`, with `maxRetries = 2` and `maxToolCallsPerQuery = 4`:

| Call | Recorded line | Calls left |
|---|---|---|
| 1 | `TOOL: hotelPrice(seaview) -> FAILED` | 3 |
| 2 | `TOOL: hotelPrice(seaview) -> FAILED` | 2 |
| 3 | `TOOL: hotelPrice(seaview) -> FAILED` | 1 |
| 4 | `TOOL: gateNumber(ai202) -> B12` | 0 |
| none | `flightStatus` is not called | 0 |

`hotelPrice` used its first call and both retries. `gateNumber` took the last call, so `flightStatus` is unavailable without being called.


### Tricky Cases

- **Read the earlier queries first.** `sendQuery` calls `getRecentQueries(5)` before `addQuery`. Otherwise the current query would count as an earlier one.
- **Every earlier query counts.** In Example 4, `i am on ai202` got the fallback reply, but its `ai202` is still found 5 queries later.
- **Failures belong to the tool.** They are stored in `MockTool`, so they carry over to later queries and to other conversations. In Example 3, `hotelPrice` still has 2 failures left after the table above, so it fails twice in the next query too.
- **Access comes first.** A user without access gets the access sentence, and the tool does not even look for an input. Grants are stored even before `restrictTool` is called, so their order does not matter.


## Patterns We Did Not Use

**Decorator for retries.** Wrapping a tool in a `RetryingTool` sounds neat. But here every retry uses the same call limit as all the other tools in the query, and every attempt must be written to that conversation's history.

The wrapper would need both of those passed in for each query. A short loop in the chatbot is simpler.


**Proxy for access.** A protection proxy around a tool is the textbook way to restrict it. But the check needs the conversation's user, which a tool never sees.

Access is a rule of our chatbot, not of the tool: a real API knows nothing about our users. So a set lookup in the chatbot does the job.


## Complexity

With `W` words in a query (at most 20) and `T` tools (at most 20):

- **Choosing tools:** `O(W × T × T)` in the worst case, because each match also checks the short `selected` list. That is at most 8,000 small steps.
- **Finding inputs:** each tool scans at most 6 queries of `W` words, so `O(T × W)` per query.
- **Calls:** at most `maxToolCallsPerQuery` per query.


## Python Code

```python
from abc import ABC, abstractmethod
from typing import Dict, List, Optional, Set


class Tool(ABC):
    """A tool the chatbot can call.
    The chatbot only talks to this interface, so a real API client
    can replace the mock tool without any change to the chatbot."""

    @abstractmethod
    def getName(self) -> str:
        """The tool's name."""

    @abstractmethod
    def getKeywords(self) -> Set[str]:
        """Words that tell us a query needs this tool."""

    @abstractmethod
    def canHandle(self, input: str) -> bool:
        """True if the tool can work with this input."""

    @abstractmethod
    def call(self, input: str) -> Optional[str]:
        """Returns the output, or None if the call failed."""

    @abstractmethod
    def buildSentence(self, input: str, output: str) -> str:
        """Builds the reply sentence from a successful call."""


class MockTool(Tool):
    """A tool whose backend is an in-memory dictionary from input to output.
    It can also be told to fail its next few calls."""

    def __init__(self, name: str, keywords: List[str], responseTemplate: str):
        self.name = name
        self.keywords = set(keywords)
        self.responseTemplate = responseTemplate
        self.outputByInput: Dict[str, str] = {}
        self.pendingFailures = 0

    def addData(self, input: str, output: str) -> None:
        self.outputByInput[input] = output

    def setFailures(self, failureCount: int) -> None:
        self.pendingFailures = failureCount

    def getName(self) -> str:
        return self.name

    def getKeywords(self) -> Set[str]:
        return self.keywords

    def canHandle(self, input: str) -> bool:
        return input in self.outputByInput

    def call(self, input: str) -> Optional[str]:
        if self.pendingFailures > 0:
            self.pendingFailures -= 1
            return None
        return self.outputByInput.get(input)

    def buildSentence(self, input: str, output: str) -> str:
        return self.responseTemplate.replace("{input}", input).replace("{output}", output)


class ToolSelector(ABC):
    """Decides which tools a query needs and which input each tool gets.
    This is the job a real LLM would do."""

    @abstractmethod
    def selectTools(self, query: str, tools: List[Tool]) -> List[Tool]:
        """Tools the query needs, in the order they should be handled."""

    @abstractmethod
    def findInput(self, tool: Tool, query: str, earlierQueries: List[str]) -> Optional[str]:
        """Input for the tool, or None if there is none. earlierQueries are newest first."""


class KeywordToolSelector(ToolSelector):
    """Stands in for the LLM by following fixed keyword rules."""

    def selectTools(self, query: str, tools: List[Tool]) -> List[Tool]:
        selected = []
        # Going word by word gives the "first keyword position" order.
        # Checking tools in registration order breaks ties at the same word.
        for word in query.split(" "):
            for tool in tools:
                if word in tool.getKeywords() and tool not in selected:
                    selected.append(tool)
        return selected

    def findInput(self, tool: Tool, query: str, earlierQueries: List[str]) -> Optional[str]:
        for text in [query] + earlierQueries:
            input = self.firstUsableWord(tool, text)
            if input is not None:
                return input
        return None

    def firstUsableWord(self, tool: Tool, query: str) -> Optional[str]:
        """First word of the query that the tool can handle, or None."""
        for word in query.split(" "):
            if tool.canHandle(word):
                return word
        return None


class Conversation:
    """One chat between a user and the bot."""

    def __init__(self, userId: str):
        self.userId = userId
        self.history: List[str] = []   # every recorded line, oldest first
        self.queries: List[str] = []   # every user query, oldest first

    def addQuery(self, query: str) -> None:
        self.queries.append(query)
        self.history.append("USER: " + query)

    def addLine(self, line: str) -> None:
        self.history.append(line)

    def getRecentQueries(self, count: int) -> List[str]:
        """The last 'count' queries, newest first."""
        return list(reversed(self.queries[-count:]))


class AgenticChatbot:

    def __init__(self, fallbackResponse: str, maxRetries: int, maxToolCallsPerQuery: int):
        self.fallbackResponse = fallbackResponse
        self.maxRetries = maxRetries
        self.maxToolCallsPerQuery = maxToolCallsPerQuery

        # Swap this for an LLM based selector and nothing else has to change.
        self.toolSelector: ToolSelector = KeywordToolSelector()

        self.conversations: Dict[str, Conversation] = {}

        # addToolData and setToolFailures need MockTool's own methods, so this dictionary keeps that type.
        self.toolsByName: Dict[str, MockTool] = {}
        # The same tools in registration order. Answering a query only uses the Tool interface.
        self.tools: List[Tool] = []

        self.restrictedTools: Set[str] = set()
        self.usersWithAccess: Dict[str, Set[str]] = {}   # tool name -> users granted access

        self.callsLeft = 0   # tool calls still allowed in the current query

    def startConversation(self, conversationId: str, userId: str) -> bool:
        if conversationId in self.conversations:
            return False
        self.conversations[conversationId] = Conversation(userId)
        return True

    def registerTool(self, toolName: str, keywords: List[str], responseTemplate: str) -> bool:
        if toolName in self.toolsByName:
            return False
        tool = MockTool(toolName, keywords, responseTemplate)
        self.toolsByName[toolName] = tool
        self.tools.append(tool)
        self.usersWithAccess[toolName] = set()
        return True

    def addToolData(self, toolName: str, input: str, output: str) -> bool:
        tool = self.toolsByName.get(toolName)
        if tool is None:
            return False
        tool.addData(input, output)
        return True

    def setToolFailures(self, toolName: str, failureCount: int) -> bool:
        tool = self.toolsByName.get(toolName)
        if tool is None:
            return False
        tool.setFailures(failureCount)
        return True

    def restrictTool(self, toolName: str) -> bool:
        if toolName not in self.toolsByName:
            return False
        self.restrictedTools.add(toolName)
        return True

    def grantToolAccess(self, userId: str, toolName: str) -> bool:
        if toolName not in self.toolsByName:
            return False
        self.usersWithAccess[toolName].add(userId)
        return True

    def sendQuery(self, conversationId: str, query: str) -> str:
        conversation = self.conversations.get(conversationId)
        if conversation is None:
            return ""
        # Read the earlier queries before this query joins them.
        earlierQueries = conversation.getRecentQueries(5)
        conversation.addQuery(query)

        selectedTools = self.toolSelector.selectTools(query, self.tools)
        reply = self.fallbackResponse
        if selectedTools:
            self.callsLeft = self.maxToolCallsPerQuery   # every query gets a fresh call limit
            sentences = []
            for tool in selectedTools:
                sentences.append(self.answerWithTool(conversation, tool, query, earlierQueries))
            reply = " ".join(sentences)
        conversation.addLine("BOT: " + reply)
        return reply

    def getHistory(self, conversationId: str) -> List[str]:
        conversation = self.conversations.get(conversationId)
        if conversation is None:
            return []
        return list(conversation.history)

    def answerWithTool(self, conversation: Conversation, tool: Tool, query: str,
                       earlierQueries: List[str]) -> str:
        """Returns the one sentence this tool adds to the reply."""
        name = tool.getName()
        if not self.canUse(conversation.userId, name):
            return "Sorry, you do not have access to " + name + "."
        input = self.toolSelector.findInput(tool, query, earlierQueries)
        if input is None:
            return "Please share more details for " + name + "."
        output = self.callWithRetries(conversation, tool, input)
        if output is None:
            return "Sorry, " + name + " is unavailable right now."
        return tool.buildSentence(input, output)

    def callWithRetries(self, conversation: Conversation, tool: Tool, input: str) -> Optional[str]:
        """Calls the tool, and retries after a failure while both limits allow.
        Every call is recorded. Returns None if no call succeeds."""
        for _ in range(self.maxRetries + 1):   # the first call, then up to maxRetries retries
            if self.callsLeft == 0:
                break
            self.callsLeft -= 1
            output = tool.call(input)
            result = "FAILED" if output is None else output
            conversation.addLine("TOOL: " + tool.getName() + "(" + input + ") -> " + result)
            if output is not None:
                return output
        return None

    def canUse(self, userId: str, toolName: str) -> bool:
        return toolName not in self.restrictedTools or userId in self.usersWithAccess[toolName]
```