# Reusable Prompt Templates

## Role–Task–Context–Constraints–Format
> Role: Act as [role].  
> Task: [specific action].  
> Context: [background and audience].  
> Constraints: [length, tone, scope, exclusions].  
> Output format: [table/list/steps/report].  
> Quality check: State assumptions, identify missing information, and do not invent facts.

## Few-shot template
> Follow the pattern in these examples.  
> Input: [example 1]  
> Output: [desired output 1]  
> Input: [example 2]  
> Output: [desired output 2]  
> Now apply the same pattern to: [new input].

## Output control
> Use only these headings: [headings]. Keep each section under [limit]. If information is unavailable, say "Information not provided" instead of guessing.

## Refinement checklist
- Is the task specific?
- Is the audience and skill level clear?
- Is enough context supplied?
- Are constraints explicit?
- Is the output format defined?
- Does the prompt address uncertainty?
- Can the response be evaluated?
