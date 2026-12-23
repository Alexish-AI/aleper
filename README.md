# AlePer

**English** · [Русский](README.ru.md)  |  [Alexish AI](https://github.com/Alexish-AI)

Alexish Perception is an experimental browser automation project built around the Model Context Protocol (MCP). An agent observes and interacts with a page. The user sets permissions and can stop the session.

**Status** · Research prototype evaluated on test sites.

## Checking a quote request

> “Fill in the supplier’s form for a quote on 12 L12S LED modules. Show me the request before you send it.”

1. **Prepare the form.** The agent fills in the fields. Typing into a form and submitting it have separate permissions.
2. **Ask the user.** The control panel shows the destination and the data the agent intends to send. Submission waits for the user’s decision.
3. **Check the outcome.** After approval, the agent submits the form and looks for an acknowledgement on the page.

## What counts as success?

| What the page shows after submission | Conclusion |
| --- | --- |
| “Request #417 received.” | The site acknowledged the request and supplied a reference number. |
| The form stays open with the city field highlighted. | Submission is unconfirmed. The agent needs the city. |

The session log lets the user compare the action, its expected outcome and what appeared on the page.

## Feedback and contact

[Discussions](https://github.com/Alexish-AI/aleper/discussions) · [Ask a question](https://github.com/Alexish-AI/aleper/discussions/new?category=q-a) · [Suggest an idea](https://github.com/Alexish-AI/aleper/discussions/new?category=ideas) · [Report a bug](https://github.com/Alexish-AI/aleper/issues/new)

For private inquiries and business proposals, email [contact@alexish.ru](mailto:contact@alexish.ru).

---

*This example uses a fictional supplier. The repository describes the prototype. Source code and session logs remain private.*
