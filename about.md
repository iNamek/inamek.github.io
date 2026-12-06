<style>
  /* --- Global site-wide nav (CV · About · Resources · Reading) --- */
  .site-nav {
    position: sticky;
    top: 0;
    background: white;
    padding: 0.5rem 0;
    border-bottom: 1px solid #ddd;
    z-index: 2000;
  }

  .site-nav a {
    margin-right: 0.4rem;
  }

  /* --- Page-specific sticky nav (sections within the page) --- */
  .page-nav {
    position: sticky;
    top: 2.4rem; /* roughly the height of the site-nav; tweak if needed */
    background: white;
    padding: 0.4rem 0;
    border-bottom: 1px solid #eee;
    z-index: 1500;
  }

  .page-nav a {
    margin-right: 0.4rem;
  }

  /* Smooth scrolling */
  html {
    scroll-behavior: smooth;
  }

  /* Offset anchored headings so they appear below both nav bars */
  h2[id],
  h3[id] {
    scroll-margin-top: 126px; /* adjust if combined nav height changes */
  }
</style>

<nav class="site-nav">
  My pages:
  <a href="/about">About</a> ·
  <a href="/resources">Resources</a> ·
  <a href="/learning">Learning</a> ·
  <a href="/index">CV</a>
</nav>

<nav class="page-nav">
  About menu:
  <a href="#about">About me</a> ·
  <a href="#what">What I do</a> ·
  <a href="#curios-about">What I'm currently exploring</a> ·
  <a href="#find-more">Where to find more</a>
</nav>

# About me {#about}

**Associate professor (docent), licensed clinical psychologist, PhD**  
Stockholm, Sweden  

I work as an operations developer (verksamhetsutvecklare) at **Karolinska University Hospital**, within the Theme Women's Health and Allied Health Professionals, focusing on clinical digitalization and AI. My role sits at the intersection between the clinical units and the hospital's IT organization, translating clinical needs into solutions, with the goal of implementations that create real value for patients and for healthcare professionals, including nursing, medical and allied health staff.

I have a research affiliation at the Department of Clinical Neuroscience at <a href="https://ki.se/en/people/mike-kemani">**Karolinska Institutet**</a>, where my research focuses on digital and behavioral interventions in healthcare, and I currently co-supervise doctoral projects on internet-based treatment for chronic pain in youth and AI-supported stroke rehabilitation.

Before my current role, I worked for about ten years as a clinical psychologist and seven years as a first-line manager at a multidisciplinary behavioral medicine clinic at Karolinska, receiving referrals regionally and nationally for the assessment and treatment of children, adolescents and adults. There, I led the implementation of evidence-based internet-delivered psychological treatments, for example for chronic pain, bringing them from research into routine care.

I also hold a bachelor's degree in philosophy (formally in theoretical philosophy), with studies in both theoretical and practical philosophy. Over the past year, I have returned to philosophy more systematically, for example by taking a course in AI ethics (7.5 ECTS credits). I'm now exploring how I can contribute to **AI ethics, non-technical AI safety, and the intersection between AI and psychology**, drawing on my background in philosophy, psychology and research, and, in particular, my work with applied clinical AI and digitalization. I also hope to contribute through research to AI that creates real benefit, for example in healthcare.

---

## What I do {#what}

**Clinical AI and digitalization**  
I support and facilitate the implementation of **clinical AI and digital applications and workflows** at Karolinska University Hospital, for example:
  - AI medical scribes
  - Digitalization of neuropsychological assessment
  - Patient-reported outcome measures (PROMs)

**Ongoing research** (as co-supervisor of doctoral projects)  
  - **Internet-based Acceptance and Commitment Therapy (ACT)** for longstanding pain in youth, including the co-creation of digital Pain Science Education (PSE) based on **Question-Based Learning (QBL)**.
  - **AI-supported** behavior change for physical activity after stroke, co-producing and feasibility-testing an LLM-based chatbot.
  - ACT for **Subjective Cognitive Decline (SCD)**.

**AI ethics and AI safety**  
  - I'm currently completing a course in **AI ethics** (7.5 ECTS credits). My course assignment examines the exchange between [Steven Pinker](https://quillette.com/2026/11/23/will-we-all-go-together-when-we-go-ai-alignment-scott-alexander-doomerism/) and [Scott Alexander](https://www.astralcodexten.com/p/an-open-letter-to-steven-pinker-on) on AI risk, aiming to clarify where the tensions lie and what is at stake.
  - Co-author of a manuscript on **AI and contextual behavioral science**.
  - Exploring two manuscript collaborations:
    - **AI alignment from a behaviorist perspective.** This is early-stage and exploratory work, and my thinking here is still very much in development.
    - A manuscript grounded in **media research and questions of democracy**. We are exploring different angles, for example how the media has covered AI over the past five years, analyzed both descriptively and from a more normative perspective. I'm also curious about an agile, low-budget approach to this kind of research.

---

## What I'm currently exploring {#curios-about}
These are the questions that currently drive my reading and thinking:

**AI risk.** What are the strongest arguments for and against catastrophic and existential risk from increasingly general, capable and autonomous AI, in both the near and the long term?

**Technical understanding.** Although I'm not a technical AI researcher, I want to build a solid conceptual understanding of different AI architectures, and of the challenges and possibilities of aligning them with human values.

**Risk and benefit.** How can we mitigate risks from powerful AI while still responsibly developing and implementing systems that help address the challenges humanity faces?

**Moral status.** If we manage to develop and integrate such systems safely, how should we view them, in both digital and embodied form? Should they be granted moral agency or moral patienthood, obligations or rights? And what would a world where things go well actually look like?

---

## Where to find more {#find-more}

**CV & publication list**:  
  My full CV, including a complete publication list, is available here: <https://inamek.github.io/index>.

---
If you’re interested in any of the above – whether from a digitalization, research, AI ethics or AI safety angle – feel free to reach out (<mike.kemani@ki.se> [research]; <mike.kemani@regionstockholm.se> [work]; <mikekemani@gmail.com> [private]).

<script>
  document.querySelectorAll('a[href^="http"]').forEach(a => {
    if (a.hostname !== location.hostname) {
      a.target = '_blank';
      a.rel = 'noopener';
    }
  });
</script>
