# Figma Design Journey Validation Agent

## Context

The team wants to determine whether an AI agent can accelerate the website design process by learning from a designer’s historical Figma changes. The goal is to validate this approach quickly and determine if it is worth further investment. Current work has diverged from the intended problem statement, and the focus needs to return to evaluating the designer’s actual design journey and change history.

## Description

Validate whether an AI agent can generate a design close to the current final Figma version by using historical Figma change logs as a knowledge base and intermediate design snapshots as inputs, so that designer iteration time can be significantly reduced. The outcome should provide a clear go/no-go decision on whether this approach is viable.

## Acceptance Criteria
- Identify the total number of available Figma snapshots or historical design states.
- Retrieve and catalog all available snapshots from the selected Figma project.
- Use each snapshot as an input to the agent.
- Use the complete Figma change history as the agent knowledge base.
- Generate a predicted final design for each snapshot.
- Compare each generated design against the current final Figma design.
- Display generated designs alongside the actual final design for visual evaluation.
- Document similarity observations for each snapshot iteration.
- Demonstrate whether earlier snapshots contain sufficient information for the agent to reconstruct the final design.
- Provide a recommendation to either continue investing in the approach or discontinue it based on the results.

## Reference
[Soofi XYZ Team Kit](https://github.com/soofi-xyz/soofi-xyz-team-kit)
