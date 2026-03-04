# Description of object

The **STATE** object manages a **machine state system** inspired by the PackML model.

It provides a simplified implementation of PackML while **removing the hierarchical layers of state machines**, making it easier to integrate in PLC programs while keeping a standardized behaviour.

The object centralizes:

- **Commands** requesting state transitions  
- **Current machine state**  
- **State validation and diagnostics**

The behaviour of the state machine is defined by the **`State_Config`** function block, which specifies:

- Which states are used
- How the internal state management operates

State transitions are executed through dedicated **command function blocks**, each corresponding to a PackML transition (for example `StateCmd_Reset`, `StateCmd_Clear`, etc.).

When the machine is in a **transient state** (such as *Starting*, *Stopping*, or *Resetting*), the **`State_CmdSC`** function block is used to trigger the transition toward the next stable state.

Finally, the **`State_Summarize`** function block allows linking a **Master state machine** with one or several **Slave machines**, ensuring consistent state propagation across equipment.


## Structure
General structure
``` 
STATE
├── Cfg
│    ├── Used_Resetting (BOOL)              - State "Resetting" is used
│    ├── Used_Starting (BOOL)               -  State "Starting" is used
│    ├── Used_Holding (BOOL)                - State "Holding" is used
│    ├── Used_Held (BOOL)                   - State "Held" is used
│    ├── Used_UnHolding (BOOL)              - State "UnHolding" is used
│    ├── Used_Suspending (BOOL)             - State "Suspending" is used
│    ├── Used_Suspended (BOOL)              - State "Suspended" is used
│    ├── Used_UnSuspending (BOOL)           - State "UnSuspended" is used
│    ├── Used_Aborting (BOOL)               - State "Aborting" is used
│    ├── Used_Clearing (BOOL)               - State "Clearing" is used
│    ├── Used_Stopping (BOOL)               - State "Stopping" is used
│    ├── Used_Completing (BOOL)             - State "Completing" is used
│    ├── Used_Completed (BOOL)              - State "Completed" is used
│    ├── Opt_SuspendToHeld (BOOL)           - State can move from "Suspend" to "Held"
│    └── IsSlave (BOOL)                     - Machine state is a slave
├── Cmd
│    ├── Reset (BOOL)                       - Order to change state from Stopped to IDLE
│    ├── Start (BOOL)                       - Order to change state from IDLE to Execute
│    ├── Stop (BOOL)                        - Order to change state to Stopped
│    ├── Hold (BOOL)                        - Order to change state from Execute to Held
│    ├── UnHold (BOOL)                      - Order to change state from Held to Execute
│    ├── Suspend (BOOL)                     - Order to change state from Execute to Suspended
│    ├── UnSuspend (BOOL)                   - Order to change state from Suspended to Execute
│    ├── Complete (BOOL)                    - Order to change state from Execute to Completed
│    ├── Abort (BOOL)                       - Order to change state to Aborted
│    ├── Clear (BOOL)                       - Order to change state from Aborted to Stopped
│    ├── SC (BOOL)                          - State complete order
│    └── SC_From (OBJ\eState)               - Change of which states
├── SlaveCmd
│    └── (OBJ\State_Command)                - Commands received when object is slave, same as Cmd
├── Sta
│    ├── Work (BOOL)                        - After Abort
│    ├── Ready (BOOL)                       - After Stop
│    └── Run (BOOL)                         - After Idle
├── Lock
│    ├── Aborting (BOOL)                    - Lock master "Aborting" state
│    ├── Clearing (BOOL)                    - Lock master "Clearing" state
│    ├── Resetting (BOOL)                   - Lock master "Resetting" state
│    ├── Starting (BOOL)                    - Lock master "Starting" state
│    ├── Stopping (BOOL)                    - Lock master "Stopping" state
│    ├── Holding (BOOL)                     - Lock master "Holding" state
│    ├── UnHolding (BOOL)                   - Lock master "UnHolding" state
│    ├── Suspending (BOOL)                  - Lock master "Suspending" state
│    ├── UnSuspending (BOOL)                - Lock master "UnSuspending" state
│    └── Completing (BOOL)                  - Lock master "Completing" state
├── Value (OBJ\eState)                      - Current state value
├── IsClearing (BOOL)                       - Clearing state
├── IsStopped (BOOL)                        - Machine is stopped
├── IsStarting (BOOL)                       - Machine is starting
├── IsIdle (BOOL)                           - Operation prepared
├── IsSuspended (BOOL)                      - Machine suspended from EXECUTE
├── IsExecute (BOOL)                        - Machine running
├── IsStopping (BOOL)                       - Transition to STOPPED
├── IsAborting (BOOL)                       - Transition to ABORTED
├── IsAborted (BOOL)                        - Machine aborted
├── IsHolding (BOOL)                        - Transition EXECUTE → HELD
├── IsHeld (BOOL)                           - Machine held
├── IsUnHolding (BOOL)                      - Transition HELD → EXECUTE
├── IsSuspending (BOOL)                     - Transition EXECUTE → SUSPENDED
├── IsUnSuspending (BOOL)                   - Transition SUSPENDED → EXECUTE
├── IsResetting (BOOL)                      - Transition STOPPED → IDLE
├── IsCompleting (BOOL)                     - Transition EXECUTE → COMPLETED
└── IsCompleted (BOOL)                      - Machine work completed

```