# Day 01: Prompt Engineering Practical Exercise

## Objective

Understand how prompt structure and context influence
Generative AI responses.

## Scenario

Investigate Kubernetes pod restarts using a GenAI assistant.

## Prompt 1: Basic Prompt

```text
Why is my Kubernetes pod restarting?
```

### Observations

The model provided:

- A possible OOMKilled explanation
- Basic kubectl troubleshooting commands
- General remediation suggestions

### Limitations

- Minimal context was provided in the prompt.
- The response referenced OOMKilled despite the prompt
  not explicitly providing that information.
- The response may have relied on earlier conversation context.
- Root cause confirmation still requires Kubernetes evidence.

## Prompt 2: Structured Prompt

```text
Act as a Senior Kubernetes SRE.

Application: FastAPI
Pod status: CrashLoopBackOff
Restart count: 12
Last termination reason: OOMKilled

Explain:

1. Confirmed observations
2. Possible root causes
3. Investigation commands
4. Safe remediation options

Do not assume the root cause without evidence.
```

### Observations

The model generated:

- Confirmed observations
- Multiple possible root causes
- Detailed Kubernetes troubleshooting commands
- Memory investigation recommendations
- Safe remediation options
- Production safety considerations

### Strengths

- Better contextual understanding
- Clearer troubleshooting structure
- Better separation of facts and hypotheses
- More actionable investigation steps

### Limitations

- Response was lengthy.
- Some recommendations were not immediately relevant.
- Root cause still requires actual metrics and logs.

## Comparison

| Criteria | Basic Prompt | Structured Prompt |
|---|---|---|
| Context | Limited | Detailed |
| Troubleshooting | Basic | Comprehensive |
| Root cause analysis | Limited | Multiple hypotheses |
| Commands | Few | Detailed |
| Production safety | Basic | Stronger |
| Response length | Short | Long |

## Key Learnings

1. Prompt structure influences response quality.
2. Providing context improves specificity.
3. Role prompting helps guide the response.
4. Constraints help reduce unsupported assumptions.
5. AI-generated troubleshooting requires validation.
6. Longer responses are not necessarily better.
7. Production changes require evidence and approval.

## Conclusion

The structured prompt produced a more useful
Kubernetes troubleshooting response.

However, neither response establishes the actual
root cause without supporting Kubernetes evidence.

This exercise demonstrates the importance of
context, constraints, and output formatting
in prompt engineering.

## Exercise Status

- [x] Tested basic prompt
- [x] Tested structured prompt
- [x] Compared generated responses
- [x] Identified potential unsupported assumptions
- [x] Documented key learnings