---
# This page's words, as an ordered list of sections. CONTRIBUTING.md explains each section type.
# Links take a page ID (a file name in _pages/, such as policy), a web address or an email address.
browser_title: AI Maturity Assessment
description: Example AI maturity assessments, available free of charge, for broad-access colleges and universities.
sections:
  - type: hero
    kicker: AI Maturity Assessment
    heading: Gain insight into where your institution stands with AI, and possible next steps
    lead: Every institution starts from a different place. This page brings together example assessments that could help you gain insight into where your institution stands, compare options, and identify possible next steps for your students, faculty and staff.
    body: Readiness is your capacity to adopt AI well. Maturity is how far you have already gone. Most assessments here measure one or both.
    on_this_page_label: On this page
    parts:
      - type: quadrant
        id: where-you-stand
        label: "**Interactive** · select a quadrant"
        grid_label: Four places an institution can stand on readiness and maturity
        y_axis: Readiness
        x_axis: Maturity
        low: Low
        high: High
        intro_title: Four places an institution can stand
        intro_text: Select a quadrant to see what it means. The deeper the green, the further along the institution is.
        footnote: "[Lynnerup & Ansell AI Readiness and Maturity Framework ↗](https://self-assessment.lynnerupansell.ai)"
        caption: "The example assessments below could help you gain insight into where your institution stands. [Compare assessments →](#assess-overall)"
        quadrants:
          - title: Untapped upside
            where: High readiness, low maturity
            text: The capacity may be in place, with value still to be captured.
            icon: rise
          - title: Leading the field
            where: High readiness, high maturity
            text: Practice and capacity may reinforce each other, and the focus could be on extending the lead.
            icon: flag
          - title: Catching up
            where: Low readiness, low maturity
            text: Both are early, and there may be a clear place to start.
            icon: sprout
          - title: Foundations could pay off quickly
            where: Low readiness, high maturity
            text: Use may be ahead of the supports, so investment in governance, data and skills could pay off quickly.
            icon: columns
  - type: group
    id: get-started
    on_this_page: "1 · Get started"
    heading: Get started
    body: Choose a way in, and consider how to set your institution up for a useful assessment.
    parts:
      - type: cards
        id: start
        style: learn
        heading: This page can be helpful for you if…
        items:
          - title: You want the full picture
            label: Start here
            details: Assess your institution overall
            text: Compare example assessments side by side and consider which may fit your goals and your context.
            link_text: See the assessments →
            link: "#assess-overall"
          - title: You have one area in mind
            label: Start here
            details: Examine a specific area or project
            text: Take a closer look at one area or proposed project, starting with an example of how an institution chose an AI platform.
            link_text: See focused resources →
            link: "#choosing-a-platform"
          - title: You are not sure where to start
            label: Coming soon
            details: Answer five quick questions
            text: Get two or three suggested places to begin. It is optional, and it is designed so that nothing you enter is saved.
      - type: text
        id: principles
        style: note
        body: |
          **Neutral by design.** The Starter Kit team built one of these assessments, and it sits alongside the others as one option among many.

          **How we assembled these resources.** The AI Maturity Assessment working group evaluated these assessments with broad-access institutions in mind. Each card names its publisher, license and year. Last reviewed November 2026.

          **More on the way.** The assessments linked to this page may be modified or updated as new insights or assessments become available.
      - type: text
        id: what-to-do-first
        heading: Factors to consider before you start
        points:
          - Consider what you want to improve for students and how you might measure success, including when you are improving operations behind the scenes.
          - Consider involving colleagues across campus, with support from your leadership, and keep in mind that people in different roles may need different preparation.
          - Consider whether you can access reliable data securely and connect the systems you may need.
          - Identify possible next steps, whether you can begin a project now or may need to address gaps first.
  - type: group
    id: choose-an-assessment
    on_this_page: "2 · Choose an assessment"
    heading: Choose an assessment
    body: Compare example assessments that look across your whole institution, or take a closer look at one area or project.
    parts:
      - type: cards
        id: assess-overall
        style: source
        columns: 3
        heading: Assess your institution overall
        body: These example assessments look across strategy, governance, data, people and practice. When comparing options, consider how the developers tested their approach and how much time your team would need to complete it, and check the permissions before adapting any materials.
        button: Visit ↗
        parts:
          - type: license_key
            id: license-key
            label: License key
            body: "Each card lists its license. Creative Commons (CC) licenses combine these terms:"
            terms:
              - term: BY
                text: Credit the author
              - term: NC
                text: No commercial use
              - term: ND
                text: Share it as is, without changes
              - term: SA
                text: Share any changes under the same license
              - term: All rights reserved, or no license stated
                text: Free to read; ask the publisher before adapting or sharing it
          - type: cards
            id: for-context
            style: context
            heading: Background reading before you assess
            subheading: Example research on AI readiness across HBCUs, and one university's statement of AI principles, that could be helpful to read alongside an assessment.
            button: Visit ↗
      - type: cards
        id: choosing-a-platform
        style: source
        columns: 2
        heading: Examine a specific area or project
        subheading: An example of how the University of New Mexico evaluated AI platform vendors, shared for other institutions to adapt.
        button: Download ↗
  - type: group
    id: learn-from-peers
    on_this_page: "3 · Learn from peers"
    heading: Learn from peers
    body: See examples of how other institutions got started, and share what's working at yours.
    parts:
      - type: case_studies
        id: case-studies
        heading: Who has already used an assessment?
        subheading: Institutions involved in a 2026 AI Starter Kit Implementation Pilot are performing a readiness assessment. Use cases in this section provide learnings from these pilots. See how one system office got started.
        open_label: Read the use case ↓
        close_label: Hide the use case ↑
        fallback:
          - title: Where they started
            text: Institution type, size, and what was already in place.
          - title: What they did first
            text: The first three steps, and why those came first.
          - title: What changed
            text: Results so far, and what they would do differently.
        parts:
          - type: callout
            id: input-from-the-group
            label: Help us improve this page
            heading: Know an assessment we missed, or an institution that used one well?
            body: Your suggestions may help shape future updates. If a colleague is working on AI strategy, send them this page too.
            buttons:
              - label: Suggest an assessment
                link: contact
              - label: Share a case study
                link: contact
  - type: cta
    id: join
    style: join
    kicker: Open to nonprofit or higher education institutions
    heading: Join the AI Maturity Assessment initiative
    body: Help shape how institutions assess their readiness for AI and decide what to do next.
    button: Join the initiative →
    link: contact
    points:
      - Join discussions with peers working through the same questions.
      - Give feedback on the assessments and guidance on this page.
      - Suggest assessments and resources we should add.
      - Share how your institution assessed its readiness, so others can learn from it.
---
