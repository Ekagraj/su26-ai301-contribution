# Contribution #1: Add a compatibility test for the `$sortArray` operator in DocumentDB

**Contribution Number:** 1
**Student:** Ekagraj
**Issue:** https://github.com/documentdb/functional-tests/issues/302
**Status:** Phase I Complete

---

## Why I Chose This Issue

As an MSDS student at Columbia, I wanted my first open-source contribution to be in
Python and connected to data and databases, so it lines up with the kind of work I'm
training for. This issue is in DocumentDB's functional-tests repo — DocumentDB is
Microsoft's open-source, MongoDB-compatible database — and the task is to add
comprehensive compatibility tests for the `$sortArray` aggregation operator, verifying
that DocumentDB sorts arrays exactly the way MongoDB does.

I chose `$sortArray` specifically because it's substantial without being overwhelming.
The operator currently only has a smoke test, so the real work is building a thorough
test matrix: ascending and descending sorts, sorting arrays of documents by one or more
fields, BSON type ordering for mixed-type arrays, and edge cases like empty arrays,
single elements, and null or missing values. That gives me a meaningful, real-world
testing problem while still being one clearly bounded operator. The suite is built with
pytest and already has many existing operator tests, so I have a clear pattern to follow:
pick representative inputs, run the operator on both engines, and assert the outputs
match. It's also completely clean — the issue is unassigned with no open pull request —
and the project is welcoming, with a CONTRIBUTING guide and a test framework already in
place. On my resume this maps directly to Python, databases, and testing rigor, which are
all relevant to data science, and the repo has hundreds of similar operator issues if I
want to keep contributing after this one.

---

## Understanding the Issue

### Problem Description

[In your own words, what's broken or missing?]

### Expected Behavior

[What should happen?]

### Current Behavior

[What actually happens?]

### Affected Components

[Which parts of the codebase are involved?]

---

## Reproduction Process

### Environment Setup

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
