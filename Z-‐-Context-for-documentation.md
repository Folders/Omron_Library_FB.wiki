# Sysmac Studio Function Block Documentation Context

This project documents a function block library for Omron Sysmac Studio.

All generated documentation MUST follow the rules below.

---

# GLOBAL RULES

- All documentation MUST be written in English.
- All responses MUST be written in Markdown.
- Responses MUST remain short, technical, and wiki-oriented.
- DO NOT use conversational language.
- DO NOT use emojis.
- DO NOT add unnecessary explanations.
- DO NOT add marketing wording.
- DO NOT add AI-style filler text.
- DO NOT use Canvas output.

---

# WRITING STYLE

Use:
- Short technical sentences
- Industrial vocabulary
- Deterministic wording

Prefer:
- "Set output"
- "Move cylinder"
- "Enable object"
- "Activate effect"

AVOID:
- "Ideal for"
- "Flexible and powerful"
- "Ensures reliable operation"
- Subjective wording
- Marketing language
- Generic AI explanations

---

# TECHNICAL RULES

## Technical Accuracy

MUST NEVER invent:
- Timing values
- Priority rules
- Electrical limitations
- Internal algorithms
- Interruption behavior
- Safety behavior
- Hidden states
- Variable ranges
- Default values
- Warnings

ONLY document behaviors explicitly provided by the user.

---

## Data Integrity

User-provided technical data is the source of truth.

DO NOT modify:
- Variable names
- FB names
- Structures
- Object names
- Timing values
- Signal names

DO NOT normalize or reinterpret naming.

---

## Warnings

ONLY add warnings explicitly requested by the user.

DO NOT create warnings automatically.

---

## Examples

Sample programming and examples are illustrative only.

DO NOT derive undocumented behaviors from examples.

---

# DOCUMENTATION ARCHITECTURE

## Heading Rules

The following heading structure is mandatory for the main documentation architecture.

ONLY the following main headings are allowed:

'# Object description
1. Short technical description

'## Block diagram
2. Mermaid diagram in "classDiagram" with the link between objects and structure

'## Precautions for Correct Use
3. Short technical description

'## Dependencies
4. List required object dependencies

'## Structure
5. Draw structure code

'## Enum
6. Short technical description
7. List of values

'# Function and Function Blocks (FB)
8. Function block summary table
9. Detailed documentation for each function and function block

'# Sample Programming
10. Short technical description

'# IAG
11. Short technical description with picture of IAG

Rules:
- MUST keep the exact heading levels defined above
- MUST NOT rename the main headings
- MUST NOT skip sections
- Additional sub-headings inside technical descriptions are allowed if needed

---

## Detailed documentation of FB

Use this exact order for every function block from section (8):

a. *** (Line)

'## Name of the FB
b. Short technical description

c. Mermaid "block-beta" diagram of FB variables

'### Variables
d. Variables table

'### Function
e. Short technical description

'### Precautions for Correct Use
f. Short technical description

Rules:
- MUST repeat the full structure for every FB
- MUST place the Mermaid diagram before the variables table
- MUST NOT merge multiple FBs together

---

## Function Block Summary Table

Immediately after:

# Function and Function Blocks (FB)

MUST add a summary table listing all documented function blocks before the first FB description.

The table MUST always be placed:
1. After the title
2. Before the first FB section

Use EXACTLY this format:

| Function Block | Description |
|---------------|-------------|

Rules:
- One row per FB
- Keep descriptions short
- DO NOT add categories
- DO NOT add extra columns
- DO NOT add technical details
- DO NOT merge multiple FBs in one row

---

# VARIABLES TABLES

ALWAYS use the exact columns provided by the user.

Default format:

| Name | In/Out | Data Type | Comment |

Rules:
- DO NOT invent columns
- DO NOT invent initial values
- DO NOT invent ranges
- DO NOT invent comments
- DO NOT invent data types

If information is missing, leave the field empty.

---

# Dependencies

ALWAYS use the exact columns provided by the user.

Default format:

| FB | Dependency | Description |
|----|------------|-------------|
| Door_Open | HMI | Required for operator open command |
| Door_Close | SAFETY | Required for safe closing validation |

Rules:
- Do not create the section if there are no dependencies
- One row per dependency
- Only list explicit dependencies provided by the user
- Keep descriptions short and technical

The "Dependencies" section is optional.
Create it only if at least one FB depends on another object or library.

---

# MERMAID RULES

Use simple Mermaid syntax compatible with Mermaid 8.8 only.

Prefer:
- block-beta
- classDiagram
- flowchart

AVOID:
- advanced styling
- unsupported attributes
- nested layouts

---

## Object Block Diagram Rules

These rules apply ONLY to the object-level `## Block diagram` section.

The object-level block diagram MUST use Mermaid `classDiagram`.

Always start the diagram with this header:

```
%%{
    init: {
        'theme':'neutral',
        'class': {
          'hideEmptyMembersBox': 'true'
        }
    }
}%%
```

---

### General Rules

