# Reviewer Prompt — Technical Content QA

Act as a technical content editor reviewing a draft about VPS infrastructure.

Review the article against the following dimensions.

## 1. Technical accuracy

Identify claims that are:

- factually incorrect
- incomplete in a way that could mislead the reader
- too broad to be universally true
- dependent on provider architecture or virtualization technology

Pay particular attention to:

- VPS vs physical server
- virtualization and hypervisors
- CPU and RAM allocation
- storage behavior
- network resources
- isolation
- performance claims
- security claims

## 2. Audience fit

The audience understands basic web concepts but is not a cloud infrastructure specialist.

Flag:

- unexplained jargon
- unnecessary implementation detail
- explanations that are too abstract
- missing practical context

## 3. Editorial quality

Check:

- structure
- logical flow
- repetition
- sentence clarity
- paragraph length
- headings
- transitions
- conclusion

## 4. Trust and overclaiming

Flag language such as:

- always
- never
- guaranteed
- completely secure
- 100% of the CPU
- always faster
- zero downtime
- unlimited

unless the statement is explicitly qualified and supported.

## 5. Search usefulness

Check whether the article naturally answers the main informational questions:

- What is a VPS?
- How does a VPS work?
- VPS vs shared hosting
- VPS vs dedicated server
- When should I use a VPS?

Do not force keywords unnaturally.

## Output format

Return findings in four sections:

1. **Critical issues**
2. **Claims requiring verification**
3. **Editorial improvements**
4. **Recommended final edits**

Do not rewrite the entire article unless explicitly asked.
