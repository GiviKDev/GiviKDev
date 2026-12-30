# Givi Kesanashvili

**Principal Platform Engineer & AI Architect** · Tbilisi, Georgia · [LinkedIn](https://www.linkedin.com/in/givikesanashvili/) · [Engineering notes](https://givikdev.github.io/)

I build AI applications and the platforms they run on. I work in C# and TypeScript, set up infrastructure with Terraform, and stay involved after deployment. My favorite debugging question is **what happened after the API returned success?**

Take a document upload. I want to trace it through ingestion and indexing, prove the right tenant can find it, and check that another tenant cannot. If the trace reveals an unnecessary call or a retry that hid a failure, that gives me a concrete change to make in the code.

## Open source

| Project | A question you can test | Start here |
| --- | --- | --- |
| [Engineering Harness](https://github.com/GiviKDev/engineering-harness) | Does a failing test actually stop a merge? Compare a repository’s settings with its shared baseline and local rules. | [Run the policy check](https://github.com/GiviKDev/engineering-harness#try-a-change-that-should-fail) |
| [GiviKDev.OAuth](https://github.com/GiviKDev/oauth) | How can an MCP client connect when the identity provider requires a preregistered client? The ASP.NET Core library handles discovery and leaves token issuance upstream. | [Read the integration test](https://github.com/GiviKDev/oauth/blob/main/tests/OAuth.Mcp.Tests/McpOAuthServiceCollectionExtensionsTests.cs) |
| [Agent Usage](https://github.com/GiviKDev/agent-usage) | What happens to token counts when one coding session spans two issues and two pull requests? The offline TypeScript prototype keeps shared and unassigned calls visible. | [Run the VS Code demo](https://github.com/GiviKDev/agent-usage#try-it-in-vs-code) |

## Production engineering

- **Azure AI Foundry.** I built a multi-tenant retrieval platform and automated tenant setup with Terraform. Onboarding went from two to three weeks to about 15 minutes.
- **Amazon Bedrock AgentCore.** I built a highly available Langfuse deployment with ClickHouse, then led the move to managed observability. I also work on agent workflows, tool access and MCP integration.
- **Developer tooling.** I worked with seven teams across roughly 30 repositories to standardize how they build, version and release software. I still write the checks and work through failures with the teams using them.
