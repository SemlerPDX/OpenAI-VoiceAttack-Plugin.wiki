
# ChatGPT Main Flow

```mermaid
graph TD;
    id1{{ChatGPT}}-->GetInput;
    GetInput-->Timeout;
    Timeout-->ChatComplete;
    GetInput-->UserInput;
    GetInput-->ExistingCommand;
    UserInput-->WhisperAudioToText;
    UserInput-->SendInput;
    WhisperAudioToText-->SendInput;
    SendInput-->GetResponse;
    SendInput-->ExistingCommand;
    GetResponse-->ChatComplete;
    GetResponse-->InternalResponders;
    GetResponse-->ExternalResponder;
    InternalResponders-->ChatComplete;
    InternalResponders-->ExternalResponder;
    ExternalResponder-->ChatComplete;
    ExistingCommand-->ChatComplete;
    ChatComplete-->id2[\PluginCallEnd/];
    ChatComplete-->LoopSession;
    LoopSession-->id1{{ChatGPT}};
    LoopSession-->|Timeout|WaitForProfile;
    WaitForProfile-->|''Hey VoiceAttack''|id1{{ChatGPT}};
```

<br />

 &nbsp; &nbsp; &nbsp; | &nbsp; [(return to context)](Plugin-Context#chatgpt-request) &nbsp; | &nbsp; [(table of contents)](Home#Table-of-Contents) &nbsp; |

<br />

## GetInput Expanded

```mermaid
flowchart TD;
    id1{{ChatGPT}}-->GetInput;
    GetInput-->AlreadySet;
    GetInput-->ProfileDictationStart;
    GetInput-->PluginDictationStart;
    ProfileDictationStart-->|*Bypass|StoreInput;
    PluginDictationStart-->StoreInput;
    StoreInput-->ProfileDictationStop;
    StoreInput-->PluginDictationStop;
    StoreInput-->|*Bypass|UserInput;
    ProfileDictationStop-->UserInput;
    PluginDictationStop-->UserInput;
    AlreadySet-->UserInput;
    UserInput-->WhisperTranscribe;
    UserInput-->WhisperTranslate;
    UserInput-->RawTextInput;
    WhisperTranscribe-->SendInput;
    WhisperTranslate-->SendInput;
    RawTextInput-->SendInput;
```

<br />

 &nbsp; &nbsp; &nbsp; | &nbsp; [(return to context)](Plugin-Context#chatgpt-request) &nbsp; | &nbsp; [(table of contents)](Home#Table-of-Contents) &nbsp; | &nbsp; [(back to top)](#) &nbsp; |

<br />

## GetResponse Expanded

```mermaid
graph TD;
    SendInput-->GetResponse;
    GetResponse-->LogChat;
    GetResponse-->SpeakChat;
    GetResponse-->ExternalResponder;
    GetResponse-->ChatComplete;
    LogChat-->ChatComplete;
    LogChat-->SpeakChat;
    SpeakChat-->ChatComplete;
    SpeakChat-->ExternalResponder;
    ExternalResponder-->ChatComplete;
```

<br />

 &nbsp; &nbsp; &nbsp; | &nbsp; [(return to context)](Plugin-Context#chatgpt-request) &nbsp; | &nbsp; [(table of contents)](Home#Table-of-Contents) &nbsp; | &nbsp; [(back to top)](#) &nbsp; |

<br />

## Speech/Sound Feedback

```mermaid
graph TD;
    id1{{ChatGPT}}-->GetInput;
    GetInput-->OpenAI_TTS_PreListen;
    GetInput-->SessionLooped/NotSet;
    OpenAI_TTS_PreListen-->SendInput;
    SessionLooped/NotSet-->SendInput;
    SendInput-->OpenAI_TTS_PreProcess;
    SendInput-->OpenAI_TTS_PreProcess=NotSet;
    OpenAI_TTS_PreProcess-->GetResponse;
    OpenAI_TTS_PreProcess=NotSet-->GetResponse;
    GetResponse-->|3-7sec|ReturnResponse;
    ReturnResponse-->SpeakChat;
    ReturnResponse-->SpeakChat=False;
    SpeakChat-->ChatComplete;
    SpeakChat=False-->ChatComplete;
    ChatComplete-->Wait/LoopSession;
    Wait/LoopSession-->GetInput;
    ChatComplete-->PluginCallEnd;
```

<br />

 &nbsp; &nbsp; &nbsp; | &nbsp; [(return to context)](Plugin-Context#chatgpt-request) &nbsp; | &nbsp; [(table of contents)](Home#Table-of-Contents) &nbsp; | &nbsp; [(back to top)](#) &nbsp; |

---

<br /><br /><br /><br />

---
# ChatGPT.Raw Flow

```mermaid
graph TD;
    id1{{ChatGPT.Raw}}-->HasInput;
    HasInput-->SendInput;
    SendInput-->EmptyInput;
    EmptyInput-->Responded;
    SendInput-->GetResponse;
    GetResponse-->ExternalResponder;
    GetResponse-->Responded;
    ExternalResponder-->Responded;
    Responded-->ChatComplete;
    Responded-->WaitForProfile;
    WaitForProfile-->ChatComplete;
    ChatComplete-->PluginCallEnd;
    ChatComplete-->LoopSession;
    LoopSession-->HasInput;
```

<br />

 &nbsp; &nbsp; &nbsp; | &nbsp; [(return to context)](Plugin-Context#raw-chatgpt-request) &nbsp; | &nbsp; [(table of contents)](Home#Table-of-Contents) &nbsp; | &nbsp; [(back to top)](#) &nbsp; |

<br />
