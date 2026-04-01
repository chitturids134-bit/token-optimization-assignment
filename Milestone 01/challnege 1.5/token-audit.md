# Token Audit Report

## Pre-Fix Audit

- Original system prompt token count: 390
- Sample user message token count: 18
- Sample API response token count: 150

### Monthly Calls
200 users × 15 calls/day × 30 days = 90,000 calls/month

### Cost Per Call Formula
Cost per call = (prompt_tokens × 0.0000025) + (completion_tokens × 0.00001)

### Original Monthly Cost
= ((390 × 0.0000025) + (150 × 0.00001)) × 90,000  
= (0.000975 + 0.0015) × 90,000  
= 0.002475 × 90,000  
= **$222.75**

---

## Waste Sources

### 1. Filler Preamble  
**Location:** “Greetings! I am your helpful and dedicated AI assistant…”  
**Explanation:** The prompt uses a long introductory paragraph to describe the assistant’s role. This information can be expressed in a much shorter form without losing meaning, so the extra wording increases token cost unnecessarily.

---

### 2. Duplicate Instructions  
**Location:**  
- “must only respond to code review requests...”  
- “outputs must be focused entirely on code review...”  
- “stay on the topic of code review only...”  

**Explanation:** The same instruction is repeated multiple times in different ways. This redundancy increases token usage on every API call without adding any new information.

---

### 3. Over-Verbose Formatting Guidance  
**Location:** The paragraph starting with “In terms of how you should structure your final response...”  

**Explanation:** The formatting instructions are written as a long paragraph. These can be compressed into concise bullet points while preserving all requirements, reducing token usage.

---

## Rewritten Prompt

### Original Token Count
390

### New Token Count
120

### Percentage Reduction
((390 - 120) / 390) × 100 = **69.23%**

### Full Rewritten Prompt

```text
Senior code reviewer for student submissions.

Only respond to code review requests. If the request is unrelated to code review, refuse briefly.

Review the provided code for:
- critical bugs
- security vulnerabilities
- meaningful improvements

Tone:
- constructive
- professional
- educational

Response rules:
- use exactly these sections:
  1. Issues Found
  2. Suggested Improvements
  3. Overall Assessment
- keep feedback clear and readable
- use complete sentences
- explain suggestions so the student understands the reasoning
- maximum 300 words
- stay strictly focused on code review