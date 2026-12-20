# Prompts Used with OpenAI Codex

## 1. Initial Implementation
Create a distinctive, premium personal profile webpage for me in one index.html file containing all HTML, CSS and JavaScript.



DESIGN CONCEPT: EDITORIAL ENGINEERING PORTFOLIO



I specifically do NOT want a generic AI-generated portfolio design.



Avoid:

- Purple and blue gradients.
- Glassmorphism.
- Glowing buttons.
- Floating decorative blobs.
- Excessive shadows.
- Generic hero sections.
- Emoji icons.
- Stock photographs.
- Overused SaaS dashboard styling.

Instead, create a sophisticated editorial design inspired by Swiss typography, architecture publications and technical journals.



COLOUR PALETTE:
Light theme:

- Warm ivory background: #F3F0E8
- Deep forest green: #183C35
- Terracotta accent: #C66B45
- Graphite text: #292D2B

Dark theme:

- Deep charcoal-green background.
- Muted ivory text.
- Restrained terracotta accents.
- Subtle forest-green surfaces.

Maintain strong readability and contrast in both themes.



PERSONAL INFORMATION:
Name: Nidhi Goyal
Location: Jaipur, India
Role: Aspiring Software Engineer
Specialisation: Generative AI & Backend Development



Three technical skills:
Python, FastAPI, Agentic AI.



Email: [g.nidhi2355@gmail.com](mailto:g.nidhi2355@gmail.com)
GitHub: [https://github.com/nidhi2355](https://github.com/nidhi2355)
LinkedIn: [https://linkedin.com/in/nidhigoyal23](https://linkedin.com/in/nidhigoyal23)



CONTENT AND LAYOUT:

1. Create a compact editorial navigation/header with a monogram "NG" and a light/dark theme control.
2. Create a strong typographic introduction with the headline:\
   "Building ideas into intelligent systems."
3. Display my name, professional role, location and a short professional introduction.
4. Present the three technical skills as understated outlined badges.
5. Add a Selected Work section with two projects:

- CodePilot: Agentic AI Software Engineering Platform. Built using FastAPI, PostgreSQL, LangGraph and Qdrant.
- PatchContext: RAG-Powered Documentation Intelligence API. Built using FastAPI, Groq Llama 3.1 and FAISS.

Use concise, accurate descriptions. Do not fabricate metrics or achievements.

6. Add a minimal contact section with GitHub, LinkedIn and a Copy Email button.

FUNCTIONAL REQUIREMENTS:

- Working light/dark mode.
- Save theme preference using localStorage.
- Copy Email button with success feedback.
- Functional social links.
- Responsive layout for mobile, tablet and desktop.

DESIGN DETAILS:

- Use strong typography and deliberate whitespace.
- Use an asymmetric but balanced layout.
- Introduce subtle section numbering and thin divider lines.
- Use restrained hover effects.
- Use CSS for all decorative elements.
- Use system fonts or locally available font stacks; avoid external dependencies.
- Ensure the design looks intentionally handcrafted rather than template-generated.

TECHNICAL CONSTRAINTS:

- One index.html file only.
- Vanilla HTML, CSS and JavaScript.
- No frameworks, libraries or backend.
- Semantic HTML and accessible controls.
- No unnecessary complexity.

Before finishing, verify that the file contains all required functionality and explain how to run it locally.



Implement the complete solution directly in the selected project folder.

## 2. UI Refinement
I want to make a few targeted functional improvements to the existing personal profile webpage.



IMPORTANT: Preserve the current UI, layout, colour palette, typography, spacing, animations and overall editorial design. Do not redesign the webpage or modify unrelated sections.

1. FIX LINKEDIN NAVIGATION:

- Locate the LinkedIn profile link in the contact/social section.
- Set its exact destination to [https://www.linkedin.com/in/nidhigoyal23/](https://www.linkedin.com/in/nidhigoyal23/)
- Ensure the anchor has a valid href with the complete HTTPS URL.
- Make it open in a new browser tab using target="\_blank" and rel="noopener noreferrer".
- Check whether any parent element, JavaScript event handler or overlay is interfering with the click.
- Preserve the existing icon and styling.

2. ADD LIVE PROJECT LINKS:

CodePilot:
[https://codepilot-web-beta.vercel.app/](https://codepilot-web-beta.vercel.app/)



PatchContext:
[https://patchcontext.onrender.com/](https://patchcontext.onrender.com/)



For both existing project cards:

- Add a clearly visible "View Live Project ↗" link.
- Connect each link to its corresponding URL.
- Open the project in a new browser tab.
- Use target="\_blank" and rel="noopener noreferrer".
- Make the links accessible and keyboard-focusable.
- Add a subtle hover effect consistent with the existing design.

3. FINAL VERIFICATION:

- Verify the LinkedIn URL.
- Verify both project URLs.
- Ensure all three links are clickable and navigate correctly.
- Check that existing GitHub and email functionality remains unaffected.
- Ensure the changes do not break mobile responsiveness.

Modify only the existing index.html file. Do not introduce dependencies or create additional files.



After completing the changes, summarise what was modified and how I can manually test each link.
