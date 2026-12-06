# JobLens

JobLens checks job postings against your resume, from inside Claude. Paste links into Claude, and for each posting it answers three questions: **Can I apply? How well do I fit? What am I missing?**

![JobLens in Claude Desktop: five job links screened into the ones you can apply to, the one it is not sure of and the ones you can't, each ruled-out posting with the sentence that rules it out](media/demo.gif)

## What it does

- **Can I apply?** The posting's hard constraints are extracted, each with the sentence it came from: term length, start date, degree, graduation, languages, work authorization and deadline. Plain rules compare them with yours. A posting you can't apply to is shown with the sentence that rules you out.
- **How well do I fit?** Each requirement is judged met, partial or missing, with a quote from your resume as evidence. A quote that is not in the resume is rejected. The score is computed by code from the verdicts, not given by the model.
- **What am I missing?** Gaps are counted by skill across all your postings, with the sentences that ask for each. Advice turns the top ones into a plan: a project, a resume line to rephrase, or a course.
- **An agent for clients without a model of their own.** In Claude, Claude chains the tools itself. Any other client, such as a web page or `curl`, can ask JobLens's own agent instead (`POST /ask`). It chooses between SQL filters, search over the postings' text and gap counts, and cites each posting it names; a citation that did not come from one of its tools is removed.

After screening, ask what to learn across the postings you can apply to:

![Asking Claude which skills are missing most across the postings you can apply to: PyTorch first, in 4 postings and required in all of them, each skill with a sentence from a posting that asks for it](media/gaps.gif)

You use it from Claude Desktop or Claude Code. JobLens is an MCP server with 14 tools, and a Skill tells Claude how to chain them: screen a batch, explain each posting you can't apply to, then plan what to learn.

## How it works

![Architecture: Claude calls the MCP server on your machine, which calls the API on AWS. The API writes to DynamoDB and queues each posting on SQS. A worker Lambda fetches, extracts and judges it with Claude on Bedrock, then copies it to Aurora PostgreSQL with pgvector, which the API reads.](architecture.svg)

- **Write path.** A batch of links is stored in DynamoDB with conditional writes, and each posting is queued on SQS. A worker Lambda fetches the page, extracts it into a versioned schema, and judges it against your resume. Both are structured output from Claude Haiku 4.5 on Bedrock, at temperature 0. The worker then copies the result to Aurora PostgreSQL, with the posting's text in chunks embedded by Titan.
- **Read path.** Claude calls the MCP server on your machine, which calls the REST API. Filters, search, gap counts and the agent read from PostgreSQL.
- **A posting is extracted once and shared.** The extractor and the judge are versioned. When either improves, a posting is brought up to date the next time it is used, and its old scores are kept.
- **The agent has limits.** At most 6 model calls, 40,000 tokens and 25 seconds a question. A posting it cites must have come from one of its tools in that run.
- **Search is hybrid.** pgvector similarity and PostgreSQL full-text search, fused by reciprocal rank.
- **Releases.** Every merge to `main` becomes a versioned Lambda release, which goes live after a manual approval and can be rolled back. The infrastructure is Terraform.
- **Tests.** 741 unit tests, and 91 integration tests against DynamoDB Local, ElasticMQ and PostgreSQL with pgvector in Docker.

## Measured

| What | Data | Result |
|---|---|---|
| Search over posting text | 105 postings, 32 labelled queries | Hybrid: recall@5 0.80, MRR 0.95. Vector alone: 0.69 and 0.87 |
| The agent | 33 questions, 3 runs each | Passed every check in 86 of 99 runs. Median 4.9 s and mean $0.014 a question |

Measured in November 2026, on real postings, with Claude Haiku 4.5 and Titan Text Embeddings V2 on Bedrock.

## Built with

Python 3.12 · FastAPI · Pydantic AI · MCP · AWS Lambda, API Gateway, SQS, DynamoDB, Aurora PostgreSQL with pgvector, Bedrock · Terraform · CodePipeline · GitHub Actions

## Code

The code is in a private repository. I can share it on request.
