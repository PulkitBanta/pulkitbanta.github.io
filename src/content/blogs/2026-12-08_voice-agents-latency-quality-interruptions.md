---
title: 'Voice agents: latency, quality, interruptions'
description: 'What makes voice agents feel human: input sampling, the STT → LLM → TTS pipeline, handling interruptions and tool calls, and where latency comes from in custom vs managed engines.'
pubDate: '2026-12-08'
---

### Use of Voice Agents

The popularity of voice agents is increasing similar to the chatbot applications in 2023\. Today everyone is trying to automate the Customer Support and some areas like banking are primarily using voice agents to automate:

- Getting leads for credit cards, loans  
- Reminding user about the pending payment of cards, policy  
- Handling incoming calls about any customer query unless escalated

I have had bad experiences with HDFC Bank’s AI calls, Paytm’s inbound AI. One distinction that I noticed right away is that when I speak with someone, they check my name and confirm without anything and I can interrupt them any time. While these voice agents start with some specific opening line eg: “I’m XYZ speaking from HDFC bank and this is a call to remind you about the premium of your policy on ABC product…”

Getting this call over 10 times in 4 days, I was mad as I had said multiple times that there is still a month for the premium and I won’t pay, moreover I was able to just know that this was an AI as I tried to interrupt but the agent will continue with their line and only listen to me once it is done. That’s not how a normal Human talks ever\!

So I decided to build a voice agent and figure out the different parts of the system, understanding how it works and solving the problems that I faced myself to ensure that I’m not getting mad about something that is hard for me to solve (avoiding hypocrisy) :)

### Understanding Voice Agents

Voice agents are different as you are not handling textual data instead there is voice data to be handled from the user (input), agent (output) and deciding (LLM) in between on what to do based on the context, what we know about the customer and who we are talking to, what problem we are trying to solve (banking).

#### Input sampling

The user’s voice is an input that the system needs and we need a way to ensure that we capture the information for our LLM processing and decide what to do with the same.

Typically the voice input from an user is 48KHz which is the sample rate for the audio. While speaking the range for the audio is typically from 300 Hz - 4KHz, so getting an input at 48KHz is not better in any terms and resampling it down to 16KHz reduces the size of the input.

Most of the voice LLMs are trained around the same range of 16KHz and providing a sample rate ensures that LLMs can process the data. This also reduces the load on the websocket connection and ensures that there are no stutters on a slow network, reducing the amount of data that network and server has to handle and ensures that regardless of the recording rate, server always get a consistent input of 16KHz, not affecting the STT processing or managed, live models output.

![A sound wave with sample points, and the sample rates used in a voice agent: 8 kHz phone lines, 16 kHz speech recognition, 24 kHz voice replies, 48 kHz browser audio](/images/blogs/voice-agents/sound-to-pcm.png)

#### Core architecture for the agent

Voice agent has 3 parts:

- STT \- speech to text to convert the raw bytes from user’s input to text that can be passed on to an LLM.  
- LLM \- Language model to handle the input and decide what to output based on the context passed (system prompt \+ user message)  
- TTS \- Converting the LLM’s text back to audio in raw bytes that can be played on the client.

Audio input in raw bytes comes to the server and based on how the above architecture is defined \- either managed or custom STT \- LLM \- TTS, the server handles the details. At the bottom, I have shared a benchmark comparing Latency, quality, interruptions on managed vs custom service. I used sarvam, google live model, eleven labs to compare the same.

![Three ways to build a voice agent: one speech-to-speech model, a managed agent running STT, LLM and TTS on the platform, and a custom engine running them on your server](/images/blogs/voice-agents/three-architectures.png)

The LLM in this case is created similar to any chatbot LLM with tools, system prompt, user’s voice input (text) \- user prompt, tool calling, thinking etc. And the LLM processes the information, fetches data as required and generates an answer that is converted to audio for the user.

Most of the chatbot applications use SSE (server sent events) to handle the message, send a response back and users can interrupt clicking a `STOP` button and send another message.

For a voice application, we cannot use the same protocol as the user can speak in between and we should be handling that input, we should be careful about the user’s experience and make it as close to a conversation with humans as possible. What we need is Websocket to handle the two way communication from client (user voice) to server and server to client (response from voice agent).

![Sequence diagram of a call over one WebSocket: start, connected, 16 kHz mic audio up, 24 kHz reply audio down, ending and ended](/images/blogs/voice-agents/websocket-protocol.png)

#### Interruptions

Underlying LLM handling and turn processing, tool calling remains the same. One thing I think everyone building these AI agents should consider is interruptions, handling those as someone speaking over the AI agent and having a separate `interrupted` signal that flushes any data not played by the AI agent. On the server, it should stop the LLM processing and instead take the user’s input, process the same in the next turn and give a response for the same while keeping the previous discussion in the context.

![Sequence diagram of only what changes on an interruption: the caller talks over the reply, the provider sends interrupted, the server drops leftover audio and tells the client to clear its playback buffer](/images/blogs/voice-agents/interruption-flow.png)

