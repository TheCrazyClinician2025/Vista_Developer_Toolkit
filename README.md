# VistA Developer Toolkit
A modern python version tribute to the decades of legacy in VistA history.

## Purpose
The VistA Developer Toolkit was created to make it easier for non-technical people-professional developers 
and vibe-developers—to interact with VistA’s RPC Broker and core functionality. 
While VistA systems across the country are transitioning to the new cerner platform, the reality is simple:

**VistA ran VA healthcare for decades. That legacy deserves tools that make it accessible, understandable, and useful until the very last day it is needed.**

 
## What problem does it solve?
For many years, creating notes, retrieving data, and calling RPCs required repetitive steps, custom scripts, or outdated utilities. Although VistA is being phased out, thousands of clinicians, analysts, and developers still rely on it daily.

This toolkit fills a long-standing gap:
- It simplifies RPC connectivity
- It avoids repeated configuration
- It provides clear entry points for building workflows
- It treats VistA with the respect a 20-year system deserves
- It opens the door for VistA to interface with modern programming languages such as python

## The Secret Sauce: A Single Shared RPC Client in the global root directory

```
                           +-------------------------+
                           |       vista_api.py      |
                           |   RPC Broker Singleton   |
                           |       get_client()       |
                           +-------------+-------------+
                                         |
   ------------------------------------------------------------------------
   |                       |                         |                    |
+----------------+  +---------------------+  +------------------+  +------------------+
| Writing Notes  |  | Clinical Notes      |  | Reading Labs     |  | Patient Lookup   |
|  (TIU Builder) |  | Retrieval (TIU)     |  |  + LOINC Mapping  |  | (Name, DOB, SSN) |
+----------------+  +---------------------+  +------------------+  +------------------+
```

Inside `vista_api.py`, we added a clean `get_client()` function—without rewriting or changing the existing logic.
This allows all functionalities to inherit the vista_rpc_client and lets every module automatically 
inherit the same secure, authenticated RPC connection.

Instead of asking each script to:
- load the cipher,
- read environment variables,
- open sockets,
- perform handshakes,
- and manage reconnections,

the toolkit now does this **once**, centrally.

## Simplicity is Better
To get started on adding more RPC functionality, any module can simply do:
```python
from vista_api import get_client
vista = get_client()
```

The isolation and global inheritance makes the toolkit easier to use and far more consistent.

## Example Usage (TIU Note Creation)
```python
from tiu_create_note import NoteBuilder

builder = NoteBuilder()

note_ien = builder.create_note(
    dfn="12345",
    title_match="outside",
    text_lines=[
        "This note was generated using the VistA Developer Toolkit.",
        "A small modern wrapper for a historic system.",
    ]
)
```

## Who Is This Toolkit For?
### Non-Developers
- Clinicians
- Analysts
- Administrative staff

If you can read Python examples, you can automate simple VistA actions.

### Professional Developers
- Python-focused engineers
- Integration teams
- Researchers
- Clinical application developers

The design supports modular expansion: TIU, writing notes,placing Orders, Scheduling, Labs, Vitals, and more.

## Folder Structure
```
Vista_Developer_Toolkit/
│
├── vista_api.py                 # RPC broker, cipher loader, singleton get_client()
├── cipher.txt                   # Encryption/Decryption lookup table for RPC Broker
├── README.md                    # Motivation, architecture, usage examples
├── LICENSE.txt                  # Vista RPC broker license (OMAR Code)
│
├── Writing_Vista_Notes/         # Functionality to create notes into Vista
│   ├── tiu_create_note.py        
│   └── how_to_use_example.py    # Developer‑friendly example
│
├── Look_up_DFN_with_Name_DOB/   # to locate Vista patients for incoming faxes, vista users, etc
│   ├── example_how_to_lookup_patient.py
│   ├── example_last4_lookup.py
│   ├── example_quick_easy_patient_lookup.py
│   ├── last_4_lookup.py
│   ├── lookup_vista_patient.py  
│   └── name_dob_lookup.py
│  
│
├── Reading_From_Vista/          # reads vista notes and labs
│   ├── Clinical_Notes/
│   │   ├── clinical_notes_module.py
│   │   │       # Retrieves TIU notes using internal RPC client
│   │   │       # Provides structured JSON output
│   │   │       # Converts FileMan timestamps → ISO8601
│   │   │       # No vista_client passed anywhere — uses get_client() internally
│   │   ├── example_how_to_use_clinical_notes_module.py
│   │   │       # Developer example for indexing & reading TIU notes
│   │   └── quick_easy_note_pull.py
│   │           # Clinician‑friendly script for fast note retrieval (DFN-based)
│   │
│   ├── Labs/
│   │   ├── labs_reader.py
│   │   │       # High-level VistA laboratory results reader
│   │   │       # Retrieves raw labs via RPC and maps them to LOINC
│   │   │       # Internalizes the RPC broker using get_client()
│   │   │       # Produces standardized, analytics-friendly output
│   │   ├── loinc_lookup.py
│   │   │       # Loads LOINC_table.csv
│   │   │       # Performs exact/fuzzy matching for VistA → LOINC mapping
│   │   ├── LOINC_table.csv
│   │   │       # Lookup table of standardized lab tests and codes
│   │   ├── example_how_to_use_lab_reader.py
│   │   │       # Developer example: retrieving labs with full metadata
│   │   └── simple_lab_pull.py
│   │           # Clinician‑friendly lab retrieval script  
│   │
│   └── (More functional data readers can be added here)
│
└── Ordering labs, meds imaging, consults -any other future modular functional requests or feedback ideas welcomed...
```

## Closing Thought
Although VistA is transitioning to newer systems, its impact on patient care over two decades is immeasurable. This toolkit honors that history by giving the legacy system a modern, clean, and reusable interface—one that should have existed long ago.

VistA may be decommissioned soon, but while it is still alive and in production, the people who rely on it every day and the developers deserve tools that allow VISTA a level playing field to participate in today’s innovations.


