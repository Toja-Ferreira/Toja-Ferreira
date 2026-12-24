<img src="whos-conscious.svg" width="100%" alt="Animation: a rocket, a teapot and a planet, standing in for ChatGPT, Claude and DeepSeek, debate consciousness in space until a giant hand delivers their real task: center all the divs.">

**I build RAG and agentic AI systems, and I measure whether they work.**

I led development of POF, the University of Aveiro's platform for microcredentials and course units, as a research fellow (2024–2026). I have a master's in Computer Engineering and Telematics, and I'm first author of two [IEEE papers](#papers).

**[Connect on LinkedIn](https://www.linkedin.com/in/antoniojcf)**

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Toja-Ferreira/esco-course-agent"><img src="https://raw.githubusercontent.com/Toja-Ferreira/esco-course-agent/master/docs/demo.gif" width="100%" alt="Demo: a course page is pasted in, and the agent lists matching skills with the sentences that support them"></a>
<h3><a href="https://github.com/Toja-Ferreira/esco-course-agent">esco-course-agent</a></h3>
<p>Suggests EU-standard skills for a university course and cites the sentence behind each one. Deployed in POF. Without its tools, the same LLM gets only <b>19%</b> of the skill names exactly right.</p>
<p><code>LangGraph</code> <code>MCP</code> <code>FastAPI</code> <code>Langfuse</code> <code>Docker</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Toja-Ferreira/benslens"><img src="https://raw.githubusercontent.com/Toja-Ferreira/benslens/main/docs/demo.gif" width="100%" alt="Demo: the agent answers a question about insurance cover with sources, then declines to recommend a plan"></a>
<h3><a href="https://github.com/Toja-Ferreira/benslens">benslens</a></h3>
<p>Compares health insurance plans in a chat. Answers only from a structured dataset of <b>26</b> insurer PDFs, links each fact to its page, and declines to give advice.</p>
<p><code>FastAPI</code> <code>Pydantic</code> <code>React</code> <code>TypeScript</code></p>
</td>
</tr>
</table>

### [esco-skill-linker](https://github.com/Toja-Ferreira/esco-skill-linker)

The search behind the course agent, benchmarked over 13,939 skills. The best pipeline improved ranking quality (nDCG@10) by **55%** in Portuguese and **37%** in English over keyword search.

<a href="https://github.com/Toja-Ferreira/esco-skill-linker"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Toja-Ferreira/esco-skill-linker/main/results/figures/systems_dark.svg">
<img src="https://raw.githubusercontent.com/Toja-Ferreira/esco-skill-linker/main/results/figures/systems_light.svg" width="640" alt="Bar chart of nDCG@10 by system. Portuguese rises from 0.266 with BM25 to 0.412 with DeepSeek reranking; English from 0.325 to 0.446.">
</picture></a>

`BM25` `EmbeddingGemma` `Qwen3` `DeepSeek`

## Papers

- [Using Natural Language Processing and Large Language Models to Manage Educational Offer in HEIs](https://doi.org/10.1109/EDUCON67543.2026.11574257), IEEE EDUCON 2026
- [Mapping ESCO Skills Taxonomy to Educational Offers Using Natural Language Processing and Large Language Models](https://doi.org/10.1109/CISPEE64787.2025.11159182), IEEE CISPEE 2025