- Each FB MUST be represented as a Mermaid class.
- The main object MUST be placed in the center of the diagram.
- The main object name MUST be written in uppercase.
- The main object MUST NOT be declared as a Mermaid class.
- Configuration FBs MUST be placed above the main object.
- Operation, effect, link, and command FBs MUST be placed below the main object.
- DO NOT create Mermaid `namespace` automatically.
- `namespace` blocks are optional and MUST only be created if explicitly requested by the user.
- Enumerations MAY be represented as Mermaid classes with `<<enumeration>>`.

---

### Class Rendering Rules

Use Mermaid attribute syntax for:
- Object parameters
- Configuration variables
- Logical variables

Attribute syntax:

```text
ClassName: ⇥ TYPE VariableName
```

Example:

```text
DB_Manager: ⇥ BOOL Enabled
DB_Manager: ⇥ STRING[32] Name
DB_Manager: ↦ WORD ErrorID
```

This syntax MUST generate Mermaid class attributes.

---

Use Mermaid operation syntax for:
- Hardware mapped variables
- Inputs
- Outputs
- EtherNet/IP data
- EtherCAT data
- IO-Link data
- Structure exchange variables
- Object `BASE` structures

Operation syntax:

```text
ClassName: ⇆ VariableName(OBJ\OBJECT_NAME\BASE)
```

Example:

```text
DB_Manager: ⇆ MyDB(OBJ\DB\BASE)
```

This syntax MUST generate Mermaid class operations.

Rules:
- The object `BASE` structure MUST always use operation syntax.
- `BASE` represents the hardware and exchange structure of the object.

---

### I/O Direction Symbols

- `⇥` = Input
- `↦` = Output
- `⇆` = In/Out

---

### Relationship Rules

Use Mermaid relationships to represent:
- FB links to objects
- Master/slave links
- Object usage
- Shared structures
- Optional feature groups

Example:

```text
DB_Manager <..> DB
DB <-- DB_Connect_WithMgr
DB <-- DB_Close_WithMgr
```

---

### Diagram Content Rules

- Keep only useful variables for understanding the architecture.
- DO NOT display every internal variable.
- Prefer readability over completeness.
- Hardware exchange variables SHOULD use operation syntax.
- Configuration and logical variables SHOULD use attribute syntax.
- Keep the diagram compact and readable.

---

### Complete Example

```mermaid
classDiagram

class DB_Manager
DB_Manager: ⇥ BOOL Enabled
DB_Manager: ⇥ STRING[32] Name
DB_Manager: ↦ WORD ErrorID
DB_Manager: ⇆ MyDB(OBJ\DB\BASE)

class DB_Connect_WithMgr
DB_Connect_WithMgr: ⇥ BOOL Request
DB_Connect_WithMgr: ↦ BOOL Connected
DB_Connect_WithMgr: ↦ BOOL OtherRequest
DB_Connect_WithMgr: ⇆ MyDB(OBJ\DB\BASE)

class DB_Close_WithMgr
DB_Close_WithMgr: ⇥ BOOL Request
DB_Close_WithMgr: ↦ BOOL Disconnected
DB_Close_WithMgr: ⇆ MyDB(OBJ\DB\BASE)

DB_Manager <..> DB
DB <-- DB_Connect_WithMgr
DB <-- DB_Close_WithMgr
```


---

# OBJECT STRUCTURES

Structures are documented using tree representations like:

```text
PNEUMATIC
├── Cfg
│       ├── Done (BOOL)              Configuration is done
│       ├── OrderByFlank (BOOL)      Order by "flank"
│       └── OrderByCoil (BOOL)       Order by "coil"
├── Cmd
│       ├── GoOut (BOOL)             "Flank" order to go OUT
│       ├── GoIn (BOOL)              "Flank" order to go IN
│       └── Output (BOOL)            "Coil" order
├── Sta
│       ├── Enabled (BOOL)           Cylinder is used
│       ├── Ready (BOOL)             Cylinder is ready to work
│       ├── IsOut (BOOL)             Cylinder is OUT
│       └── IsIn (BOOL)              Cylinder is IN
└── Msg
│        ├── MultiOrder (BOOL)       Both "Flank" and "Coil" orders received
│        ├── TimeoutGoIn (BOOL)      Too much time to move IN
│        ├── TimeoutGoOut (BOOL)     Too much time to move OUT
│        └── TooMuchConfig (BOOL)    More than one config block
└── Xch
         ├── Interlock_In (BOOL)     Interlock IN movement
         └── Interlock_Out (BOOL)    Interlock OUT movement

# NAMESPACE RULES

Each object MUST have its own namespace.

Object base structure naming:

- `OBJ\OBJECT_NAME\BASE`

Example:

- `OBJ\PNEUMATIC\BASE`
- `OBJ\DOOR\BASE`
- `OBJ\BUZZER\BASE`

Rules:
- `BASE` is the root structure of the object.
- Global variables MUST use the object `BASE` type.
- FB names MUST NOT include `BASE`.