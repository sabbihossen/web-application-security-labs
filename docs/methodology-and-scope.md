# Methodology and Scope

## Assessment context

This is a portfolio case study of controlled training exercises documented in the supplied lab report. It is not a penetration test of a real organisation, and no production system was assessed.

## Scope

**Included**
- Secure code review fundamentals.
- PyGoat SQL Injection login challenge.
- SSTI concepts and safe rendering guidance.
- Defensive recommendations and evidence documentation.

**Excluded**
- Testing public or third-party systems.
- Persistence, destructive actions, or data extraction beyond the lab objective.
- Reuse of credentials or secrets.
- Claims about production exploitability.

## Workflow

1. Review the exercise objective and the lab's permitted scope.
2. Identify the application entry point and relevant input.
3. Observe the application response using non-destructive tests.
4. Explain the likely root cause at the code and data-flow level.
5. Recommend a secure implementation.
6. Preserve screenshots only when they provide useful evidence and do not expose secrets.
7. State evidence gaps and limitations clearly.

## Tool and environment context

The source report identifies PyGoat and Kali Linux for both lab topics. The SQLi section includes screenshots of the environment and login workflow. The SSTI section describes the test method but leaves screenshot placeholders.

## Evidence integrity

The SQLi screenshots are extracted from the source report and retained as original image files. They are not presented as screenshots captured by a different tool or on a different date. No screenshots were invented for the SSTI section.
