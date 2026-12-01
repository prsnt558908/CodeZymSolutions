# Design an Agentic Chatbot With Tool Calls in Java

#### Problem Statement
[https://codezym.com/question/506-agentic-chatbot-tool-calls](https://codezym.com/question/506-agentic-chatbot-tool-calls)


An agent answers every query in two steps. First it **thinks**: which tools does this query need, and what input should each tool get? Then it **acts**: it calls those tools and builds the reply from their results.


In a real system, an LLM does the thinking and real APIs do the acting. Here, keyword rules and in-memory maps stand in for them. So the key design goal is to keep both behind interfaces, so either one can be swapped without touching the chatbot.


The thinking is one job with many possible ways to do it: keyword rules today, an LLM tomorrow. That is exactly what the **Strategy pattern** is for. A `ToolSelector` interface hides how tools are chosen, and `KeywordToolSelector` is the rule based version.


The acting sits behind a `Tool` interface, with `MockTool` as the in-memory version. `AgenticChatbot` then only runs the fixed flow: access check, calls with retries, and history.


## Basic Version: Everything Inside the Chatbot

The quickest way is to keep all tool details in maps inside `AgenticChatbot`, and write the keyword rules straight into `sendQuery`.

```java
// All tool details live in maps inside the chatbot
Map<String, Set<String>> keywordsByTool = new HashMap<>();
Map<String, Map<String, String>> dataByTool = new HashMap<>();
Map<String, Integer> failuresByTool = new HashMap<>();
List<String> toolOrder = new ArrayList<>();   // registration order

// Inside sendQuery, choosing tools is written right into the flow
List<String> selected = new ArrayList<>();
for (String word : query.split(" ")) {
    for (String toolName : toolOrder) {
        if (keywordsByTool.get(toolName).contains(word) && !selected.contains(toolName)) {
            selected.add(toolName);
        }
    }
}

// ...and so is calling a tool
int failures = failuresByTool.get(toolName);
if (failures > 0) {
    failuresByTool.put(toolName, failures - 1);   // this call fails
} else {
    output = dataByTool.get(toolName).get(input);
}
```

This works, but it breaks the main requirement of the problem:

- To use a real LLM, we have to rewrite the selection loop inside `sendQuery`.
- To call a real API, we have to rewrite the call code inside `sendQuery` too.
- Each tool is spread over several maps, and all of them must stay in sync.


## Better Version: Strategy Pattern

We move the two parts that will change out of the chatbot, and put each one behind an interface.

```java
interface ToolSelector {
    List<Tool> selectTools(String query, List<Tool> tools);
    String findInput(Tool tool, String query, List<String> earlierQueries);
}

interface Tool {
    String getName();
    Set<String> getKeywords();
    boolean canHandle(String input);
    String call(String input);   // null if the call failed
    String buildSentence(String input, String output);
}
```

`AgenticChatbot` keeps a `ToolSelector` field and never reads keywords or tool data itself.


To use a real LLM later, we write an `LlmToolSelector` that sends the query and the tool list to the model, and assign it to that field. In the same way, a real API client can implement `Tool` and replace `MockTool`.


### The Classes

| Class | Job |
|---|---|
| `Tool` | Anything the chatbot can call |
| `MockTool` | A `Tool` backed by a map from input to output. It also counts the failures it still has to fake |
| `ToolSelector` | The thinking part: which tools a query needs, and which input each tool gets |
| `KeywordToolSelector` | A `ToolSelector` that follows the keyword rules |
| `Conversation` | One chat: its user, its history lines and its queries |
| `AgenticChatbot` | Runs the flow. Keeps the settings, tools, access rules and conversations |


`AgenticChatbot` keeps the tools twice: `toolsByName` to find a tool fast in setup methods like `addToolData`, and `tools`, a list in registration order, which the selector needs to break ties.


`Conversation` keeps the queries in their own list, apart from the history lines. So getting the 5 most recent queries is a short loop from the end of that list.


### Answering a Query

`sendQuery` reads the 5 most recent earlier queries, records the `USER` line and asks the selector for the tools. Then each tool adds one sentence, built by `answerWithTool` with three checks in the order the problem gives:

```java
if (!canUse(conversation.userId, name)) {
    return "Sorry, you do not have access to " + name + ".";
}
String input = toolSelector.findInput(tool, query, earlierQueries);
if (input == null) {
    return "Please share more details for " + name + ".";
}
String output = callWithRetries(conversation, tool, input);
if (output == null) {
    return "Sorry, " + name + " is unavailable right now.";
}
return tool.buildSentence(input, output);
```

Here the chatbot only talks to `toolSelector` and `tool`, never to keywords or data maps.


### Choosing the Tools

`KeywordToolSelector.selectTools` walks the query word by word. For each word, it checks the tools in registration order, and adds every tool that has this word as a keyword and is not picked yet.

This one loop covers all three ordering rules:

- A tool is added at the first word where one of its keywords appears, so tools come out in order of first position.
- At the same word, tools are checked in registration order, so the earlier tool goes first.
- `!selected.contains(tool)` makes sure a tool is handled only once.


Query words and keywords are both lowercase letters and digits. So "appears as a whole word" just means a query word is equal to a keyword, and a `Set` lookup is enough.


`findInput` returns the first word of the query that the tool can handle. If there is none, it tries the earlier queries, newest first.


### Calling With Retries

At the start of each query, `callsLeft` is set to `maxToolCallsPerQuery`. All tools in the query share it, and every call takes one from it, retries included.

```java
for (int attempt = 0; attempt <= maxRetries && callsLeft > 0; attempt++) {
```

Attempt `0` is the first call, so a tool gets at most `maxRetries + 1` calls. If `callsLeft` is already `0`, the loop never runs. Then no `TOOL` line is recorded and the tool is reported as unavailable.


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


## Java Code

```java
import java.util.*;

/**
 * A tool the chatbot can call.
 * The chatbot only talks to this interface, so a real API client
 * can replace the mock tool without any change to the chatbot.
 */
interface Tool {
    String getName();

    /** Words that tell us a query needs this tool. */
    Set<String> getKeywords();

    /** True if the tool can work with this input. */
    boolean canHandle(String input);

    /** Returns the output, or null if the call failed. */
    String call(String input);

    /** Builds the reply sentence from a successful call. */
    String buildSentence(String input, String output);
}

/**
 * A tool whose backend is an in-memory map from input to output.
 * It can also be told to fail its next few calls.
 */
class MockTool implements Tool {
    String name;
    Set<String> keywords;
    String responseTemplate;
    Map<String, String> outputByInput = new HashMap<>();
    int pendingFailures = 0;

    MockTool(String name, List<String> keywords, String responseTemplate) {
        this.name = name;
        this.keywords = new HashSet<>(keywords);
        this.responseTemplate = responseTemplate;
    }

    void addData(String input, String output) {
        outputByInput.put(input, output);
    }

    void setFailures(int failureCount) {
        pendingFailures = failureCount;
    }

    public String getName() {
        return name;
    }

    public Set<String> getKeywords() {
        return keywords;
    }

    public boolean canHandle(String input) {
        return outputByInput.containsKey(input);
    }

    public String call(String input) {
        if (pendingFailures > 0) {
            pendingFailures--;
            return null;
        }
        return outputByInput.get(input);
    }

    public String buildSentence(String input, String output) {
        return responseTemplate.replace("{input}", input).replace("{output}", output);
    }
}

/**
 * Decides which tools a query needs and which input each tool gets.
 * This is the job a real LLM would do.
 */
interface ToolSelector {
    /** Tools the query needs, in the order they should be handled. */
    List<Tool> selectTools(String query, List<Tool> tools);

    /** Input for the tool, or null if there is none. earlierQueries are newest first. */
    String findInput(Tool tool, String query, List<String> earlierQueries);
}

/** Stands in for the LLM by following fixed keyword rules. */
class KeywordToolSelector implements ToolSelector {

    public List<Tool> selectTools(String query, List<Tool> tools) {
        List<Tool> selected = new ArrayList<>();
        // Going word by word gives the "first keyword position" order.
        // Checking tools in registration order breaks ties at the same word.
        for (String word : query.split(" ")) {
            for (Tool tool : tools) {
                if (tool.getKeywords().contains(word) && !selected.contains(tool)) {
                    selected.add(tool);
                }
            }
        }
        return selected;
    }

    public String findInput(Tool tool, String query, List<String> earlierQueries) {
        String input = firstUsableWord(tool, query);
        for (int i = 0; input == null && i < earlierQueries.size(); i++) {
            input = firstUsableWord(tool, earlierQueries.get(i));
        }
        return input;
    }

    /** First word of the query that the tool can handle, or null. */
    String firstUsableWord(Tool tool, String query) {
        for (String word : query.split(" ")) {
            if (tool.canHandle(word)) {
                return word;
            }
        }
        return null;
    }
}

/** One chat between a user and the bot. */
class Conversation {
    String userId;
    List<String> history = new ArrayList<>();   // every recorded line, oldest first
    List<String> queries = new ArrayList<>();   // every user query, oldest first

    Conversation(String userId) {
        this.userId = userId;
    }

    void addQuery(String query) {
        queries.add(query);
        history.add("USER: " + query);
    }

    void addLine(String line) {
        history.add(line);
    }

    /** The last 'count' queries, newest first. */
    List<String> getRecentQueries(int count) {
        List<String> recent = new ArrayList<>();
        for (int i = queries.size() - 1; i >= 0 && recent.size() < count; i--) {
            recent.add(queries.get(i));
        }
        return recent;
    }
}

public class AgenticChatbot {
    String fallbackResponse;
    int maxRetries;
    int maxToolCallsPerQuery;

    // Swap this for an LLM based selector and nothing else has to change.
    ToolSelector toolSelector = new KeywordToolSelector();

    Map<String, Conversation> conversations = new HashMap<>();

    // addToolData and setToolFailures need MockTool's own methods, so this map keeps that type.
    Map<String, MockTool> toolsByName = new HashMap<>();
    // The same tools in registration order. Answering a query only uses the Tool interface.
    List<Tool> tools = new ArrayList<>();

    Set<String> restrictedTools = new HashSet<>();
    Map<String, Set<String>> usersWithAccess = new HashMap<>();   // tool name -> users granted access

    int callsLeft;   // tool calls still allowed in the current query

    public AgenticChatbot(String fallbackResponse, int maxRetries, int maxToolCallsPerQuery) {
        this.fallbackResponse = fallbackResponse;
        this.maxRetries = maxRetries;
        this.maxToolCallsPerQuery = maxToolCallsPerQuery;
    }

    public boolean startConversation(String conversationId, String userId) {
        if (conversations.containsKey(conversationId)) {
            return false;
        }
        conversations.put(conversationId, new Conversation(userId));
        return true;
    }

    public boolean registerTool(String toolName, List<String> keywords, String responseTemplate) {
        if (toolsByName.containsKey(toolName)) {
            return false;
        }
        MockTool tool = new MockTool(toolName, keywords, responseTemplate);
        toolsByName.put(toolName, tool);
        tools.add(tool);
        usersWithAccess.put(toolName, new HashSet<>());
        return true;
    }

    public boolean addToolData(String toolName, String input, String output) {
        MockTool tool = toolsByName.get(toolName);
        if (tool == null) {
            return false;
        }
        tool.addData(input, output);
        return true;
    }

    public boolean setToolFailures(String toolName, int failureCount) {
        MockTool tool = toolsByName.get(toolName);
        if (tool == null) {
            return false;
        }
        tool.setFailures(failureCount);
        return true;
    }

    public boolean restrictTool(String toolName) {
        if (!toolsByName.containsKey(toolName)) {
            return false;
        }
        restrictedTools.add(toolName);
        return true;
    }

    public boolean grantToolAccess(String userId, String toolName) {
        if (!toolsByName.containsKey(toolName)) {
            return false;
        }
        usersWithAccess.get(toolName).add(userId);
        return true;
    }

    public String sendQuery(String conversationId, String query) {
        Conversation conversation = conversations.get(conversationId);
        if (conversation == null) {
            return "";
        }
        // Read the earlier queries before this query joins them.
        List<String> earlierQueries = conversation.getRecentQueries(5);
        conversation.addQuery(query);

        List<Tool> selectedTools = toolSelector.selectTools(query, tools);
        String reply = fallbackResponse;
        if (!selectedTools.isEmpty()) {
            callsLeft = maxToolCallsPerQuery;   // every query gets a fresh call limit
            List<String> sentences = new ArrayList<>();
            for (Tool tool : selectedTools) {
                sentences.add(answerWithTool(conversation, tool, query, earlierQueries));
            }
            reply = String.join(" ", sentences);
        }
        conversation.addLine("BOT: " + reply);
        return reply;
    }

    public List<String> getHistory(String conversationId) {
        Conversation conversation = conversations.get(conversationId);
        if (conversation == null) {
            return new ArrayList<>();
        }
        return new ArrayList<>(conversation.history);
    }

    /** Returns the one sentence this tool adds to the reply. */
    String answerWithTool(Conversation conversation, Tool tool, String query, List<String> earlierQueries) {
        String name = tool.getName();
        if (!canUse(conversation.userId, name)) {
            return "Sorry, you do not have access to " + name + ".";
        }
        String input = toolSelector.findInput(tool, query, earlierQueries);
        if (input == null) {
            return "Please share more details for " + name + ".";
        }
        String output = callWithRetries(conversation, tool, input);
        if (output == null) {
            return "Sorry, " + name + " is unavailable right now.";
        }
        return tool.buildSentence(input, output);
    }

    /**
     * Calls the tool, and retries after a failure while both limits allow.
     * Every call is recorded. Returns null if no call succeeds.
     */
    String callWithRetries(Conversation conversation, Tool tool, String input) {
        for (int attempt = 0; attempt <= maxRetries && callsLeft > 0; attempt++) {
            callsLeft--;
            String output = tool.call(input);
            String result = (output == null) ? "FAILED" : output;
            conversation.addLine("TOOL: " + tool.getName() + "(" + input + ") -> " + result);
            if (output != null) {
                return output;
            }
        }
        return null;
    }

    boolean canUse(String userId, String toolName) {
        return !restrictedTools.contains(toolName) || usersWithAccess.get(toolName).contains(userId);
    }
}
```