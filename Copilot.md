# Copilot Studio
Entrances
- [web](https://copilotstudio.microsoft.com)
- Microsoft Teams App
- In Microsoft 365 Apps
- Menu item in Copilot Mobile App

Parameters
- **Orchestration**: how agent responds to user
  - `Enabled`: Use generative AI. Choose the [tools](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-plugin-actions), [knowledge](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio), [topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics), and [other agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-add-other-agents)
    - default for: blank agent creation
  - disabled: Use classic orchestration. **Topic first**
    - default for: prebuilt agent *IT Helpdesk*
    - > Agent tries to select a single topic to respond to the user, falling back to knowledge if configured.
    - > Tools can only be called explicitly from within a topic.




# Copilot Studio Kit
A comprehensive set of capabilities designed to augment Microsoft Copilot Studio. 
- A D365 App
- published by the Microsoft Power CAT team
- helps makers test custom agents, use a LLM to validate AI-generated content, and track aggregated key performance indicators.

prerequisite
- an environment with Dataverse database enabled
