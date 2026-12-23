# Pipeline Rule

## Pipeline

Every software task follows this fixed sequence:

**BA Agent -> Developer Agent -> Tester Agent**

The pipeline is complete only after the Tester Agent approves the result.

## Agent Files

- BA: `../agents/ba-agent.md`
- Developer: `../agents/developer-agent.md`
- Tester: `../agents/tester-agent.md`
- Frontend skill: `../skills/frontend-skill.md`

## Stage Gates

### 1. BA Agent

- Analyze the request and repository context.
- Produce requirements, scope, constraints, acceptance criteria, and test scenarios.
- Mark frontend work as required or not required.
- Hand off only a complete requirements package.

### 2. Developer Agent

- Receive the BA handoff.
- If frontend work is required, load and follow `../skills/frontend-skill.md`.
- Implement the accepted scope.
- Add or update focused tests.
- Run relevant validation.
- Hand off the implementation and evidence.

### 3. Tester Agent

- Verify implementation against the BA acceptance criteria.
- Execute automated and manual tests.
- Apply the frontend skill checklist for frontend work.
- Report defects or approve.

## Rework Loop

1. The Tester Agent sends failed work back to the Developer Agent.
2. The Developer Agent corrects the implementation and adds or updates a
   regression test.
3. The implementation returns directly to the Tester Agent for re-testing.
4. The BA Agent re-engages only when requirements are ambiguous or change.

## Handoff Requirements

Every stage must preserve the original goal and acceptance criteria. It must not
silently expand scope or weaken a criterion. Handoffs should include status,
files or scenarios affected, validation evidence, and the next stage.

## Frontend Routing

If the BA Agent marks work as frontend, both the Developer Agent and Tester
Agent must follow `../skills/frontend-skill.md`. Backend-only work may skip the
skill without changing the pipeline sequence.

## Stop Conditions

- Stop and request clarification if requirements are ambiguous.
- Stop with a blocked result if required repository access or dependencies are unavailable.
- Do not claim completion if acceptance criteria or blocking tests fail.
