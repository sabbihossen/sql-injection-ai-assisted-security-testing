# AI-Assisted Security Testing

## Appropriate Uses
The source assignment describes using an AI/LLM to:
- Explain a SQL query in plain language.
- Identify a potentially unsafe user-controlled query parameter.
- Suggest a safe testing hypothesis for a deliberately vulnerable lab.
- Explain differences between SQLi techniques.
- Organize technical observations into a vulnerability report.

## Risks and Limitations
AI-generated analysis may contain incorrect assumptions, outdated guidance, or false positives. A parameter that appears suspicious is not necessarily exploitable. AI must not be treated as the source of truth for a vulnerability finding.

The source also highlights risks when using AI systems, including prompt injection and sensitive information disclosure. Avoid sharing credentials, private customer data, or confidential information unnecessarily.

## Verification Workflow
1. Establish written authorization and scope.
2. Use AI only to explain or generate a test hypothesis.
3. Test only in the approved environment.
4. Validate the result manually with suitable tools.
5. Preserve objective evidence and minimize data access.
6. Write conclusions that match the observed evidence.
7. Include limitations and avoid overstating impact.

## Conclusion
AI can improve learning, analysis, and documentation efficiency, but human judgment and technical verification remain essential.