Other thing that I noticed while building these is that you cannot show the `thinking` state of an agent, that’s not how someone talks so you have to ensure that your application is not stuck on a tool call fetch for too long or keep the thinking level at a minimum level and avoid it in most of the cases if possible. If there is a tool call, instead of a blank for 10s, tell the user that **you (agent) are checking for the information** or put them on a hold if it is going to take longer (estimate your runs). This will ensure that the customer’s experience is as close to talking to a real person on the team.

![Sequence diagram of only what changes on a tool call: the server says a filler while the tool runs, then says the result itself](/images/blogs/voice-agents/tool-call-server-speech.png)

### Testing

Similar to the agents testing, voice agents can be tested end to end with evals and prompts can be versioned to A/B test, different models with LLM as a judge to see if the expectation from the eval actually matched what was being expected in the test case or not.

Store the transcripts from STT and TTS or live models and anonymise the data so you can actually check and improve the system for the problem being solved. This is more similar to the prompt optimizations along with avoiding some of the specifics like long breaks, interruptions, notifying user about fetching or looking for some data, denying request when something is not doable and instead taking a note for the actual person or forwarding the call to them instead to take over handle the use case.

### Comparing custom STT \- TTS vs managed and Live models

I compared the benchmarks running Live models and the custom STT \- TTS engine to handle the user’s data to see which one works best. The main reason I started with live models was to avoid the hops and network calls required for different APIs.

![Bar chart of time to first audio per caller line: the custom engine at 2.9 to 3.9 s and the managed agent at 1.5 to 2.3 s](/images/blogs/voice-agents/heard-per-line.png)

![Stacked bar of one custom-engine reply: 640 ms of silence detection, 161 ms STT, 1,757 ms to the LLM first token and 230 ms TTS, against 1.85 s for the managed agent](/images/blogs/voice-agents/latency-breakdown.png)

Instead building and configuring the agent (prompt, tools handling, models) via API and using that as per the different use cases allowed me to avoid all the API hops and reduce the latency of the overall system.  
While this looks good and works better, it ties your architecture to a single provider, unless you create abstractions \- which I’m glad that I did as it allowed me to create and test with different providers. Although the control using a custom engine is always better compared to the current state of the Live APIs and the fact that it changes quite a lot from every provider, their tool calling, ability to dynamically create agents and feed information.

![Who controls each layer (prompt, tools, turn-taking, STT, LLM, TTS) for speech-to-speech, a managed agent and a custom engine, with measured time to first audio of 1.85 s and 2.94 s](/images/blogs/voice-agents/control-vs-latency.png)

I faced quite an issue with Sarvam as it was the one handling tool calling on their voice agents using API calls instead of the server handling the tool calls like other LLMs and providers handle the same information.

```ts
// Gemini Live, OpenAI Realtime, ElevenLabs, a custom STT -> LLM -> TTS:
// the tool call comes in on the call's own socket, and the server answers on it.
provider.on('tool_call', async ({ id, name, args }) => {
  const result = await tools[name](args, call) // the socket already belongs to this call
  provider.send({ type: 'tool_result', id, result })
})

// Sarvam voice agents: tools are HTTPS endpoints set on the agent, so Sarvam calls
// your server. Needs a public URL (a tunnel while developing).
app.post('/hooks/tools/:name', async (req, res) => {
  if (req.headers.authorization !== `Bearer ${TOOL_SECRET}`) return res.status(401).end()
  const call = liveCalls.get(req.body.call_key) // a per-call key you pass in as an agent variable
  if (!call) return res.status(404).end()
  const result = await withTimeout(tools[req.params.name](req.body, call), 20_000) // else "take a message"
  res.json({ message: JSON.stringify(result) }) // the agent's response template reads `message`
})
```

### Conclusion

From a product perspective, I think that instead of building something like a 2023 chatbot which answers what you ask, where there is no way to verify your details, no way to fetch and check some information and answer your questions, build `true “Agentic” voice agents` \- what I mean is give these real tools maybe read only, such that it can get information about me. A bank agent can check my details using the number, ask for a customer ID and see my existing credit cards, my policies, my loans, pending dues etc.. And answer questions more inline to what I want instead of being just a document reader and giving to an actual CS person on any small request.

![The same question to a chatbot that summarises a help article, and to an agent that verifies the customer, finds the duplicate charge and raises a dispute](/images/blogs/voice-agents/chatbot-vs-agent.png)

It is okay to avoid having the agent perform any “writes” to the system but if the agent creates leads, tasks for the CS and they can follow-up with the customer, it saves time for the CS and helps the user in a meaningful way.

![A call becomes a structured summary, passes rules in code and lands as a task for a person, with an example support task and an example sales lead](/images/blogs/voice-agents/handoff-task.png)

My inbox is open if you want to discuss this or are building something similar and solving it in a different way. Happy to learn how you are solving these problems or other cases that I have not figured out yet.