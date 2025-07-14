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

License？
- 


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
