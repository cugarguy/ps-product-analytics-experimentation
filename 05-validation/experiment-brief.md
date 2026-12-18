# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. A proposed experiment, not a completed test.

## Method

**Method:** A/B test, with new trial users randomly assigned equally to current onboarding or the new question-first onboarding flow.

**Why:** There is one clear change to test: the onboarding experience. Random assignment gives us a comparison for paid conversion. Keep pricing, acquisition treatment, and each user's 90-day trial the same across groups. The course's original scenario uses a reverse trial; this test assumes the proposed 90-day trial applies to both groups and does not test trial length at the same time.

## Hypothesis + primary metric

**Hypothesis:** If we replace the current onboarding with a flow that helps new trial users answer a specific financial question, we expect a higher trial-to-paid conversion rate than with the current onboarding.

**Primary metric:** Trial-to-paid conversion rate: the percentage of all randomly assigned new trial users who become paying customers by the end of their individual 90-day trial plus a seven-day payment-completion window. Include users who abandon onboarding in the denominator.

**Supporting metric:** Activation rate: the percentage of assigned trial users who successfully import financial data and run at least one financial model before their individual trial ends. Both actions must belong to the same user in the same trial. This is the rate corresponding to the course's North Star count. Track whether the result also answers the user's chosen business question through usability feedback.

**Success threshold:** At least a 1 percentage-point increase in paid conversion versus the control group, with sufficient statistical evidence to support the result. For example, 2% to 3% is a 50% relative improvement. The comparison uses the observed control rate, not a guaranteed 2% baseline. The threshold is a proposed business decision, not an outcome established by the supplied data.

## Guardrail + read date

- **Guardrail:** Onboarding abandonment rate must not increase by more than 2 percentage points versus control. Define abandonment as starting onboarding without completing it within seven days. The 2-point tolerance is a proposed design choice.
- **Read date:** Evaluate each user's conversion at the end of their own 90-day trial, allowing seven additional days for payment completion. Read the final experiment result after the required sample has been enrolled and the last enrolled user has completed that observation window. Recruitment time plus 97 days determines the final read date. Set the calendar date before launch once traffic and enrollment dates are known.
- **Feasibility:** A conventional two-sided 5% significance test with approximately 80% power to distinguish 2% from 3% conversion requires roughly 3,800 users per group. At roughly 500 total trial starts per month, recruiting both groups would take about 15 months, followed by the final user's observation window. This is a planning estimate, not a scheduled experiment. Earlier activation reads can inform learning but do not establish paid-conversion success.

## Next moves

- **If it clears the threshold:** Confirm the guardrail is within tolerance and the statistical evidence supports the paid-conversion improvement, then roll out the onboarding change and monitor subsequent conversion and retention.
- **If it does not:** Distinguish an inconclusive result from evidence that the change did not achieve the target. Compare converters and non-converters on reaching the useful financial answer and on onboarding drop-offs, then revise the next hypothesis. If the guardrail worsens beyond tolerance, investigate the friction before rollout.

No experiment has been launched and no conversion or retention improvement has been measured.
