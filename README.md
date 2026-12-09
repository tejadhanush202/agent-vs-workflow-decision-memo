
# Agent vs Workflow Decision Memo

**Author:** Teja Dhanush Tirumalla  
**Course:** AI Agentic Engineering & Forward Deployed Engineering (FDE)  
**Module:** 1 – Agent Foundations & the FDE Operating Model

## 1. Problem Description

An e-commerce company receives customer support requests
related to order tracking, refunds, payment issues,
and product inquiries. Manually processing these tickets
increases response times, operational costs, and employee
workload. Automating routine requests can improve customer
satisfaction and allow employees to focus on complex issues.

## 2. Recommended Solution

I recommend an AI-powered Workflow rather than a fully
autonomous AI Agent. Most customer support requests follow
predictable categories and established company policies.
Complex or uncertain requests should be escalated to
human support representatives.

## 3. Justification

| Factor | Justification |
|---|---|
| Complexity | Routine requests follow predefined steps. |
| Cost | Limited LLM calls reduce API expenses. |
| Reliability | Fixed steps and policy validation improve consistency. |
| Latency | Fewer model calls enable faster responses. |
| Scalability | Independent tickets can be processed concurrently. |
| Operational Risk | Human approval prevents unauthorized refunds and sensitive actions. |

An autonomous agent offers greater flexibility but introduces
additional cost, unpredictable execution paths, and operational
risks that are unnecessary for routine support requests.

## 4. Architecture Pattern

The recommended architecture is the Routing pattern.
An LLM classifies incoming tickets and directs them to
specialized workflows for billing, order tracking, refunds,
or general inquiries. Each workflow retrieves verified
information and generates a policy-compliant response.
Uncertain or sensitive requests are escalated to humans.

Customer Request → Classification → Specialized Workflow
→ Validation → Response or Human Escalation

## 5. Success Metrics

Proposed pilot targets:

- Ticket classification accuracy: at least 95%.
- Average response time: under 30 seconds for routine tickets.
- Manual workload reduction: at least 40%.
- Customer satisfaction score: at least 90%.
- Cost per ticket: 30% lower than the manual baseline.
- Unauthorized financial actions: zero.

## Conclusion

A routing-based workflow provides a predictable, scalable,
and cost-effective solution. Following the FDE operating
model, the company should validate customer needs, deploy
a small pilot, measure results, and introduce agentic
complexity only when necessary.
