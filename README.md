> [!CAUTION]
> ## ⚠️ This is a legacy repository. It is deprecated.
>
> 🚫 **Do not start new projects with `stream-chat-android-ai`.**
>
> ✅ **Use the AI artifacts of [`stream-chat-android`](https://github.com/GetStream/stream-chat-android) instead.** The AI components now ship with the Stream Chat Android SDK, and new work happens there.
>
> 🔁 **Already using `stream-chat-android-ai`?** Keep the `io.getstream:stream-chat-android-ai-compose` and `io.getstream:stream-chat-android-ai-ondevice` dependencies and set their version to a Stream Chat Android release, 7.15.0 or newer. The [docs](https://getstream.io/chat/docs/sdk/android/ai-integrations/overview/) describe the current API.

![Integrating Stream Chat with AI](/assets/repo_cover.png)

# Legacy AI components for [Stream Android Chat SDK](https://getstream.io/tutorials/android-chat/)

<p align="center">
  <a href="https://github.com/GetStream/stream-chat-android-ai/actions/workflows/ci.yml">
    <img alt="CI" src="https://github.com/GetStream/stream-chat-android-ai/actions/workflows/ci.yml/badge.svg" />
  </a>
  <a href="https://developer.android.com/about/versions/marshmallow">
    <img alt="API-23" src="https://img.shields.io/badge/API-23%2B-brightgreen.svg?style=flat"/>
  </a>
  <a href="https://github.com/GetStream/stream-chat-android-ai/releases">
    <img alt="release" src="https://img.shields.io/github/v/release/GetStream/stream-chat-android-ai?color=lightblue" />
  </a>
  <a href="https://browse.stream-io-repo.com/snapshots/io/getstream/stream-chat-android-ai-compose/">
    <img alt="snapshot" src="https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fsnapshots.stream-io-repo.com%2Fio%2Fgetstream%2Fstream-chat-android-ai-compose%2Fmaven-metadata.xml&strategy=latestProperty&label=snapshot&color=lightblue" />
  </a>
</p>

<div align="center">

![stream-chat-android-ai-compose](https://img.shields.io/badge/stream--chat--android--ai--compose-.03%20MB-lightgreen)

</div>

This legacy repository for Stream Chat's UI components is designed specifically for AI-first
applications written in Jetpack Compose. When paired with our real-time [Chat API](https://getstream.io/chat/), it makes
integrating with and rendering responses from LLM providers such as ChatGPT, Gemini, Anthropic or
any custom backend easier by providing rich out-of-the-box components able to render Markdown,
code blocks, tables, thinking indicators, images, etc.

To start, this library includes the following components which assist with this task:

**StreamingText** - a composable that progressively reveals text content word-by-word with smooth
animation, perfect for displaying AI-generated responses in real-time, similar to ChatGPT.

**AITypingIndicator** - a component that displays animated typing indicators with optional
labels, able to show different states of the LLM (thinking, checking external sources, etc).

**ChatComposer** - a complete chat input component with text input, attachment support, voice input,
and send/stop buttons. It manages message composition state and provides a polished UI with
automatic keyboard handling.

**AISuggestions** - a horizontally scrolling row of suggestion chips, usually shown above the
composer on a new chat. Tapping a chip gives you its text, and you decide what to do with it, for
example send it.

**SpeechToTextButton** - a composable button that provides speech-to-text functionality with
waveform visualization, automatic permission handling, and customizable UI components.

This repository also includes a sample app that demonstrates how to use these components in a
AI chat application.

New components are added to the AI artifacts of
[`stream-chat-android`](https://github.com/GetStream/stream-chat-android). If there's a component
you would like to see, please open an issue there.

## 📦 Installation

Releases are published to the Stream Maven repository. Add it to your `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://stream-io-repo.com")
    }
}
```

Then add the dependency to your `build.gradle.kts`:

```kotlin
dependencies {
    implementation("io.getstream:stream-chat-android-ai-compose:$version")
}
```

The library provides UI components that work independently. For state management and backend
integration, refer to the sample app which demonstrates how to integrate these components with
Stream Chat SDK and AI providers.

### Snapshot Releases

To use snapshot releases, add the Stream snapshot repository to your `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://snapshots.stream-io-repo.com")
    }
}
```

Find the latest snapshot version in the badge above, or check the [Stream snapshot repository](https://browse.stream-io-repo.com/snapshots/io/getstream/stream-chat-android-ai-compose/) for available versions.

## 🚀 Usage

### AITypingIndicator

`AITypingIndicator` is a composable that displays an animated typing indicator with an optional
label. By default, it shows three animated dots that sequentially highlight.

**Basic Usage:**

```kotlin
import io.getstream.chat.android.ai.compose.ui.component.AITypingIndicator

@Composable
fun MyScreen() {
    AITypingIndicator(
        label = { Text("Thinking") }
    )
}
```

**Customization:**

```kotlin
AITypingIndicator(
    modifier = Modifier.padding(16.dp),
    label = { Text("Processing...") },
    indicator = { 
        // Custom indicator composable
        CircularProgressIndicator()
    }
)
```

**Parameters:**
- `modifier`: Modifier to be applied to the root Row container
- `label`: Optional composable label to display before the indicator (defaults to empty)
- `indicator`: Composable indicator to display (defaults to `AnimatedDots`)

> To override the label or indicator for every `AITypingIndicator` at once, see
> [Customizing components](#-customizing-components).

### StreamingText

`StreamingText` progressively reveals text content word-by-word with smooth animation, perfect
for displaying AI-generated responses. By default it renders the streamed text using the same
markdown formatter as the sample app, so you can drop it directly into chat bubbles without any
extra setup.

**Basic Usage:**

```kotlin
import io.getstream.chat.android.ai.compose.ui.component.StreamingText

@Composable
fun AssistantMessage(
    text: String,
    isGenerating: Boolean
) {
    StreamingText(
        text = text,
        animate = isGenerating,
    )
}
```

**Customization:**

```kotlin
StreamingText(
    text = fullText,
    animate = true,
    chunkDelayMs = 50, // Adjust animation speed
) { displayedText ->
    Text(
        text = displayedText,
        style = MaterialTheme.typography.bodyLarge
    )
}
```

**Behavior:**
- When `animate` is `true`: Progressively reveals text word-by-word
- When `animate` is `false`: Displays full text immediately
- Automatically handles continuation (if new text starts with previous text, continues from
  current position)
- Resets animation for completely new text

**Parameters:**
- `text`: The full text content to display
- `animate`: Whether to animate the text reveal (default: `true`)
- `chunkDelayMs`: Delay in milliseconds between each chunk reveal (default: `30`)
- `content`: Optional composable that receives the animated text as `displayedText`. Defaults to
  the library's markdown renderer used across the sample app.

### ChatComposer

`ChatComposer` is a complete chat input component that provides text input, attachment support,
voice input, and send/stop buttons.

**Basic Usage (with internal state management):**

```kotlin
import io.getstream.chat.android.ai.compose.ui.component.ChatComposer
import io.getstream.chat.android.ai.compose.ui.component.MessageData

@Composable
fun ChatScreen(isGenerating: Boolean) {
    ChatComposer(
        onSendClick = { messageData: MessageData ->
            // Handle message send
            // messageData.text contains the text
            // messageData.attachments contains Set<Uri> of selected images
        },
        onStopClick = {
            // Handle stop streaming
        },
        isGenerating = isGenerating,
    )
}
```

**Features:**
- Text input with placeholder ("Ask Assistant")
- Image attachment support (up to 3 images via photo picker)
- Voice input button with speech-to-text integration
- Send button (shown when text is entered)
- Stop button (shown during AI generation)
- Attachment preview with remove functionality

**MessageData Structure:**

```kotlin
data class MessageData(
    val text: String = "",
    val attachments: Set<Uri> = emptySet(),
)
```

**Owning the message (state hoisting):**

To put text in the composer from elsewhere (a suggestion, a restored draft), keep what was written
when a send is refused, or move the cursor into the field, own the message and pass a
`FocusRequester`:

```kotlin
var message by rememberSaveable(stateSaver = MessageData.Saver) { mutableStateOf(MessageData()) }
val focusRequester = remember { FocusRequester() }

ChatComposer(
    messageData = message,
    onMessageDataChange = { message = it },
    onSendClick = { sent -> if (!send(sent)) message = sent },
    onStopClick = { stop() },
    isGenerating = isGenerating,
    focusRequester = focusRequester,
)

// Later, for example when a suggestion is tapped:
message = message.copy(text = "Build me a short presentation about ")
focusRequester.requestFocus()
```

On send, the composer reports an empty message through `onMessageDataChange` and then calls
`onSendClick`; set the message back, there or later, to keep the text. The cursor goes to the end of
text set from outside. Both `ChatComposer` overloads take a `focusRequester`, and a custom
`ComposerInputContent` receives it in its params.

> To replace the composer's parts (for example, to hide the attachment button), see
> [Customizing components](#-customizing-components).

### AISuggestions

`AISuggestions` shows a horizontally scrolling row of chips. Each chip shows its text on up to 2
lines, at most `itemMaxWidth` wide (160 dp by default), and all chips in the row have the same
height. The component doesn't send anything itself:
`onSuggestionClick` gets the chip's exact text, and you decide what to do with it.

```kotlin
import io.getstream.chat.android.ai.compose.ui.component.AISuggestions
import io.getstream.chat.android.ai.compose.ui.component.ChatComposer
import io.getstream.chat.android.ai.compose.ui.component.MessageData

@Composable
fun NewChatBottomBar(onSend: (MessageData) -> Unit, isGenerating: Boolean) {
    Column {
        AISuggestions(
            suggestions = listOf(
                "Help me study vocabulary for an exam",
                "Top 5 restaurants in New York",
            ),
            onSuggestionClick = { text -> onSend(MessageData(text = text)) },
        )
        ChatComposer(
            onSendClick = onSend,
            onStopClick = { /* ... */ },
            isGenerating = isGenerating,
        )
    }
}
```

> To change how each chip looks, override the `AISuggestionsChip` slot. See
> [Customizing components](#-customizing-components).

### SpeechToTextButton

`SpeechToTextButton` provides speech-to-text functionality with animated waveform visualization
and automatic permission handling. Clicking the button toggles recording on and off. When not recording,
it displays a microphone icon button. When recording, it transforms into a circular button with animated
bars that respond to voice input levels.

**Basic Usage:**

```kotlin
import io.getstream.chat.android.ai.compose.ui.component.SpeechToTextButton
import io.getstream.chat.android.ai.compose.ui.component.rememberSpeechToTextButtonState

@Composable
fun MyComposer() {
    var text by remember { mutableStateOf("") }

    val speechState = rememberSpeechToTextButtonState(
        onFinalResult = { recognizedText ->
            // Called with the final result when recording stops
            text = recognizedText
        }
    )

    SpeechToTextButton(
        state = speechState
    )
}
```

**Usage with Real-time Streaming:**

```kotlin
@Composable
fun MyComposer() {
    var text by remember { mutableStateOf("") }

    val speechState = rememberSpeechToTextButtonState(
        onPartialResult = { partialText ->
            // Called with partial results as user speaks (real-time streaming)
            // This updates continuously as speech is detected
            text = partialText
        },
        onFinalResult = { finalText ->
            // Called with the final result when recording stops
            // This is the complete, finalized transcription
            text = finalText
        }
    )

    SpeechToTextButton(
        state = speechState
    )
}
```

**Advanced Usage with State Tracking:**

```kotlin
import io.getstream.chat.android.ai.compose.ui.component.SpeechToTextButton
import io.getstream.chat.android.ai.compose.ui.component.rememberSpeechToTextButtonState

@Composable
fun MyComposer() {
    var text by remember { mutableStateOf("") }

    // Remember the text that existed before starting speech recognition
    var textBeforeSpeech by remember { mutableStateOf("") }

    val speechState = rememberSpeechToTextButtonState(
        onPartialResult = { partialText ->
            // Update with partial results in real-time
            text = if (textBeforeSpeech.isBlank()) {
                partialText
            } else {
                "$textBeforeSpeech $partialText"
            }
        },
        onFinalResult = { finalText ->
            // Append final recognized text after the text which is already in the composer
            text = if (textBeforeSpeech.isBlank()) {
                finalText
            } else {
                "$textBeforeSpeech $finalText"
            }
        }
    )

    // Capture text when recording starts
    LaunchedEffect(speechState.isRecording()) {
        if (speechState.isRecording()) {
            textBeforeSpeech = text
        }
    }

    SpeechToTextButton(
        state = speechState
    )

    // Check if currently recording
    if (speechState.isRecording()) {
        Text("Recording...")
    }
}
```

**Customization:**

```kotlin
val speechState = rememberSpeechToTextButtonState(
    onPartialResult = { partialText ->
        // Handle partial results (optional)
    },
    onFinalResult = { finalText ->
        // Handle final result
    }
)

SpeechToTextButton(
    state = speechState,
    idleContent = { onClick ->
        // Custom content when not recording
        IconButton(onClick = onClick) {
            Icon(Icons.Default.Mic, "Voice input")
        }
    },
    recordingContent = { onClick, rmsdB ->
        // Custom content when recording
        // rmsdB is the current audio level (0-10) for visualization
        IconButton(onClick = onClick) {
            // Your custom recording visualization
        }
    }
)
```

> To override the idle or recording content for every `SpeechToTextButton` at once, see
> [Customizing components](#-customizing-components).

**Features:**
- Click to toggle recording on/off
- Automatic audio permission requests (RECORD_AUDIO)
- Animated waveform visualization during recording that responds to audio levels
- Real-time streaming of recognized text (partial results as speech is detected)
- Final result callback when recording stops
- Automatic UI transformation between idle and recording states
- State tracking for recording status

**Parameters:**
- `modifier`: Modifier to be applied to the root container
- `state`: Optional state holder for tracking recording status and receiving recognized text.
  Defaults to a remembered state with an empty callback. To receive text, create a state using
  `rememberSpeechToTextButtonState` with your callbacks and pass it here.
- `idleContent`: The composable content to display when not recording. Receives an onClick callback
  that toggles recording. Defaults to a microphone icon button.
- `recordingContent`: The composable content to display when recording. Receives an onClick callback
  that stops recording and the current audio level (rmsdB) for visualization. Defaults to animated bars.

**rememberSpeechToTextButtonState Parameters:**
- `onPartialResult`: Optional callback invoked when text chunks are recognized during recording.
  Called with each partial result as speech is detected, enabling real-time text streaming.
  Use this to update your UI in real-time as the user speaks.
- `onFinalResult`: Required callback invoked when the final result is available after recording stops.
  Called with the complete, finalized transcription. This is the definitive result of the speech recognition.

**SpeechToTextButtonState API:**

```kotlin
// Check if currently recording
val isRecording: Boolean = state.isRecording()
```

### Reasoning and reply steps

Agents that think out loud and call tools can write each step as a custom attachment on the reply
(`ai_reasoning`, `ai_tool_call`), in order, with the answer in the message text. The SDK reads them
into `AIMessagePart`s and shows them before the answer.

```kotlin
import androidx.compose.runtime.remember
import io.getstream.chat.android.ai.compose.parts.AIMessagePart
import io.getstream.chat.android.ai.compose.ui.component.AIMessageParts

// Stream Chat Android moves an attachment's `name` out of `extraData`, so put it back.
// Parse once per change of the attachments, not on every frame while the reply streams.
val parts = remember(message.attachments) {
    AIMessagePart.parts(message.attachments.map { it.type.orEmpty() to it.extraData + ("name" to it.name) })
}

Column {
    AIMessageParts(parts = parts)
    StreamingText(text = message.text, animate = isGenerating)
}
```

The kinds of step, and their statuses, are open sets: a step from a newer agent never breaks
decoding. Read the ones you know through `part.reasoning` and `part.toolCall`, read kinds of your
own from `part.payload`, and `AIMessagePartItem` shows a neutral placeholder for anything else. To
show some steps your own way, pass content:

```kotlin
AIMessageParts(parts = parts) { part ->
    val reasoning = part.reasoning
    if (reasoning != null) {
        StreamingReasoning(part = reasoning, text = liveReasoning[reasoning.id])
    } else {
        AIMessagePartItem(part = part)
    }
}
```

#### StreamingReasoning

`StreamingReasoning` shows a model's reasoning. While the model thinks, it is open under a
"Thinking… 7s" header: a panel that grows with the thoughts up to `maxExpandedHeight` (260 dp),
then keeps the newest in view, revealing new text smoothly as it arrives. When the model is done it
folds into "Thought for 12s" and the summary, unless the reader opened or closed it, and tapping the
header opens it again. Only the paragraph still being written is laid out again as it grows.

```kotlin
StreamingReasoning(
    text = reasoning,
    isThinking = answer.isEmpty(),
    durationSeconds = 12.0,
    summary = "Needs the user's location first",
)
```

An answer that appears as the reasoning folds can wait `StreamingReasoningDefaults.FoldDurationMillis`,
so the two don't move against each other; `StreamingReasoningDefaults.foldAnimationSpec()` matches
the fold.

#### Tool calls and client tools

`AIToolCall` shows one call: what it is doing (`display_title`), its outcome and its duration. Some
tools run on the person's device (`executor: client`): the agent addresses the call to one person
and one install and waits (`awaiting_client`). `AIClientToolRunner` runs each such call once and
sends the result to your backend; a result that couldn't be sent is offered again on a later update,
without running the tool again.

```kotlin
class LocationTool : AIClientTool {
    override val name = "get_location"
    override suspend fun run(call: AIToolCallPart): AIClientToolResult =
        AIClientToolResult.completed("""{"city":"Amsterdam"}""", summary = "Shared approximate location")
}

val runner = AIClientToolRunner(
    userId = user.id,
    clientId = AIClientIdentity.installId(context),
    tools = listOf(LocationTool()),
    scope = viewModelScope,
)

// For every update of an AI reply:
runner.run(parts) { call, result -> backend.sendToolResult(message, call, result) }
```

Put `AIClientIdentity.installId(context)` in the custom data of the person's message (`client_id`)
so the agent can address the calls it makes while answering to this install.

#### Tool approvals

Some calls wait for the person before they run, such as sharing their location. The agent's backend
says so on the call's step: status `awaiting_approval`, addressed to the person (and the install, for
a client tool), with an `approval` carrying the question. It holds the call until it gets the
answer, then updates the step: allowed, a client tool's call moves on to `awaiting_client`, so
`AIClientToolRunner` runs it as before; declined, it is cancelled (`isDeclined`) and never runs.

Pass an `AIToolApprover` to ask: the question shows under the call, only to that person, on that
install, and only while the call waits. Buttons are disabled while the answer is sent, and a failed
send can be answered again.

```kotlin
// In your ViewModel, so an answer on its way survives scrolling and configuration changes:
val approver = AIToolApprover(
    userId = user.id,
    clientId = AIClientIdentity.installId(context),
    scope = viewModelScope,
) { call, allowed ->
    backend.answerToolApproval(message, call, allowed)
}

AIMessageParts(parts = parts, approver = approver)
```

`AIToolApprovalCard` is the default design (`AIToolApprovalDefaults.colors()`), or ask in your own:

```kotlin
AIToolApprovalPrompt(call = call, approver = approver) { approval, state, decide ->
    MyApprovalCard(approval.title, busy = state.isSending, onAllow = { decide(true) }, onDecline = { decide(false) })
}
```

### Answering on the device

When your agent can't take a message, because the person is offline or the agent reached its usage
limit, a model on the device can answer instead. The `stream-chat-android-ai-ondevice` artifact has
`AILocalModel`, the interface, and `AIOnDeviceModel`, Gemini Nano through ML Kit's GenAI Prompt API.
It doesn't depend on the components, and they don't depend on it:

```kotlin
dependencies {
    implementation("io.getstream:stream-chat-android-ai-ondevice:$version")
}
```

```kotlin
val model = AIOnDeviceModel(context)

when (model.status()) {
    AIOnDeviceModel.Status.Available -> {
        val turns = listOf(
            AIConversationTurn.user("What's a good name for a cat?"),
            AIConversationTurn.assistant("How about Miso?"),
            AIConversationTurn.user("Something longer"),
        )
        try {
            model.reply(instructions = "Answer briefly. You have no tools.", turns = turns)
                .collect { answerSoFar -> show(answerSoFar) }
        } catch (e: AIOnDeviceModel.Failure) {
            // The model failed while answering; e.cause is ML Kit's error.
        }
    }
    AIOnDeviceModel.Status.Downloadable -> model.download().collect { progress -> /* … */ }
    else -> { /* This device can't answer; keep the retry. */ }
}
```

Each emission is the whole answer so far, and cancelling the collection stops the model. The
conversation never leaves the device. Gemini Nano runs on devices whose AICore offers it (recent
flagship phones, Android 8.0 or later for the artifact), not on emulators, and its context holds a
few thousand tokens: the newest turns that fit are sent, always with the question, and the model
writes at most `AIOnDeviceModel.MODEL_MAXIMUM_RESPONSE_TOKENS` per answer.

## 🎨 Customizing components

All components resolve the parts they render through `ChatAiComponentFactory`. Each part is a slot
with a default, so you override only the ones you need. The factory has a default value, so the
components work with no setup; provide a custom one only to override a slot.

It exposes slots for `ChatComposer`, `AITypingIndicator`, `SpeechToTextButton`, and `AISuggestions`. See
[`ChatAiComponentFactory`](stream-chat-android-ai-compose/src/main/kotlin/io/getstream/chat/android/ai/compose/ui/component/ChatAiComponentFactory.kt)
for the full list of slots and their defaults.

Provide a custom factory with `CompoundChatAiComponentFactory`. It wraps the current factory, so the
slots you do not override keep their defaults. For example, to hide the composer's attachment button:

```kotlin
import androidx.compose.foundation.layout.RowScope
import io.getstream.chat.android.ai.compose.ui.component.ChatAiComponentFactory
import io.getstream.chat.android.ai.compose.ui.component.ComposerLeadingContentParams
import io.getstream.chat.android.ai.compose.ui.component.CompoundChatAiComponentFactory

@Composable
fun ChatScreen(isGenerating: Boolean) {
    CompoundChatAiComponentFactory(
        factory = { current ->
            object : ChatAiComponentFactory by current {
                @Composable
                override fun RowScope.ComposerLeadingContent(params: ComposerLeadingContentParams) {
                    // Render nothing to hide the attachment button.
                }
            }
        },
    ) {
        ChatComposer(
            onSendClick = { /* ... */ },
            onStopClick = { /* ... */ },
            isGenerating = isGenerating,
        )
    }
}
```

#### Replacing the dictation button

Inside its input field, `ChatComposer` shows a `SpeechToTextButton` while no response is generating.
Override `ComposerInputTrailingContent` to show something else there, or render nothing to leave
dictation out:

```kotlin
CompoundChatAiComponentFactory(
    factory = { current ->
        object : ChatAiComponentFactory by current {
            @Composable
            override fun RowScope.ComposerInputTrailingContent(params: ComposerInputTrailingContentParams) {
                // Render nothing to leave dictation out.
            }
        }
    },
) {
    ChatComposer(/* ... */)
}
```

The params carry the field's text, whether a response is generating, the composer's
`SpeechToTextButtonState` (its transcript is written into the field) and the handler for a denied
microphone permission, so a replacement can still dictate.

`AITypingIndicator` and `SpeechToTextButton` also accept content parameters (`label` / `indicator`,
`idleContent` / `recordingContent`) for per-call-site customization. Those take precedence over the
factory.

## 🛥 What is Stream?

Stream allows developers to rapidly deploy scalable feeds, chat messaging and video with an industry leading 99.999% uptime SLA guarantee.

Stream provides UI components and state handling that make it easy to build real-time chat and video calling for your app. Stream runs and maintains a global network of edge servers around the world, ensuring optimal latency and reliability regardless of where your users are located.

## 📕 Tutorials

To learn more about integrating AI and chatbots into your application, we recommend checking out the full list of tutorials across all of our supported frontend SDKs and providers. Stream's Chat SDK is natively supported across:
* [React](https://getstream.io/chat/react-chat/tutorial/)
* [React Native](https://getstream.io/chat/react-native-chat/tutorial/)
* [Angular](https://getstream.io/chat/angular/tutorial/)
* [Jetpack Compose](https://getstream.io/tutorials/android-chat/)
* [SwiftUI](https://getstream.io/tutorials/ios-chat/)
* [Flutter](https://getstream.io/chat/flutter/tutorial/)
* [Javascript/Bring your own](https://getstream.io/chat/docs/javascript/)

## 👩‍💻 Free for Makers 👨‍💻

Stream is free for most side and hobby projects.
To qualify, your project/company needs to have < 5 team members and < $10k in monthly revenue.
Makers get $100 in monthly credit for video for free.
For more details, check out the [Maker Account](https://getstream.io/maker-account).

## License

```
Copyright (c) 2014-2026 Stream.io Inc. All rights reserved.

Licensed under the Stream License;
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   https://github.com/GetStream/stream-chat-android-ai/blob/main/LICENSE

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
