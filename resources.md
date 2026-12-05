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
  Resources menu:
  <a href="#websites">Websites</a> ·
  <a href="#forums">Forums</a> ·
  <a href="#organizations">Organizations</a> ·
  <a href="#blogs">Blogs</a> ·
  <a href="#podcasts">Podcasts</a> ·
  <a href="#writings">Writings</a> ·
  <a href="#learning">Courses</a>
</nav>

# Resources

A curated and growing collection of resources on AI, AI safety, philosophy and related topics that I find useful or interesting.

---

## Websites {#websites}

### AI companies

#### The major players

- <a href="https://www.anthropic.com/">Anthropic (CEO, Dario Amodei)</a>
- <a href="https://deepmind.google/">Google DeepMind (CEO, Demis Hassabis)</a>
- <a href="https://ai.meta.com/">Meta AI (CEO, Mark Zuckerberg)</a>
- <a href="https://openai.com/">OpenAI (CEO, Sam Altman)</a>
- <a href="https://x.ai/">xAI (CEO, Elon Musk)</a>

#### Companies focusing specifically on AI safety

- <a href="https://www.conjecture.dev/">Conjecture (Connor Leahy)</a>
- <a href="https://ssi.inc/">Safe Superintelligence (Ilya Sutskever)</a>

### People

- <a href="https://mila.quebec/en/directory/yoshua-bengio">Yoshua Bengio</a>
- <a href="https://nickbostrom.com/">Nick Bostrom</a>
- <a href="https://consc.net/">David Chalmers</a>
- <a href="https://paulfchristiano.com/">Paul Christiano</a>
- <a href="https://www.quinnslobodian.com/">Quinn Slobodian</a>

## Forums & communities {#forums}

- <a href="https://www.alignmentforum.org/">Alignment Forum</a>
- <a href="https://www.lesswrong.com/">LessWrong</a>

## Organizations {#organizations}

- <a href="https://safe.ai/">Center for AI Safety (CAIS)</a>
- <a href="https://intelligence.org/">Machine Intelligence Research Institute (MIRI)</a>
- <a href="https://metr.org/">METR</a>: evaluating the capabilities and risks of frontier AI systems
- <a href="https://www.apolloresearch.ai/">Apollo Research</a>: research on deceptive and scheming behavior in AI systems
- <a href="https://www.aisi.gov.uk/">UK AI Security Institute (AISI)</a>
- <a href="https://pauseai.info/">PauseAI Global</a>: a non-profit organization working to mitigate the risks of AI
- <a href="https://pauseai.se/">PauseAI Sverige</a>: the Swedish chapter of PauseAI
- <a href="https://incidentdatabase.ai/">The AI Incident Database</a>: indexing the collective history of harms or near harms realized in the real world by the deployment of artificial intelligence systems
- <a href="https://lethalintelligence.ai/">Lethal Intelligence</a>: a site covering the potential lethal dangers of upcoming autonomous and general artificial intelligence systems (AGI)

## Blogs {#blogs}

- <a href="https://www.astralcodexten.com/">Astral Codex Ten (Scott Alexander)</a>
- <a href="https://www.overcomingbias.com/">Overcoming Bias (Robin Hanson)</a>
- <a href="https://aiguide.substack.com/">AI: A Guide for Thinking Humans (Melanie Mitchell)</a>
- <a href="https://www.aipanic.news/">AI Panic (Nirit Weiss-Blatt)</a>
- <a href="https://thezvi.substack.com/">Don't Worry About the Vase (Zvi Mowshowitz)</a>

## Podcasts {#podcasts}

### AI safety & risk

- <a href="https://open.spotify.com/show/2HwW0U4nTGjQbqm4dZpXxD">AXRP - the AI X-risk Research Podcast (Daniel Filan)</a>
- <a href="https://open.spotify.com/show/012ewyJUV46EXjY2RSsgXG">The Bayesian Conspiracy (Eneasz Brodski & Steven Zuber)</a>
- <a href="https://open.spotify.com/show/4v2mFQwcDa8vQvCnYceCfs">Doom Debates (Liron Shapira)</a>
- <a href="https://open.spotify.com/show/7aa36bNr6gzS22uUfZep1V">For Humanity: An AI Risk Podcast (John Sherman)</a>
- <a href="https://open.spotify.com/show/2Op1WO3gwVwCrYHg4eoGyP">Future of Life Institute Podcast (Gus Docker)</a>
- <a href="https://open.spotify.com/show/7vqBzO0ejqiLiXyTECEeBY">LessWrong (Curated & Popular)</a>

### AI: technology, research & industry

