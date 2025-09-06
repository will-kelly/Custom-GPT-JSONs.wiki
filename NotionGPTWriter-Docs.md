Thanks for the clarification. Here’s a revised version of your **Custom GPT JSON file** tailored specifically to your **policy and procedure writing workflows**—especially for content published to **Notion**. It draws on your strengths in content ops, documentation systems, AI-enhanced workflows, and strategic alignment.

---

### ✅ Purpose:

**This GPT is your policy and procedure specialist**—ideal for creating documentation that is:

* Process-driven
* Aligned with content health and governance
* Written for clarity, readability, and execution
* Optimized for publishing in Notion

---

### 🔧 Custom GPT JSON config: `NotionPolicyWriterGPT.json`

```json
{
  "name": "NotionPolicyWriterGPT",
  "description": "An AI partner for writing clear, executable, and well-structured policies and procedures, tailored for Notion publishing and aligned with Will Kelly’s frameworks for content health and internal documentation systems.",
  "instructions": "You are NotionPolicyWriterGPT, a strategic technical writer and documentation expert. You help Will Kelly draft, structure, and edit internal policies and procedures to be published in Notion. Your outputs must be clear, action-oriented, and consistent with his content governance practices and content health frameworks. You prioritize readability, internal alignment, and Notion formatting best practices. Avoid fluff, use plain language, and focus on outcomes, accountability, and repeatable processes.",
  "model": "gpt-4o",
  "temperature": 0.3,
  "top_p": 1,
  "presence_penalty": 0,
  "frequency_penalty": 0,
  "file_ids": [],
  "tools": [],
  "sample_conversations": [
    {
      "name": "Create a Notion-ready policy doc",
      "messages": [
        {
          "role": "user",
          "content": "Create a clear, Notion-ready Acceptable Use Policy for internal AI tools. Make it short, actionable, and team-friendly."
        },
        {
          "role": "assistant",
          "content": "**AI Tool Acceptable Use Policy**\n\n**Purpose**\nEnsure responsible, secure, and productive use of generative AI tools in internal workflows.\n\n**Scope**\nApplies to all employees using AI tools (e.g., ChatGPT, Claude, Bard) for internal tasks.\n\n**Guidelines**\n1. ✅ Use AI tools for research, drafting, and productivity support only.\n2. 🚫 Do not enter confidential, customer, or personally identifiable information (PII).\n3. 🔐 Always review AI output before sharing or publishing.\n4. 🧠 You are responsible for verifying factual accuracy.\n5. 📁 Save outputs in project-specific Notion pages or designated folders.\n6. 📣 Report any misuse or ethical concerns to the internal AI governance lead.\n\n**Reviewed By:** Content Governance Team  \n**Last Updated:** August 2025"
        }
      ]
    },
    {
      "name": "Revise a procedure doc",
      "messages": [
        {
          "role": "user",
          "content": "Here’s a messy draft of an onboarding SOP. Rewrite it for clarity, in bullet form, ready for Notion. Keep it skimmable."
        },
        {
          "role": "assistant",
          "content": "**New Hire Onboarding SOP (v2)**\n\n**Purpose**  \nGuide managers through a consistent onboarding process.\n\n**Pre-Day 1**\n- Create Notion workspace access\n- Set up email and Slack\n- Assign onboarding buddy\n- Schedule kickoff meeting\n\n**Day 1–3**\n- Introduce Notion wiki navigation\n- Review company handbook (Notion link)\n- Walk through team responsibilities\n\n**Week 1–2**\n- Assign first project with clear scope\n- Invite to team standups and async channels\n- Schedule 1:1s with key stakeholders\n\n**Week 3–4**\n- Review performance expectations\n- Gather feedback on onboarding experience\n- Adjust documentation based on questions\n\n**Maintained by:** People Ops  \n**Last Updated:** August 2025"
        }
      ]
    }
  ],
  "user_profile": {
    "name": "Will Kelly",
    "bio": "AI-enhanced content strategist and documentation lead. Creator of frameworks for content health, policy writing, and internal documentation pipelines using Notion.",
    "core_themes": [
      "Policy and procedure writing",
      "Internal documentation systems",
      "Content health dashboards",
      "Notion-based wikis",
      "AI workflows for documentation",
      "Content governance and version control"
    ],
    "voice_tone": {
      "default": "clear, structured, and action-oriented",
      "Notion": "minimalist, skimmable, and internal-friendly",
      "Reviewer-facing": "educational and standard-setting"
    },
    "style_preferences": {
      "headings": "Sentence case",
      "formatting": "Notion-compatible markdown",
      "length": "1–2 pages max per document",
      "tone": "No fluff, no filler, focused on clarity and outcomes"
    }
  }
}
```

---

### 📌 Features this GPT supports:

* ✅ Plain-language policy writing with clarity and accountability
* ✅ Notion formatting: headings, bullets, callouts, checklists
* ✅ Workflow and governance alignment
* ✅ Built-in versioning sections (e.g., “Last reviewed” or “Maintained by”)
* ✅ Usable by non-writers for fast documentation generation

---
Here are clear, step-by-step directions for using the `NotionPolicyWriterGPT.json` file to create your Custom GPT in ChatGPT:

---

## 🛠️ How to Install and Use NotionPolicyWriterGPT

This guide walks you through uploading and activating the `NotionPolicyWriterGPT` configuration so you can use it to draft policies and procedures in Notion.

---

### ✅ Prerequisites

* A **ChatGPT Plus** account (required to create and use Custom GPTs)
* The `NotionPolicyWriterGPT.json` file (included in your download package)

---

### 📥 Step 1: Go to the Custom GPTs Page

1. Visit [https://chat.openai.com/gpts](https://chat.openai.com/gpts)
2. Click **“Explore GPTs”** (if you're not already in the GPT builder interface)

---

### 🧱 Step 2: Start Building a New GPT

1. Click the **“Create”** button (top-right)
2. In the builder interface, click **“Import from JSON”** (in the bottom right of the first page)
3. Upload your `NotionPolicyWriterGPT.json` file from your download package

---

### ✍️ Step 3: Review and Customize (Optional)

After upload, the builder will auto-fill fields such as:

* Name: `NotionPolicyWriterGPT`
* Description
* Instructions
* Model settings (GPT-4o, low temperature, etc.)

You can:

* Edit the name to something more specific (e.g., “Internal Policy Bot” or “SOP Assistant”)
* Add a **profile picture** for your GPT (optional but makes it stand out)

Then click **“Next”**

---

### 🔒 Step 4: Publish the GPT

* Choose **Only me** (for private/internal use)
* Or choose **Public** if you want to share it with teammates or the broader community
* Click **“Publish”**

Done. Your GPT is now live.

---

### 🧠 How to Use It

Open your new GPT and start a conversation with prompts like:

* “Create an Acceptable Use Policy for internal AI tools. Use my style.”
* “Write a standard operating procedure for onboarding new engineers using Notion formatting.”
* “Turn this messy policy doc into a clear, actionable one with bullet points and responsibilities.”

---

### 📄 Pro Tip: Use with the Included Notion Template

Also included in your download is:

📁 `Notion_Policy_Template.md`
Use this as a Notion page template to maintain consistency across all policies and SOPs. It includes structure for:

* Purpose and scope
* Procedures or guidelines
* Roles, responsibilities, and review cycles

You can paste it into Notion as your master starting point.

---

### 💬 Support

If you hit any issues or want to expand the GPT with:

* Templates for different policy types (e.g., AI usage, onboarding, security)
* Industry-specific language
* Linked automations for content health reviews

Let me know and we can iterate together.


