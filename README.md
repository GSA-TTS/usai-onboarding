# USAi Onboarding
Welcome to the USAi onboarding guide! The following items are decisions to be made, or implementations to work through as we work to deploy USAi to your agency. 
## Building the tech stack
As soon as the MOU is signed, we get started on building out your tenant instance. There isn’t anything we need from you immediately to get that started. 
## Meetings to expect
### Kick-off call
After the MOU is signed, we’ll schedule a kick-off call to:
- Meet members of your implementation team (e.g. project manager, tech lead, security lead, etc)
- Do a short demo of USAi for individuals who may have missed previous demos
- Walk through implementation details found in this guide
- Answer any questions you may have

Please see the [onboarding slides](https://github.com/GSA-TTS/usai-onboarding/raw/main/USAi%20_%20Partner%20Onboarding.pdf). We likely won’t walk through these in detail, but they can serve as a read-ahead.
### Single sign-on integration co-work 
Once we have the tenant instance built, and the firewalls open to your IP addresses (see below), we'll schedule a co-work with your team to connect your single sign-on solution to USAi. In this meeting you should expect:
- Partner will configure USAi as a client application in their IDP console
- We will exchange ClientID, Secret, and discovery endpoint and redirect URI
- We will setup mapping for properties (e.g. email address, name, org codes)
- We will validate that the partner can sign into the system with their IDP

**For agency SSO setup instructions, see the [USAi Single Sign-On Setup Guide](./SSO-INTEGRATION-GUIDE-CUSTOMER.md).**

For automated user and group provisioning, see the
[SCIM Provisioning Guide](./SCIM-PROVISIONING-GUIDE.md).

USAi uses Keycloak and supports:
- **OIDC (OpenID Connect)** - Recommended for modern cloud IdPs
- **SAML 2.0** - For enterprise SSO requirements
- **SCIM 2.0** - Automated user and group provisioning

### Recurring syncs
We don’t have strong preferences about how we establish this cadence and what topics to cover, but we know we do want to hear and learn from your experiences with USAi! 
## What we need from you
### Security
- **Access security package** - To access the GSA Moderate ATO security package (ATO letter, pen test results, POA&M, etc), please complete the [USAi security package access request spreadsheet](https://github.com/GSA-TTS/usai-onboarding/raw/main/(Template)%20USAi%20Security%20Package%20Access%20Request%20Spreadsheet%20V1.1.xlsx). Short-term access will be available via a pin for 7 days, but if access is needed for longer we can accommodate that too. Please return the spreadsheet to **usai-security@gsa.gov**.
- **(Optional) SSPP template** - To help agencies comply with the customer responsibility matrix in the MOU, we developed an [optional SSPP template](https://github.com/GSA-TTS/usai-onboarding/raw/main/(Template)%20USAi-Partner%20SSPP%20V1.0%20(1).docx). Please feel free to use this template if it’s helpful, or not. We do not need this returned to us.

### Firewall requests

To ensure we open up the firewall to the right egress IP addresses for your agency, please complete the [USAi firewall request spreadsheet](https://github.com/GSA-TTS/usai-onboarding/raw/refs/heads/main/(Template)%20USAi-Partner%20Firewall%20Request%20Update%20V1.2.xlsx). Please return the spreadsheet to **usai-security@gsa.gov**.
- **Note:** it usually takes the GSA team 7 days to make the firewall updates, so this item is a little time-sensitive.

### Models to deploy
USAi offers models from Anthropic, Google, Meta, OpenAI, and xAI. Model availability may change as models are added, updated, or retired. You can enable or disable models in Models Manager.

#### Model pricing

Model prices change frequently and can vary by cloud provider, deployment geography, service tier, context length, modality, and prompt-caching usage. Please refer to the cloud providers’ official pricing pages for token prices:

- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) — Anthropic Claude, Meta Llama, and applicable xAI models. For USAi deployments, review the applicable **Geo cross-region or in-region Standard** rate.
- [Google Cloud Vertex AI generative AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) — Google Gemini models. For USAi deployments, review the applicable **Non-global Standard** rate.
- [Azure OpenAI pricing](https://azure.microsoft.com/en-us/pricing/details/azure-openai/) — OpenAI models deployed through Microsoft Foundry. Review the applicable **Data Zone Standard** geography and short- or long-context pricing band.
- [Microsoft Foundry Models pricing](https://azure.microsoft.com/en-us/pricing/details/ai-foundry-models/grok/) — xAI Grok and other third-party models deployed through Microsoft Foundry.

### System prompts

You will have the ability to modify the USAi Chat’s system prompts to improve behavior, security, performance, and alignment with Federal SI requirements. [GSA's current system prompts](https://github.com/GSA-TTS/usai-onboarding/raw/main/USAi%20Chat%20_%20System%20Prompts.docx) are attached as a reference. Some notes to consider:

- We've seen these increase GSA's LLM safeguards from approximately 78% to 90%.
- To ensure optimal performance and manage costs, it is critical to keep system prompts clear and concise. Overly complex, restrictive, or lengthy prompts can degrade performance and increase operational expenses.

### API user management
The workflow for API management is not included in USAi (request, approve, assign). At this time we’ve decided to default to whatever is customary at an agency, or their preference (e.g. Jira, ServiceNow, email, etc). Agencies have discretion on how they’d like to manage this, and we’ll incorporate it into your agency-specific API documentation upon implementation. Please update the [API documentation](https://github.com/GSA-TTS/usai-onboarding/blob/main/(Template)%20USAi%20API%20guidance.docx) in the section highlighted in yellow and return it to partnerships@usai.gov.

To use the API from agents, coding tools and other OpenAI-compatible clients, see [Using the USAi API with agents and other OpenAI-compatible tools](./AGENT-TOOLS-GUIDE.md). 

## Security and Interaction log access

USAi delivers security and interaction logs to your dedicated AWS resources. You'll receive IAM credentials, SQS queue URLs, and S3 bucket names from the USAi team during onboarding.

**[Log Access Quick Start](./log-access/)** - Get up and running in 10 minutes

Additional guides:
- [Complete Log Access Guide](./log-access/log-access-guide.md) - Full setup reference with Python consumer script
- [Raw vs Redacted Logs](./log-access/raw-vs-redacted-logs.md) - Choosing between PII-redacted and full-content logs
- [Interaction Log Schemas](./log-access/examples/) - Canonical JSON Schemas and examples for both the current and upcoming split log formats
- [Security Best Practices](./log-access/security-best-practices.md) - Credential rotation, storage, incident response
- [DLQ Investigation](./log-access/dlq-investigation.md) - Dead letter queue troubleshooting
- [Architecture](./log-access/architecture.md) - How the Firehose → S3 → SNS → SQS pipeline works

> **Log consumers:** the raw interaction log format is changing — conversation content moves out of the streamed event into a separate S3 object referenced by `context_history_s3_key`. See [Upcoming change: context-history split](./log-access/raw-vs-redacted-logs.md#upcoming-change-context-history-split) for the new shapes and the consumer migration checklist.

## Additional things for you to (potentially) think about
### Privacy policy
You may want to think about what data you are comfortable with users inputting into USAi based on agency use cases, strategy, risk tolerance, and policy (e.g. CUI/ PII). Please see the USAi [privacy policy](https://www.usai.gov/privacy/) and [rules of behavior](https://www.usai.gov/rules-of-behavior/) as reference. 
### Comms
We are sharing [GSA's comms regarding our implementation of AI](https://github.com/GSA-TTS/usai-onboarding/raw/main/Sample%20GSA%20comms.docx) as reference. 
