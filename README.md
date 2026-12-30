# Givi Kesanashvili

**Principal Platform Engineer & AI Architect** · Georgia

I build AI platforms on Azure and AWS. I work across the application, infrastructure and delivery pipeline, from the first prototype to the tools teams use to operate it in production.

A question I like to ask during design reviews is **what would prove this works for the user?** Take a document upload. The API can return success while the indexing worker is still running. I want to know when the document becomes searchable, whether a second tenant can see it, and which trace explains a failure.

## Open source

### [Engineering Harness](https://github.com/GiviKDev/engineering-harness)

A CI check can run on every pull request without blocking a single merge. I built an offline checker that compares repository settings with a shared baseline and each team's additional requirements. It reports missing controls while preserving stricter local rules.

[Run the policy example](https://github.com/GiviKDev/engineering-harness/tree/main/harness) · [Read the rollout guide](https://github.com/GiviKDev/engineering-harness/blob/main/docs/repository-as-code.md)

### [GiviKDev.OAuth](https://github.com/GiviKDev/oauth)

An ASP.NET Core library for connecting MCP clients to enterprise identity providers. I kept token issuance with the identity provider and validation with the resource server. The library handles discovery and adapts the registration flow for providers that require a preconfigured client.

[Explore the architecture](https://github.com/GiviKDev/oauth/blob/main/docs/005-architecture.md) · [Read the MCP integration test](https://github.com/GiviKDev/oauth/blob/main/tests/OAuth.Mcp.Tests/McpOAuthServiceCollectionExtensionsTests.cs)

## What I work with

I use Microsoft Foundry and Amazon Bedrock AgentCore for agent workflows, retrieval and tool integration. My day-to-day stack includes C#, .NET, TypeScript, Terraform, Kubernetes and OpenTelemetry. I also mentor engineers and help teams turn architecture decisions into checks they can run locally and in CI.

[Engineering notes](https://givikdev.github.io/) · [LinkedIn](https://www.linkedin.com/in/givikesanashvili/)
