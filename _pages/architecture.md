---
# This page's words, as an ordered list of sections. CONTRIBUTING.md explains each section type.
# Links take a page ID (a file name in _pages/, such as policy), a web address or an email address.
browser_title: Technology Architecture
description: Figure out which tools and architectures fit the problems you want AI to solve, starting with the systems you already run.
sections:
  - type: hero
    heading: Technology Architecture
    lead: This section provides example enterprise AI stacks and other resources that could be helpful for broad-access institutions, such as community colleges and HBCUs, with templates and tools that may make them attainable for institutions with limited technical capacity.
    body: Most institutions already pay for systems with AI built in, and new tools arrive constantly. Planning your institution’s architecture can help inform the choice of what fits an institution’s problems, budget and team.
  - type: text
    id: what-to-do-first
    heading: What factors should I consider?
    points:
      - Name two or three problems you want AI to help solve, such as slow answers to common student questions or hours spent on manual data entry.
      - List what you run today, including AI features already built into products you use, and gather any diagrams or documentation.
      - The Architecture Bot (accessible to higher education institutions by request) may provide helpful insight into your institution’s needs and environment.
      - Review the Architecture Bot’s suggestions with your IT team and the people who will use the solution.
  - type: bot
    id: architecture-bot
    heading: Architecture Bot
    credit: Developed with Ed Advancement and a working group of campus technology leaders
    body: The Architecture Bot may provide insights that help institutional IT teams turn AI use cases into candidate early architectures. Higher education institutions may request access where indicated.
    steps:
      - title: Step 1 · Describe
        text: "The problems you want to solve with AI, and your current environment: diagrams, documentation or a few quick questions."
      - title: Step 2 · Map capabilities
        text: The bot translates your use cases into the capabilities your institution may consider, described independently of any product or vendor.
      - title: Step 3 · Compare options
        text: Several candidate architectures are suggested, each with the capabilities it could cover, its potential tradeoffs and the criteria that might favor it.
    outputs_heading: "Each option the Architecture Bot suggests includes:"
    outputs:
      - A short summary of each candidate architecture
      - A diagram of the main components and how data moves between them
      - How each candidate architecture might work and connect to your current systems
      - Which capabilities a candidate architecture might cover, and which it leaves open
      - "Potential tradeoffs: cost, staffing and skills, time to value, vendor lock-in, privacy and security, and accuracy risk"
      - Helpful insights for when an institution might choose a candidate architecture
    button: Request access to the Architecture Bot →
    link: https://shrsvc.educationfinanceinstitute.org/register/?id=8252012c-94e7-48e3-9cd0-1cc8d4ee324f
  - type: text
    id: trust
    heading: How we assembled these resources
    body: "The Architecture Bot output includes a description of the capabilities of each candidate architecture it proposes your institution may consider in deciding on its desired solution. The output for every option also lists its potential tradeoffs: cost, staffing, vendor lock-in, privacy and accuracy risk. The current version of the Architecture Bot was developed through a collaboration of Ed Advancement with a working group of campus technology leaders who tested each version. The suggestions output by the Architecture Bot can be a helpful starting point for your IT team's own planning."
  - type: examples
    id: example-architectures
    heading: Who has already done it?
    subheading: The campus technology leaders working group is reviewing reference architectures from other institutions and this section may be modified to add them. Has your institution built an AI architecture others could learn from? Tell us.
    examples:
      - title: Large State University
        show: false
        tags:
          - Campus chat interface
          - Research university
          - Students · Faculty
        diagram: large-state-university
        facts:
          - term: Users
            text: "31,400: 30,000 students and 1,400 faculty"
          - term: Cost and timeline
            text: Target of $3 per user per month. About six months of build, from March 2025 to launch in September 2025.
          - term: What it would take elsewhere
            text: An existing cloud agreement, a small in-house technical team plus a retrieval partner, a FERPA review with a no-training-on-student-data commitment, and a narrow starting scope tied to a clear cost case.
          - term: Source
            text: AWS Public Sector Blog, vendor case study. Last checked 24 September 2026.
    cards:
      - id: snapshot-template
        show: false
        tag: Snapshot template
        heading: Every example covers eight fields
        fields:
          - What it is
          - Institution type
          - Who has access
          - Number of users
          - How it's built
          - Cost and timeline
          - What it would take elsewhere
          - Source and date last checked
      - id: tech-station
        show: false
        tag: From the July 2026 convening
        heading: The Tech station flip charts
        body: All five sheets from the Tech station at the Durham gallery walk, transcribed and paired with the original photos.
        button: View in Google Drive ↗
        link: ""
  - type: text
    id: open-stack
    badge: Early stage
    heading: Toward an open education AI stack
    body: |-
      Over time, the working group plans to extend this work into a fuller toolkit that provides insights into designing and adopting a long-term AI stack. That work may include analyzing gaps in today’s market and identifying open-source components that may address that gap along with information that institutions may use to make decisions about their own environments.

      No working group leads this part of the work for the kit yet. The case studies below provide examples of platforms and the institutions already working with them.
  - type: cards
    id: stack-examples
    style: source
    columns: 3
    heading: Platforms and institutions using them
    subheading: Examples from the field, listed for reference.
    button: Visit ↗
  - type: callout
    id: stack-share
    label: Tell us
    heading: What are you building or using?
    body: We'd love to hear about the AI platforms your institution is building or trying, and what you have learned. [Get in touch](contact).
  - type: cards
    id: architecture-resources
    show: false
    style: source
    columns: 3
    heading: Architecture resources
    button: Visit ↗
  - type: cta
    id: join
    style: join
    kicker: Open to nonprofit or higher education institutions
    heading: Join the Technology Architecture initiative
    body: Help IT teams plan the systems behind campus AI.
    button: Join the initiative →
    link: contact
    points:
      - Join discussions with technology leaders facing the same decisions.
      - Give feedback on the Architecture Bot and the example architectures.
      - Share your institution's architecture as an example for others.
      - Try new versions of the Architecture Bot before they launch.
---
