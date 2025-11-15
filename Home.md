Welcome to the rpg-cli wiki!

# Documentation Guide

## Wiki vs /docs

| Purpose                             | Repo Markdown | GitHub Wiki |
| ----------------------------------- | ------------- | ----------- |
| Technical docs tied to code         | ✅ Yes        | ❌ No       |
| Architecture decisions              | ✅ Yes        | Optional    |
| Tutorials for players               | ❌ No         | ✅ Yes      |
| Long documents / narrative content  | ❌ No         | ✅ Yes      |
| Team-internal design notes          | Optional      | Optional    |
| Release-specific documentation      | ✅ Yes        | ❌ No       |
| Public-facing general documentation | Optional      | ✅ Yes      |


## Sequence Diagram Guide

### Core Components of a sequence diagram

1. **Actors**

    External users or systems that interact with your system.  
    Shown as stick figures or named boxes at the top.

    _Example:_
    * Player
    * External API
    * User

1. **Objects / Participants / Lifelines**

    Represent classes, components, or systems that send/receive messages.

    _They appear as:_
    * A name box at the top
    * A dashed vertical line ↓ representing their lifetime

    _Example:_
    * GameLoop
    * SceneManager
    * MainMenuScene

1. **Lifeline**

    The dashed vertical line under each participant that shows existence over time.

1. **Activation / Execution Bars**

    Thin rectangles on lifelines showing when an object is active (processing a message).  

    _Used to indicate the duration of:_
    * method execution
    * computations
    * waiting for responses

1. **Synchronous Messages**

    Regular method calls.  
    Drawn with a solid line + filled arrowhead.  

    _Example:_  
    `GameLoop -> Scene: render()`

1. **Return Messages**

    Indicate a return value or completion.
    Drawn with a dashed line + open arrowhead.

    _Example:_  
    `Scene --> GameLoop: nextScene`

1. **Asynchronous Messages**

    Represent parallel or async actions.  
    Shown as solid line + open arrowhead.

    _Used for:_  
    * events
    * callbacks
    * message queues

1. **Self Messages**

    When a participant calls a method on itself.  
    Looping arrow back to its own lifeline.

    _Example:_  
    `GameLoop -> GameLoop: stop()`

1. **Blocks / Combined Fragments**

    These represent logic:
    * alt  
    Mutually exclusive branches (if/else).  
    * opt  
    Optional (like an if without else).  
    * loop  
    Repeating logic (like a while loop).  
    * par  
    Parallel behavior.  

    _Example:_
    ~~~
    alt input is Exit
        stop()
    else
        process
    end
    ~~~

1. **Notes**

    Annotations explaining logic.

    Example:
    * note right of Scene: render UI

1. **Destroy marker (X)**

    Shows object termination.

### Sample Sequence Diagram

```mermaid
sequenceDiagram
    actor User as Actor(User)
    participant A as Object A
    participant B as Object B
    participant C as Object C

    Note over User,A: Basic components of a sequence diagram
    Note over B,C: Messages, lifelines, and fragments

    User->>A: Synchronous Message<br/>methodCall()
    A-->>User: Return Value

    A->>A: Self Message<br/>selfOperation()

    A->>B: Message to another object
    B-->>A: response()

    A--)C: Asynchronous Message

    Note over A: Activation bar during execution

    rect rgb(230,230,230)
        Note over A,B: Combined fragments (control logic)
        alt Condition true
            A->>B: alt branch call
        else Condition false
            A->>C: else branch call
        end
    end

    loop Repeated Behavior
        B->>B: Loop processing
    end

    opt Optional Behavior
        C->>A: optional callback
    end

    Note right of C: Notes can describe behavior

    C->>C: cleanup()
    C->>X: destroy

```