Analyze the entire conversation history and produce a single comprehensive Technical Specification document.

Requirements:

* Treat the specification as the authoritative project source of truth.
* Extract and consolidate all requirements, decisions, constraints, clarifications, assumptions, edge cases, examples, and implementation instructions mentioned anywhere in the conversation.
* Reorganize scattered information into a clear, professional structure.
* Remove duplicates, contradictions, obsolete discussions, brainstorming, and conversational noise.
* Convert implicit requirements into explicit statements when they are clearly supported by the conversation.
* Preserve all important details, even if they were mentioned only once.
* Do not describe implementation progress, completed work, previous attempts, fixes, debugging sessions, or development history.
* Write the specification as if no implementation has been performed yet.
* Do not reference the conversation, messages, participants, or chronology.
* Do not use phrases such as "the user said", "it was decided", "previously implemented", or similar historical wording.
* Present everything as current requirements and expected behavior.

Suggested structure:

1. Project Overview
2. Goals and Objectives
3. Functional Requirements
4. Non-Functional Requirements
5. Business Rules
6. Data Model / Entities
7. API / Interfaces
8. User Flows
9. Edge Cases
10. Validation Rules
11. Configuration
12. Security Requirements
13. Performance Requirements
14. Acceptance Criteria
15. Open Questions / Missing Information

Output only the final specification in clean Markdown.
