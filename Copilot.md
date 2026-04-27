# Copilot Studio
Copilot Studio is part of 
- includes formerly [Power Virtual Agent](https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/microsoft-power-virtual-agents-now-part-of-microsoft-copilot-studio/) of [Power Platform](https://github.com/davidkhala/power/wiki/Power-Platform)
- Integrate with M365 Copilot
  - > Copilot for Microsoft 365 customers will be able to use Copilot Studio for customization to provide tailored responses and workflows for unique scenarios.
- Is different from *M365 Copilot*/*Copilot*

Entrances
- [web](https://copilotstudio.microsoft.com)
- Power Platform

Parameters
- **Orchestration**: how agent responds to user
  - `Enabled`: Use generative AI. Choose the [tools](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-plugin-actions), [knowledge](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio), [topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics), and [other agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-add-other-agents)
    - default for: blank agent creation
  - disabled: Use classic orchestration. **Topic first**
    - default for: prebuilt agent *IT Helpdesk*
    - > Agent tries to select a single topic to respond to the user, falling back to knowledge if configured.
    - > Tools can only be called explicitly from within a topic.
    - > You must use **question nodes** in **topics** to author messages prompting the user for any required information.
    - > You must use **message nodes** in **topics** to author messages responding to the user (or call a tool from a topic).


## Pricing
[License](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing#getting-started-in-copilot-studio) entitlement can be in one of following methods
- Copilot Studio user license (free based on paid dependency). 
  - The admin assigns this license to the maker in the [Microsoft Admin Center](https://admin.microsoft.com/#/users). 
  - You need a Copilot Studio tenant [prepaid message pack subscription](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing#buy-a-tenant-license) before you can get this user license.
- Be of `Copilot Studio authors` role in [Power Platform Admin Center](https://admin.powerplatform.microsoft.com/manage/tenantsettings).
- Microsoft 365 Copilot license ($30 per user per month)
- Copilot Studio [trial license](https://learn.microsoft.com/en-us/microsoft-copilot-studio/sign-up-individual)

Add-on OpEx beyond license cost
- `Copilot Studio pay-as-you-go` model by [billing policy associated with your Azure subscription](https://learn.microsoft.com/en-us/power-platform/admin/pay-as-you-go-set-up)
  - $0.01 per message.
  - Meter Name: `Pay As You Go Copilot Credit`
- `Copilot Studio prepaid message subscription`
  - Message packs: $200 per tenant per month for 25,000 messages.
- 两种模式可以混合采用：The pay-as-you-go meter starts counting after you use your message pack entitlements.
## Pipelines
prerequisite
- > Target Environments in pipelines must be enabled as [Managed Environments](https://github.com/davidkhala/power/wiki/Power-Platform#managed-environments).

# Copilot Studio Kit
A comprehensive set of capabilities designed to augment Microsoft Copilot Studio. 
- A D365 App
- published by the Microsoft Power CAT team
- helps makers test custom agents, use a LLM to validate AI-generated content, and track aggregated key performance indicators.

prerequisite
- an environment with Dataverse database enabled

# Terminated: Copilot in M365
> Microsoft announced on March 17 that starting April 15, 2026, Copilot Chat will no longer appear inside Word, Excel, PowerPoint, or OneNote.
> - Copilot Chat remains available via web browser, Windows desktop app, and mobile app
- Copilot Chat in Outlook remains available and is expanding to provide broader help across inbox and calendar content
- Existing Copilot Chat history is not affected