- <a href="https://open.spotify.com/show/0mhkw4zx8ObrDc2r1zN0A1">AI Pod (Wes Roth & Dylan Curious)</a>
- <a href="https://open.spotify.com/show/7z6xGzWQosx3346tpscfQc">AI Sweden Podcast</a>
- <a href="https://open.spotify.com/show/6xwNdR1L1jtB5XP8SRx0v3">The Builders (Walter Isaacson)</a>
- <a href="https://open.spotify.com/show/6yHyok3M3BjqzR0VB5MSyk">The Cognitive Revolution (Nathan Labenz)</a>
- <a href="https://open.spotify.com/show/4JH4tybY1zX6e5hjCwU6gF">Dwarkesh Podcast (Dwarkesh Patel)</a>
- <a href="https://open.spotify.com/show/39fjU5Q5L5UecTCRMeqjwb">Google DeepMind: The Podcast (Hannah Fry)</a>
- <a href="https://open.spotify.com/show/44fllCS2FTFr2x2kjP9xeT">Hard Fork (Kevin Roose & Casey Newton)</a>
- <a href="https://open.spotify.com/show/02e6PZeIOdpmBGT9THuzwR">Machine Learning Street Talk (Tim Scarfe)</a>
- <a href="https://open.spotify.com/show/5Y1NyT6srGx38f5LINbH6c">Moonshots (Peter Diamandis)</a>

### Society & long-form interviews

- <a href="https://open.spotify.com/show/2WzJwXWBDnn4iZ7odKwDib">80,000 Hours Podcast (80,000 Hours)</a>
- <a href="https://open.spotify.com/show/6wVeXmXdT9nh5QKiZxPSmy">The Daily (The New York Times)</a>
- <a href="https://open.spotify.com/show/7iQXmUT7XGuZSzAMjoNWlX">The Diary of a CEO (Steven Bartlett)</a>
- <a href="https://open.spotify.com/show/3oB5noYIwEB2dMAREj2F7S">The Ezra Klein Show (Ezra Klein)</a>
- <a href="https://open.spotify.com/show/6bmhSFLKtApYClEuSH8q42">Interesting Times (Ross Douthat)</a>
- <a href="https://open.spotify.com/show/6ZAA1TZMMN2fcv2eyT0WuB">Lex Fridman Podcast (Lex Fridman)</a>

### Philosophy & ideas

- <a href="https://open.spotify.com/show/335M69SVQoK7hWKgxe76iL">Mind Chat (Philip Goff & Keith Frankish)</a>
- <a href="https://open.spotify.com/show/6UmBytzR58EY4hN1jzQG2o">Philosophy Bites (David Edmonds & Nigel Warburton)</a>
- <a href="https://open.spotify.com/show/033SUUlFZocpDYls3H8BQj">Philosophy, Programs, and Prompts (Casey Hart & Carl Brown)</a>
- <a href="https://open.spotify.com/show/4gL14b92xAErofYQA7bU4e">Theories of Everything (Curt Jaimungal)</a>

### Economy & personal finance

- <a href="https://open.spotify.com/show/11ktWYpzznMCpvGtXsiYxE">Money For Couples (Ramit Sethi)</a>
- <a href="https://open.spotify.com/show/2l01lGyIh9xodneIV37dD3">The Psychology of Money (Morgan Housel)</a>

## Writings on AI {#writings}

- <a href="https://ai-2027.com/">AI 2027 (Daniel Kokotajlo, Scott Alexander, Thomas Larsen, Eli Lifland & Romeo Dean)</a>
- <a href="https://darioamodei.com/essay/machines-of-loving-grace">Machines of Loving Grace (Dario Amodei)</a>
- <a href="https://www.darioamodei.com/essay/the-adolescence-of-technology">The Adolescence of Technology (Dario Amodei)</a>
- <a href="https://harpers.org/archive/2026/03/childs-play-sam-kriss-ai-startup-roy-lee/">Child's Play: Tech's new generation and the end of thinking (Sam Kriss)</a>
- <a href="https://gwern.net/doc/ai/nn/1993-olazaran.pdf">A Sociological History of the Neural Network Controversy (Mikel Olazaran)</a>

## Courses and learning resources {#learning}

- <a href="https://www.elementsofai.com/">Elements of AI</a>: a free course in which part 1 covers the basics of AI, and part 2 gets into Python programming and touches on the applied aspects of developing AI systems.
- <a href="https://education.ki.se/bachelors-masters-studies/programmes-and-courses/applied-artificial-intelligence-ai-in-healthcare">Applied Artificial Intelligence (AI) in Healthcare</a>: a course at Karolinska Institutet (15 credits) on the use of AI in healthcare.

For courses I'm taking or have completed, see my [Learning page](/learning).
