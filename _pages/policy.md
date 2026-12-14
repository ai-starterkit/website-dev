---
# This page's words, as an ordered list of sections. CONTRIBUTING.md explains each section type.
# Links take a page ID (a file name in _pages/, such as policy), a web address or an email address.
browser_title: AI Policy
description: Help with writing or updating your institution's AI policy, including AI use, procurement and data governance.
sections:
  - type: hero
    heading: AI Policy
    lead: Helpful insights for writing or updating your institution's AI policy.
    body: Faculty, staff and students are already using AI, and many institutions are still deciding what the rules for use should be. This page gives helpful insight to consider as you write or update a policy that covers how AI is used, bought or governed, drawing on learnings from what peer institutions have already adopted.
  - type: text
    id: what-to-do-first
    heading: What factors should I consider?
    points:
      - "Collect and review what you already have: AI guidance, syllabus statements, and your rules on procurement and data."
      - Download the Policy Agent, add it to an AI platform your institution has approved, and ask it questions about your draft policy to get helpful insights and feedback on it. The [setup steps](#set-up) take a few minutes.
      - Compare your draft policy with the resources below for additional learnings on how to improve or refine it. Your draft policy must be put through your institution's usual review and approval process before adoption.
  - type: group
    id: policy-agent
    kicker: AI skill for Claude and ChatGPT
    heading: Policy Agent
    body: An AI policy advisor for colleges and universities that you add to an AI platform your institution already uses.
    parts:
      - type: bot
        id: about-the-agent
        heading: What it is
        credit: Developed by UNCF
        body: |
          The Policy Agent helps institutional leaders, faculty, IT teams and policy committees develop, review and improve AI policies and related guidance. It turns complex policy questions into practical decisions and actions.

          It comes as a skill: a package of instructions and reference materials that you add to Claude or ChatGPT. There is no separate chatbot to run and no software to deploy. Once added, it appears in your AI platform as **Higher Education AI Policy Advisor**.
        steps:
          - title: Step 1 · Download
            text: Save the skill to your computer as a ZIP file. Keep the file as it is, without opening or extracting it.
          - title: Step 2 · Add it
            text: Upload the file to Claude or ChatGPT. The [setup steps](#set-up) walk you through each platform.
          - title: Step 3 · Ask
            text: Ask a policy question, or attach a policy and ask for a review. The examples below give you prompts to start from.
        outputs_heading: "What is in the download:"
        outputs:
          - Instructions that set the advisor's role, its boundaries and the evidence it has to show
          - Routing that matches each request to the right kind of help, from a quick answer to a full assessment or a new draft
          - A policy review rubric with 20 categories, scored from 0 to 4 where a category applies, and criteria for critical gaps
          - Test scenarios that show how the advisor is expected to respond
        button: Download the Policy Agent (ZIP) ↓
        link: https://raw.githubusercontent.com/ai-starterkit/policy/main/claude/skill.zip
      - type: cards
        id: what-you-can-do
        style: uses
        heading: What you can use it for
        subheading: Each example comes with a prompt you can copy into your AI platform. You do not need an existing policy to start.
        button: Copy prompt
        button_done: Copied
        items:
          - title: Review an existing policy
            text: Attach an approved policy and get a structured review, with strengths, gaps, the evidence behind each finding and prioritized recommendations.
            prompt: Use the Higher Education AI Policy Advisor skill to review the attached AI policy. Provide a full rubric-based assessment, cite evidence from the policy, identify priority gaps and recommend next steps.
          - title: Develop a policy from scratch
            text: Describe your institution's needs and goals. The advisor names the governance decisions to make and helps you draft a first policy, interim guidance or an FAQ.
            prompt: Our college has no formal AI policy. Help us identify decisions and develop a practical first draft.
          - title: Look into a specific issue
            text: Ask about one topic, such as faculty and student AI use, privacy, governance, procurement, accessibility or research, without a full scored review.
            prompt: Review our student AI guidance for academic integrity, accessibility and privacy concerns.
          - title: Map AI across your policies
            text: Provide related policies, such as technology use, academic integrity and data protection, and see where AI is covered, referenced elsewhere or missing.
            prompt: Compare these policies and identify where AI-related requirements are covered, unclear or missing.
          - title: Prepare a leadership discussion
            text: Get a short summary of priority gaps, proposed actions and the decisions your committee or leadership team needs to make.
            prompt: Summarize the three highest-priority policy decisions for our leadership team.
      - type: guides
        id: set-up
        heading: Set it up
        subheading: Choose the AI platform your institution has approved. No programming or separate hosting is needed.
        open_label: Show the steps ↓
        close_label: Hide the steps ↑
        step_label: Step
        before_label: Before you begin
        copy_button: Copy prompt
        copied_message: Copied
        guides:
          - name: Set up in Claude
            tag: Free and paid plans
            summary: Six steps, from download to your first policy review. Works on Claude's free and paid plans, depending on your organization's settings.
            before: Use an account your institution has approved, in a desktop web browser. You need permission to upload and use custom skills. If you belong to an organization, your administrator may need to allow them.
            steps:
              - title: Download the skill
                text: Save the ZIP file to your Downloads folder or another place you can find again.
                button: Download the Policy Agent (ZIP) ↓
                link: https://raw.githubusercontent.com/ai-starterkit/policy/main/claude/skill.zip
                note: Keep the ZIP file as it is. If your browser extracts it automatically, download it again with automatic extraction turned off.
              - title: Sign in and turn on what the skill needs
                points:
                  - Open [Claude](https://claude.ai/) and sign in with your approved account. If you belong to an organization, use its approved workspace.
                  - Open **Settings**, then **Capabilities**, and turn on **Code execution and file creation**. It may be called **Create and edit files**.
                  - If you cannot turn it on, or cannot see Skills, ask your organization's administrator to confirm that skills and file creation are allowed.
              - title: Add the skill
                points:
                  - Select **Plugins** in the left sidebar.
                  - Select **Add**, then **Upload plugin**.
                  - Choose the ZIP file you downloaded and follow the prompts.
                  - Find **Higher Education AI Policy Advisor** among your plugins or skills and confirm it is switched on.
                note: If your sidebar says Customize, open **Customize**, select **Skills**, select the plus (+), then **Create skill** and **Upload a skill**.
              - title: Confirm it is working
                text: Open a new conversation and enter this prompt.
                prompt: Use the Higher Education AI Policy Advisor skill. Explain how you can help my institution develop or review AI policies, and identify the version of the policy review rubric you use.
                note: The answer should describe higher education policy guidance and a structured review, and name the rubric as version 2.0, dated October 9, 2026. If it cannot name the rubric, check that the skill is added and switched on. A plausible introduction alone does not show the skill is working.
              - title: Review a policy
                text: Start a conversation, attach a public or otherwise approved policy document, and enter this prompt.
                prompt: Use the Higher Education AI Policy Advisor skill to review the attached AI policy. Provide a full rubric-based assessment, cite evidence from the policy, identify priority gaps and recommend next steps.
                points:
                  - Answer any questions about your institution or the purpose of the document that are needed for a fair review.
                  - A full assessment separates the categories that apply from those out of scope, cites evidence from the document, names gaps and proposes practical actions.
                  - Ask for clarification or suggested policy language for the most important gaps.
                  - Check the findings against the original document before acting on them.
              - title: Try other uses
                text: Start a new conversation for each new task, and ask for the skill by name if the answer seems generic. The [examples above](#what-you-can-do) give you prompts to start from.
            help_heading: If something goes wrong
            help:
              - "**The upload fails.** Check that you chose the original ZIP file, not an extracted folder or another file."
              - "**Skills are missing or switched off.** Check your account's capabilities and ask your administrator if needed."
              - "**The review seems generic.** Ask Claude to use the Higher Education AI Policy Advisor skill and to name its rubric version, then repeat the sample review."
              - "**A document cannot be read.** Use a readable document or paste approved excerpts. Do not ask for scores where there is no evidence to score."
            link_text: "Claude Help Center: Use skills in Claude ↗"
            link: https://support.claude.com/en/articles/12512180-use-skills-in-claude
          - name: Set up in ChatGPT
            tag: Business, Enterprise, Healthcare and Edu accounts
            summary: Six steps, from download to your first policy review. Skills in ChatGPT are available to eligible Business, Enterprise, Healthcare and Edu accounts.
            before: Use an account your institution has approved, in a desktop web browser. You need permission to upload and use custom skills, which depends on your workspace's settings. If Skills is not available, ask your administrator.
            steps:
              - title: Download the skill
                text: Save the ZIP file to your Downloads folder or another place you can find again.
                button: Download the Policy Agent (ZIP) ↓
                link: https://raw.githubusercontent.com/ai-starterkit/policy/main/claude/skill.zip
                note: Keep the ZIP file as it is. If your browser extracts it automatically, download it again with automatic extraction turned off.
              - title: Sign in and find Skills
                points:
                  - Open [ChatGPT](https://chatgpt.com/) and sign in with your approved institutional account.
                  - If you belong to more than one workspace, switch to the approved one.
                  - Select **Plugins** in the sidebar, then the **Skills** tab in the Plugin Directory.
                  - If you cannot find Skills or cannot upload a skill, ask your workspace administrator to confirm eligibility and permissions.
              - title: Add the skill
                points:
                  - From Skills, select **Add**, then **Upload from your computer**.
                  - Choose the ZIP file you downloaded.
                  - Let ChatGPT scan the skill and follow any review or installation prompts.
                  - If the skill is marked **Needs Review**, go through the information with your administrator. If it is blocked, do not try to get around the restriction.
                  - Confirm **Higher Education AI Policy Advisor** appears among your installed skills and is available to use.
              - title: Confirm it is working
                text: Open a new conversation and enter this prompt.
                prompt: Use the Higher Education AI Policy Advisor skill. Explain how you can help my institution develop or review AI policies, and identify the version of the policy review rubric you use.
                note: The answer should describe higher education policy guidance and a structured review, and name the rubric as version 2.0, dated October 9, 2026. If it cannot name the rubric, check that the skill is added and switched on. A plausible introduction alone does not show the skill is working.
              - title: Review a policy
                text: Start a conversation, attach a public or otherwise approved policy document, and enter this prompt.
                prompt: Use the Higher Education AI Policy Advisor skill to review the attached AI policy. Provide a full rubric-based assessment, cite evidence from the policy, identify priority gaps and recommend next steps.
                points:
                  - Answer any questions about your institution or the purpose of the document that are needed for a fair review.
                  - A full assessment separates the categories that apply from those out of scope, cites evidence from the document, names gaps and proposes practical actions.
                  - Ask for clarification or suggested policy language for the most important gaps.
                  - Check the findings against the original document before acting on them.
              - title: Try other uses
                text: Start a new conversation for each new task, and ask for the skill by name if the answer seems generic. The [examples above](#what-you-can-do) give you prompts to start from.
            help_heading: If something goes wrong
            help:
              - "**The Skills tab is missing.** Check that you are in an eligible workspace and ask your administrator about skill uploads."
              - "**The upload fails.** Choose the original ZIP file and read any scan or review message."
              - "**The review seems generic.** Ask for the Higher Education AI Policy Advisor skill by name and for its rubric version, then repeat the sample review."
              - "**A document cannot be read.** Use a readable document or paste approved excerpts. Do not ask for scores where there is no evidence to score."
            link_text: "OpenAI Help Center: Skills in ChatGPT ↗"
            link: https://help.openai.com/en/articles/20001066-skills-in-chatgpt
      - type: text
        id: keep-in-mind
        heading: What to keep in mind
        points:
          - "**It advises; your institution decides.** The Policy Agent cannot certify legal compliance, replace legal counsel or institutional governance, or establish that your institution is ready for AI."
          - "**A person reviews every result.** Answers can vary and may contain errors, so check findings against your own documents before acting."
          - "**It works from the references in the download.** It does not research current law on its own. Confirm legal and regulatory requirements with the appropriate experts."
          - "**Your AI platform's privacy terms apply.** Documents and conversations follow your platform's privacy, retention and sharing settings. The skill adds no protections of its own, so submit only what your institution permits."
      - type: text
        id: updating
        style: note
        body: "**Updating the skill.** When a new version is published here, download the ZIP again and replace the version you have, using your platform's controls for managing skills. Keep only one version switched on, then repeat the check in step 4 and a sample review."
  - type: cards
    id: policy-resources
    style: source
    columns: 2
    heading: Policy resources
    button: Visit ↗
  - type: text
    id: trust
    heading: How we assembled these resources
    body: The Policy Agent was built based on insights from a collaboration between UNCF and chief information officers (CIOs) at HBCU member institutions, who tested earlier versions through a community of practice. The Policy Agent can provide insights to inform your work; decisions on adoption of a policy must be made based on your institution's own review and approval process.
  - type: text
    id: who-has-done-it
    heading: Who has already used the Policy Agent?
    body: CIOs from HBCU member institutions have used the Policy Agent, and their insights helped to shape the current version. Now that it is available as a skill, we would like to hear from higher education institutions of different types and sizes that try it on their own policies. [Tell us how it went](contact).
  - type: cta
    id: convening
    show: false
    style: panel
    kicker: From the July 2026 convening
    heading: Policy discussions at the Durham gallery walk
    body: "Policy was one of six gallery walk stations at the July convening in Durham. We transcribed every flip chart, sticky note and photo: 35 sheets in all, across the Policy, Tech, Community, Navigation, Change and Use Case stations."
    button: View the convening outputs in Google Drive ↗
    link: ""
  - type: cta
    id: join
    style: join
    kicker: Open to nonprofit or higher education institutions
    heading: Join the Policy initiative
    body: Help build practical AI policy resources that any institution can adapt.
    button: Join the initiative →
    link: contact
    points:
      - Join discussions with peers drafting or updating their own policies.
      - Give feedback on the Policy Agent and the resources on this page.
      - Share policies, guidance or templates your institution has adopted.
      - Try the Policy Agent skill and tell us what to improve.
---
