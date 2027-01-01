<h1 align="center">Awesome Agent Experience Transformation</h1>

<p align="center"><strong>From Agent Trajectories to Reusable Capabilities</strong></p>

<p align="center">
  <a href="#about">About the Survey</a> ·
  <a href="#framework">Framework</a> ·
  <a href="#contents">Paper List</a> ·
  <a href="#contributing">Contributing</a>
</p>

<a id="about"></a>

## 📖 About the Survey

This repository accompanies **From Agent Trajectories to Reusable Capabilities: A Survey of Experience Transformation**.

LLM-based agents accumulate experience through interaction with tools, environments, and other agents. Our survey examines how this experience becomes reusable memories, latent representations, evaluators, and behavioral policies. We organize the literature around the **transformation process**: the source experience, the reusable target it produces or updates, and the approach connecting them.

The framework connects research on agent memory, adaptation, post-training, and self-evolution through three perspectives:

- **Experience flow:** where experience moves within and across explicit, latent, and parametric representations.
- **Experience reconfiguration:** how interaction-derived information is condensed, abstracted, internalized, or externalized.
- **Operational integration:** how the transformed experience shapes subsequent conditioning, acting, evaluating, and learning.

<a id="framework"></a>

## 🧭 Framework

![Overview of agent experience transformation, including five basic pathways and three composite processes.](assets/overview.png)

**E — Explicit:** trajectories, summaries, guidelines, programs, and skills. **L — Latent:** reusable internal states that retain experience without incorporating it into model parameters. **P — Parametric:** experience internalized in model parameters.

Five basic pathways describe transformations within and across these representation loci. Composite processes connect multiple transformations across stages or rounds: an intermediate target becomes the source of a later transformation.

<a id="contents"></a>

## 📚 Contents

- [1. Explicit to Explicit (E → E)](#e2e)
  - [Declarative abstractions](#declarative)
  - [Procedural schemas](#procedural)
- [2. Parametric to Explicit (P → E)](#p2e)
- [3. Explicit to Latent (E → L)](#e2l)
- [4. Explicit to Parametric (E → P)](#e2p)
  - [Learning evaluators](#evaluators)
  - [Learning behavioral policies](#policies)
- [5. Parametric to Parametric (P → P)](#p2p)
- [6. Composite Transformation Processes](#composite)
  - [Evaluator–actor co-evolution](#coevolution)
  - [Artifact induction before actor training (E → E → P)](#e2e2p)
  - [Self-training and distillation (P → E → P)](#p2e2p)
- [7. Related Surveys](#related-surveys)

The paper list follows the survey's taxonomy, with a separate section for related surveys. Publication labels and years identify the versions cited in the survey; paper links may point to their accessible preprints. Within each category, papers are listed by year, newest first. Code links point to author-released implementations or evaluation code where available.

<a id="e2e"></a>

## 1. Explicit to Explicit (E → E)

Reorganize explicit interaction records into reusable declarative abstractions or procedural schemas.

<a id="declarative"></a>

### Declarative Abstractions

#### Summarization

Condense interaction records into concise descriptions that preserve salient events and task information for later reuse.

- (*arXiv 2026*) **M²**: Dual-Memory Augmentation for Long-Horizon Web Agents via Trajectory Summarization and Insight Retrieval. [[Paper](https://arxiv.org/abs/2603.00503)]
- (*ICLR Workshop on Memory for LLM-Based Agentic Systems 2026*) **WebCoach**: Self-Evolving Web Agents with Cross-Session Memory Guidance. [[Paper](https://arxiv.org/abs/2511.12997)] [[Code](https://github.com/genglinliu/WebCoach)]
- (*AAAI 2024*) **MemoryBank**: Enhancing large language models with long-term memory. [[Paper](https://doi.org/10.1609/aaai.v38i17.29946)] [[Code](https://github.com/zhongwanjun/MemoryBank-SiliconFriend)]
- (*CoRL 2023*) **REFLECT**: Summarizing Robot Experiences for Failure Explanation and Correction. [[Paper](https://arxiv.org/abs/2306.15724)] [[Code](https://github.com/real-stanford/reflect)]

#### Reflection

Interpret prior successes and failures to produce diagnostic explanations and corrective insights for subsequent decisions.

- (*ICLR 2025*) **ExACT**: Teaching AI agents to explore with reflective-MCTS and exploratory learning. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a3b893ba1de12f76020b03f7ae8e1afd-Abstract-Conference.html)] [[Code](https://github.com/microsoft/ExACT)]
- (*arXiv 2025*) **ReAP** — Reflection-Based Memory For Web Navigation Agents. [[Paper](https://arxiv.org/abs/2506.02158)]
- (*ACL 2024*) **Agent-Pro**: Learning to evolve via policy-level reflection and optimization. [[Paper](https://aclanthology.org/2024.acl-long.292/)] [[Code](https://github.com/ZJU-OmniAI/Agent-Pro)]
- (*NeurIPS 2023*) **Reflexion**: Language Agents with Verbal Reinforcement Learning. [[Paper](https://doi.org/10.52202/075280-0377)] [[Code](https://github.com/noahshinn/reflexion)]

#### Guideline Induction

Derive reusable behavioral principles, heuristics, and action–effect knowledge from interaction records, retaining the conditions under which the guidance applies.

- (*ICLR 2026*) **ACE** — Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models. [[Paper](https://arxiv.org/abs/2510.04618)] [[Code](https://github.com/ace-agent/ace)]
- (*arXiv 2026*) **AutoRefine**: From Trajectories to Reusable Expertise for Continual LLM Agent Refinement. [[Paper](https://arxiv.org/abs/2601.22758v1)]
- (*EACL 2026*) **Dynamic Cheatsheet**: Test-Time Learning with Adaptive Memory. [[Paper](https://aclanthology.org/2026.eacl-long.333/)] [[Code](https://github.com/suzgunmirac/dynamic-cheatsheet)]
- (*Findings of ACL 2026*) **MNL** — Mistake Notebook Learning: Batch-Clustered Failures for Training-Free Agent Adaptation. [[Paper](https://aclanthology.org/2026.findings-acl.719/)] [[Code](https://github.com/Bairong-Xdynamics/MistakeNotebookLearning)]
- (*ICLR 2026*) **ReasoningBank**: Scaling Agent Self-Evolving with Reasoning Memory. [[Paper](https://arxiv.org/abs/2509.25140)] [[Code](https://github.com/google-research/reasoning-bank)]
- (*Findings of ACL 2026*) **ReMe**mber Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution. [[Paper](https://aclanthology.org/2026.findings-acl.829/)] [[Code](https://github.com/agentscope-ai/ReMe)]
- (*arXiv 2026*) **SWE-Exp**: Experience-Driven Software Issue Resolution. [[Paper](https://arxiv.org/abs/2507.23361)] [[Code](https://github.com/YerbaPage/SWE-Exp)]
- (*ACL 2026*) **NEMORI** — What Deserves Memory: Adaptive Memory Distillation for LLM Agents. [[Paper](https://aclanthology.org/2026.acl-long.1607/)] [[Code](https://github.com/nemori-ai/nemori)]
- (*arXiv 2026*) **MixUA** — Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction. [[Paper](https://arxiv.org/abs/2611.10439)]
- (*CHI 2025*) **AppAgent**: Multimodal agents as smartphone users. [[Paper](https://arxiv.org/abs/2312.13771)] [[Code](https://github.com/TencentQQGYLab/AppAgent)]
- (*ACL 2025*) **GUI-explorer**: Autonomous Exploration and Mining of Transition-Aware Knowledge for GUI Agent. [[Paper](https://aclanthology.org/2025.acl-long.282/)] [[Code](https://github.com/iLearn-Lab/ACL25-GUI-explorer)]
- (*NeurIPS 2024*) **AutoGuide**: Automated Generation and Selection of Context-Aware Guidelines for Large Language Model Agents. [[Paper](https://doi.org/10.52202/079017-3811)]
- (*NeurIPS 2024*) **AutoManual**: Constructing Instruction Manuals by LLM Agents via Interactive Environmental Learning. [[Paper](https://doi.org/10.52202/079017-0019)] [[Code](https://github.com/minghchen/automanual)]
- (*COLM 2024*) **CLIN**: A Continually Learning Language Agent for Rapid Task Adaptation and Generalization. [[Paper](https://arxiv.org/abs/2310.10134)] [[Code](https://github.com/allenai/clin)]
- (*AAAI 2024*) **ExpeL**: LLM Agents Are Experiential Learners. [[Paper](https://doi.org/10.1609/aaai.v38i17.29936)] [[Code](https://github.com/LeapLabTHU/ExpeL)]

<a id="procedural"></a>

### Procedural Schemas

#### Program

Transform interaction trajectories and demonstrations into executable programs with reusable control logic and parameterized routines.

- (*AAAI 2026*) **A²Flow**: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators. [[Paper](https://doi.org/10.1609/aaai.v40i35.40240)]
- (*arXiv 2026*) **SkillDroid**: Compile once, reuse forever. [[Paper](https://arxiv.org/abs/2604.14872)]
- (*arXiv 2026*) **WebXSkill**: Skill Learning for Autonomous Web Agents. [[Paper](https://arxiv.org/abs/2604.13318)]
- (*COLM 2025*) **ASI** — Inducing Programmatic Skills for Agentic Tasks. [[Paper](https://arxiv.org/abs/2504.06821)] [[Code](https://github.com/zorazrw/agent-skill-induction)]
- (*arXiv 2025*) **Mobile-Agent-E**: Self-evolving mobile assistant for complex tasks. [[Paper](https://arxiv.org/abs/2501.11733)] [[Code](https://github.com/X-PLUG/MobileAgent/tree/main/Mobile-Agent-E)]
- (*arXiv 2025*) **SkillWeaver**: Web Agents Can Self-Improve by Discovering and Honing Skills. [[Paper](https://arxiv.org/abs/2504.07079)] [[Code](https://github.com/OSU-NLP-Group/SkillWeaver)]
- (*CoRL 2025*) **ShowTell** — Teaching robots with show and tell: Using foundation models to synthesize robot policies from language and visual demonstration. [[Paper](https://proceedings.mlr.press/v270/murray25a.html)]
- (*ICLR 2024*) **CRAFT**: Customizing LLMs by creating and retrieving from specialized toolsets. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/af31604708f3e44b4de9fdfa6dcaa9d1-Abstract-Conference.html)] [[Code](https://github.com/lifan-yuan/CRAFT)]
- (*arXiv 2024*) **LearnAct** — Empowering large language model agents through action learning. [[Paper](https://arxiv.org/abs/2402.15809)] [[Code](https://github.com/zhao-ht/LearnAct)]
- (*NeurIPS 2024*) **ICAL** — VLM agents generate their own memories: Distilling experience into embodied programs of thought. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/8ac50fd0a4eeeb1f077b17bb7c5353c3-Abstract-Conference.html)] [[Code](https://github.com/Gabesarch/ICAL)]
- (*TMLR 2024*) **Voyager**: An Open-Ended Embodied Agent with Large Language Models. [[Paper](https://arxiv.org/abs/2305.16291)] [[Code](https://github.com/MineDojo/Voyager)]
- (*NeurIPS 2023*) **AdaPlanner**: Adaptive planning from feedback with language models. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/b5c8c1c117618267944b2617add0a766-Abstract-Conference.html)] [[Code](https://github.com/haotiansun14/AdaPlanner)]
- (*NeurIPS 2023*) **Demo2Code**: From summarizing demonstrations to synthesizing code via extended chain-of-thought. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/30699996ff411d48903c9752b782a5c1-Abstract-Conference.html)] [[Code](https://github.com/portal-cornell/demo2code)]

#### Skill

Extract and refine reusable procedural knowledge from interactions as skills and workflows that agents can interpret and adapt to subsequent tasks.

- (*arXiv 2026*) **APEX-EM**: Non-parametric Online Learning for Autonomous Agents via Structured Procedural-Episodic Experience Replay. [[Paper](https://arxiv.org/abs/2603.29093)]
- (*COLM 2026*) **CoEvoSkills**: Self-evolving Agent Skills via Co-Evolutionary Verification. [[Paper](https://arxiv.org/abs/2604.01687)] [[Code](https://github.com/Zhang-Henry/CoEvoSkills)]
- (*arXiv 2026*) **HMT** — Enhancing Web Agents with a Hierarchical Memory Tree. [[Paper](https://arxiv.org/abs/2603.07024)]
- (*ICLR Workshop on World Models: Understanding, Modelling and Scaling 2026*) **Environment Maps**: Structured Environmental Representations for Long-Horizon Agents. [[Paper](https://arxiv.org/abs/2603.23610)]
- (*COLM 2026*) **EvoSkill**: Automated Skill Discovery for Multi-Agent Systems. [[Paper](https://arxiv.org/abs/2603.02766)] [[Code](https://github.com/sentient-agi/EvoSkill)]
- (*AAMAS 2026*) **MACLA** — Learning Hierarchical Procedural Memory for LLM Agents through Bayesian Selection and Contrastive Refinement. [[Paper](https://arxiv.org/abs/2512.18950)] [[Code](https://github.com/S-Forouzandeh/MACLA-LLM-Agents-AAMAS-2026-Conference)]
- (*AAMAS 2026*) **LEGOMem**: Modular Procedural Memory for Multi-Agent LLM Systems for Workflow Automation. [[Paper](https://arxiv.org/abs/2510.04851)]
- (*arXiv 2026*) **Memento-Skills**: Let agents design agents. [[Paper](https://arxiv.org/abs/2603.18743)] [[Code](https://github.com/Memento-Teams/Memento-Skills)]
- (*Findings of ACL 2026*) **MemP**: Exploring Agent Procedural Memory. [[Paper](https://aclanthology.org/2026.findings-acl.866/)] [[Code](https://github.com/zjunlp/MemP)]
- (*arXiv 2026*) **SGDR** — Online Skill Learning for Web Agents via State-Grounded Dynamic Retrieval. [[Paper](https://arxiv.org/abs/2606.04391)] [[Code](https://github.com/plusnli/online-skill-learning)]
- (*ICLR 2026*) **PolySkill**: Learning Generalizable Skills through Polymorphic Abstraction for Continual Learning. [[Paper](https://arxiv.org/abs/2510.15863)] [[Code](https://github.com/simonucl/PolySkill)]
- (*Proceedings of the 31st International Conference on Intelligent User Interfaces 2026*) **ReUseIt**: Synthesizing Reusable AI Agent Workflows for Web Automation. [[Paper](https://arxiv.org/abs/2510.14308)] [[Code](https://github.com/microsoft/magentic-ui/blob/003db369c9f3c502288685733bd6f03d98b6c519/src/magentic_ui/learning/learner.py)]
- (*ICML 2026*) **Skill-Pro**: Learning Reusable Skills from Experience via Non-Parametric PPO for LLM Agents. [[Paper](https://arxiv.org/abs/2602.01869)] [[Code](https://github.com/Miracle1207/Skill-Pro)]
- (*arXiv 2026*) **SkillClaw**: Let Skills Evolve Collectively with Agentic Evolver. [[Paper](https://arxiv.org/abs/2604.08377)] [[Code](https://github.com/AMAP-ML/SkillClaw)]
- (*arXiv 2026*) **SkillEvolver**: Skill Learning as a Meta-Skill. [[Paper](https://arxiv.org/abs/2605.10500)]
- (*arXiv 2026*) **SkillGen**: Verified Inference-Time Agent Skill Synthesis. [[Paper](https://arxiv.org/abs/2605.10999)] [[Code](https://github.com/yccm/SkillGen)]
- (*arXiv 2026*) **SkillOpt**: Executive Strategy for Self-Evolving Agent Skills. [[Paper](https://arxiv.org/abs/2605.23904)] [[Code](https://github.com/microsoft/SkillOpt)]
- (*arXiv 2026*) **SkillTTA** — Skills on the Fly: Test-time Adaptive Skill Synthesis for LLM Agents. [[Paper](https://arxiv.org/abs/2605.16986)]
- (*arXiv 2026*) **SkillX**: Automatically constructing skill knowledge bases for agents. [[Paper](https://arxiv.org/abs/2604.04804)] [[Code](https://github.com/zjunlp/SkillX)]
- (*arXiv 2026*) **Trace2Skill**: Distill Trajectory-Local Lessons into Transferable Agent Skills. [[Paper](https://arxiv.org/abs/2603.25158)] [[Code](https://github.com/Qwen-Applications/Trace2Skill)]
- (*arXiv 2026*) **WikiSkill**: Compiling Agent Experience into Persistent Knowledge for Skill Evolution. [[Paper](https://arxiv.org/abs/2608.27454)]
- (*arXiv 2026*) **WISE-Flow**: Workflow-Induced Structured Experience for Self-Evolving Conversational Service Agents. [[Paper](https://arxiv.org/abs/2601.08158)]
- (*arXiv 2026*) **W2S** — Workflow-to-Skill: Skill Creation via Routing-Workflow-Semantics-Attachments Decomposition. [[Paper](https://arxiv.org/abs/2606.06893)]
- (*ICML 2025*) **AWM** — Agent Workflow Memory. [[Paper](https://arxiv.org/abs/2409.07429)] [[Code](https://github.com/zorazrw/agent-workflow-memory)]
- (*ICML 2024*) **SSO** — Skill Set Optimization: Reinforcing Language Model Behavior via Transferable Skills. [[Paper](https://proceedings.mlr.press/v235/nottingham24a.html)] [[Code](https://github.com/allenai/sso)]

[↑ Back to contents](#contents)

<a id="p2e"></a>

## 2. Parametric to Explicit (P → E)

Externalize an actor’s parametric capabilities as explicit instructions, demonstrations, or interaction trajectories.

### Direct Generation

Generate task instructions, action sequences, or complete trajectories from parametric knowledge without intermediate observations guiding successive actions.

- (*ICLR 2025*) **Magpie**: Alignment Data Synthesis from Scratch by Prompting Aligned LLMs with Nothing. [[Paper](https://arxiv.org/abs/2406.08464)] [[Code](https://github.com/magpie-align/magpie)]
- (*arXiv 2025*) **Simia-SFT** — Simulating environments with reasoning models for agent training. [[Paper](https://arxiv.org/abs/2511.01824)] [[Code](https://github.com/microsoft/Simia-Agent-Training)]
- (*arXiv 2024*) **AgentInstruct**: Toward Generative Teaching with Agentic Flows. [[Paper](https://arxiv.org/abs/2407.03502)]
- (*NeurIPS 2024*) **APIGen**: Automated PIpeline for Generating Verifiable and Diverse Function-Calling Datasets. [[Paper](https://doi.org/10.52202/079017-1725)]
- (*NeurIPS 2024*) **Synatra**: Turning Indirect Knowledge into Direct Demonstrations for Digital Agents at Scale. [[Paper](https://doi.org/10.52202/079017-2908)] [[Code](https://github.com/web-arena-x/synatra)]
- (*NeurIPS 2023*) **GPT4Tools**: Teaching large language model to use tools via self-instruction. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/e393677793767624f2821cec8bdd02f1-Abstract-Conference.html)] [[Code](https://github.com/AILab-CVC/GPT4Tools)]
- (*ACL 2023*) **Self-Instruct**: Aligning Language Models with Self-Generated Instructions. [[Paper](https://aclanthology.org/2023.acl-long.754/)] [[Code](https://github.com/yizhongw/self-instruct)]
- (*NeurIPS 2023*) **Toolformer**: Language Models Can Teach Themselves to Use Tools. [[Paper](https://doi.org/10.52202/075280-2997)]

### LLM-Simulated Interaction

Generate multi-turn trajectories through interactions with model-simulated participants, tools, or environments whose observations guide subsequent actions.

- (*Workshop on Scaling Environments for Agents 2025*) **UI-Simulator** — LLMs as Scalable, General-Purpose Simulators For Evolving Digital Agent Training. [[Paper](https://arxiv.org/abs/2510.14969)] [[Code](https://github.com/WadeYin9712/UI-Simulator)]
- (*ICLR 2025*) **ToolACE**: Winning the Points of LLM Function Calling. [[Paper](https://arxiv.org/abs/2409.00920)]
- (*arXiv 2025*) **WebSynthesis**: World-Model-Guided MCTS for Efficient WebUI-Trajectory Synthesis. [[Paper](https://arxiv.org/abs/2507.04370)] [[Code](https://github.com/LucusFigoGao/WebSynthesis)]
- (*arXiv 2024*) **Self-Talk** — Bootstrapping LLM-based Task-Oriented Dialogue Agents via Self-Talk. [[Paper](https://arxiv.org/abs/2401.05033)]
- (*ACL 2024*) **SOTOPIA-π**: Interactive learning of socially intelligent language agents. [[Paper](https://aclanthology.org/2024.acl-long.698/)] [[Code](https://github.com/sotopia-lab/sotopia-pi)]
- (*arXiv 2024*) **ToolFlow**: Boosting LLM Tool-Calling Through Natural and Coherent Dialogue Synthesis. [[Paper](https://arxiv.org/abs/2410.18447)]
- (*arXiv 2024*) **AMIE** — Towards Conversational Diagnostic AI. [[Paper](https://arxiv.org/abs/2401.05654)]
- (*arXiv 2023*) **CAMEL**: Communicative Agents for "Mind" Exploration of Large Language Model Society. [[Paper](https://arxiv.org/abs/2303.17760)] [[Code](https://github.com/camel-ai/camel)]

### Executable-Environment Interaction

Externalize learned behavior through actions executed in operational environments or sandboxes, retaining execution feedback in the resulting trajectories.

- (*ICLR 2026*) **Go-Browse**: Training Web Agents with Structured Exploration. [[Paper](https://arxiv.org/abs/2506.03533)] [[Code](https://github.com/ApGa/Go-Browse)]
- (*arXiv 2026*) **MobileGen** — Learning with Challenges: Adaptive Difficulty-Aware Data Generation for Mobile GUI Agent Training. [[Paper](https://arxiv.org/abs/2601.22781)]
- (*arXiv 2026*) **OpenMobile**: Building Open Mobile Agents with Task and Trajectory Synthesis. [[Paper](https://arxiv.org/abs/2604.15093)] [[Code](https://github.com/njucckevin/OpenMobile-Code)]
- (*arXiv 2026*) **Agent-as-Annotators** — Structured Distillation of Web Agent Capabilities Enables Generalization. [[Paper](https://arxiv.org/abs/2604.07776)] [[Code](https://github.com/McGill-NLP/agent-as-annotators)]
- (*ICLR 2026*) **TOUCAN**: Synthesizing 1.5M Tool-Agentic Data from Real-World MCP Environments. [[Paper](https://arxiv.org/abs/2510.01179)] [[Code](https://github.com/TheAgentArk/Toucan)]
- (*ACL 2026*) **WebSTAR**: Scalable Data Synthesis for Computer Use Agents with Step-Level Filtering. [[Paper](https://aclanthology.org/2026.acl-long.21/)] [[Code](https://github.com/yifei-he/WebSTAR)]
- (*ICLR 2025*) **AgentTrek**: Agent Trajectory Synthesis via Guiding Replay with Web Tutorials. [[Paper](https://arxiv.org/abs/2412.09605)] [[Code](https://github.com/xlang-ai/AgentTrek)]
- (*Findings of ACL 2025*) **Explorer**: Scaling Exploration-driven Web Trajectory Synthesis for Multimodal Web Agents. [[Paper](https://aclanthology.org/2025.findings-acl.326/)] [[Code](https://github.com/OSU-NLP-Group/Explorer)]
- (*ICLR 2025*) **Learn-by-interact**: a data-centric framework for self-adaptive agents in realistic environments. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/dd745a0c4f91fe91866fe6788be9cc28-Abstract-Conference.html)]
- (*Scaling Self-Improving Foundation Models without Human Supervision 2025*) **NNetNav**: Unsupervised Learning of Browser Agents Through Environment Interaction in the Wild. [[Paper](https://arxiv.org/abs/2410.02907)] [[Code](https://github.com/MurtyShikhar/NNetnav)]
- (*ACL 2025*) **OS-Genesis**: Automating GUI Agent Trajectory Construction via Reverse Task Synthesis. [[Paper](https://aclanthology.org/2025.acl-long.277/)] [[Code](https://github.com/OS-Copilot/OS-Genesis)]
- (*ICML 2024*) **BAGEL**: Bootstrapping Agents by Guiding Exploration with Language. [[Paper](https://arxiv.org/abs/2403.08140)]
- (*ICML 2024*) **CodeAct** — Executable code actions elicit better LLM agents. [[Paper](https://proceedings.mlr.press/v235/wang24h.html)] [[Code](https://github.com/xingyaoww/code-act)]
- (*ICLR 2024*) **ToolLLM**: Facilitating Large Language Models to Master 16000+ Real-world APIs. [[Paper](https://arxiv.org/abs/2307.16789)] [[Code](https://github.com/OpenBMB/ToolBench)]

[↑ Back to contents](#contents)

<a id="e2l"></a>

## 3. Explicit to Latent (E → L)

Encode explicit interaction experience as reusable latent states and representations.

### Latents from Extracted Activations

Reuse internal activations produced while encoding past experience as attention states or behavioral steering representations, without optimizing the memory contents.

- (*ICLR 2026*) **LAG** — Log-Augmented Generation: Scaling Test-Time Reasoning with Reusable Computation. [[Paper](https://arxiv.org/abs/2505.14398)] [[Code](https://github.com/peterbaile/lag)]
- (*arXiv 2026*) **NPM** — Neural Procedural Memory: Empowering LLM Agents with Implicit Activation Steering. [[Paper](https://arxiv.org/abs/2606.29824)]

### Latents from Direct Optimization

Optimize experience-specific latent memory units, such as continuous prompts, using demonstration trajectories or outcome feedback.

- (*arXiv 2026*) **ELM** — Continual self-improvement with lightweight experiential latent memories. [[Paper](https://arxiv.org/abs/2606.17803)]
- (*arXiv 2026*) **LPM** — Latent Personal Memory: Represent Personal Memory as Dynamic Soft Prompts. [[Paper](https://arxiv.org/abs/2606.20911)]
- (*arXiv 2025*) **MAP-VLA**: Memory-Augmented Prompting for Vision-Language-Action Model in Robotic Manipulation. [[Paper](https://arxiv.org/abs/2511.09516)]

### Latents from Learned Mappings

Use shared learned encoders to map new interaction records directly into reusable latent representations, avoiding iterative optimization for each experience.

- (*arXiv 2026*) **ElasticMem**: Latent memory as a learnable resource for LLM agents. [[Paper](https://arxiv.org/abs/2605.30690)] [[Code](https://github.com/ulab-uiuc/ElasticMem)]
- (*arXiv 2026*) **FocusMem**: Factorizing content, readout, and trust in latent GUI memory. [[Paper](https://arxiv.org/abs/2608.04530)]
- (*Findings of ACL 2026*) **HyMEM** — Hybrid Self-evolving Structured Memory for Computer-Use Agents. [[Paper](https://arxiv.org/abs/2603.10291)] [[Code](https://github.com/NickSiboZhu/HyMEM-GUI-Agent)]
- (*arXiv 2026*) **LatentMem**: Customizing Latent Memory for Multi-Agent Systems. [[Paper](https://arxiv.org/abs/2602.03036)] [[Code](https://github.com/KANABOON1/LatentMem)]
- (*arXiv 2026*) **Mem-W**: Latent Memory-Native GUI Agents. [[Paper](https://arxiv.org/abs/2605.09317)] [[Code](https://github.com/bingreeky/Mem-W)]
- (*arXiv 2026*) **MemCompiler**: Compile, Don't Inject – State-Conditioned Memory for Embodied Agents. [[Paper](https://arxiv.org/abs/2605.07594)] [[Code](https://github.com/air-embodied-brain/MemCompiler)]
- (*arXiv 2025*) **Auto-scaling Continuous Memory** for GUI Agent. [[Paper](https://arxiv.org/abs/2510.09038)] [[Code](https://github.com/WenyiWU0111/CoMEM-Agent)]

[↑ Back to contents](#contents)

<a id="e2p"></a>

## 4. Explicit to Parametric (E → P)

Internalize interaction-derived supervision into the parameters of evaluators or behavioral policies.

<a id="evaluators"></a>

### Learning Evaluators

#### Recorded Supervision

Train evaluators with human judgments or execution assessments already recorded in interaction traces, including correctness labels, preferences, and critiques.

- (*ICLR 2026*) **SWE-RM**: Execution-Free Feedback for Software Engineering Agents. [[Paper](https://arxiv.org/abs/2512.21919)]
- (*arXiv 2025*) **GUI-Shepherd**: Reliable Process Reward and Verification for Long-Sequence GUI Tasks. [[Paper](https://arxiv.org/abs/2509.23738)]
- (*ICML 2025*) **SWE-Gym** — Training Software Engineering Agents and Verifiers with SWE-Gym. [[Paper](https://arxiv.org/abs/2412.21139)] [[Code](https://github.com/SWE-Gym/SWE-Gym)]
- (*ICLR 2024*) Let's Verify Step by Step. [[Paper](https://arxiv.org/abs/2305.20050)] [[Code](https://github.com/openai/prm800k)]
- (*arXiv 2023*) **Shepherd**: a critic for language model generation. [[Paper](https://arxiv.org/abs/2308.04592)]
- (*Proceedings of The 2nd Conference on Lifelong Learning Agents 2023*) **SuccessVQA** — Vision-Language Models as Success Detectors. [[Paper](https://proceedings.mlr.press/v232/du23b.html)]
- (*arXiv 2022*) Self-critiquing models for assisting human evaluators. [[Paper](https://arxiv.org/abs/2206.05802)]
- (*arXiv 2022*) **WebGPT**: Browser-assisted question-answering with human feedback. [[Paper](https://arxiv.org/abs/2112.09332)]

#### Derived Supervision

Construct evaluator training targets by inferring intermediate quality, progress, or credit from available interaction outcomes and trajectory structure.

- (*Proceedings of the ACM Web Conference 2026 2026*) **AgentPRM**: Process Reward Models for LLM Agents via Step-Wise Promise and Progress. [[Paper](https://arxiv.org/abs/2511.08325)]
- (*arXiv 2026*) **Agentic-Q** — Building Autonomous GUI Navigation via Agentic-Q Estimation and Step-Wise Policy Optimization. [[Paper](https://arxiv.org/abs/2602.13653)]
- (*arXiv 2026*) **SWE-Shepherd**: Advancing PRMs for Reinforcing Code Agents. [[Paper](https://arxiv.org/abs/2604.10493)] [[Code](https://github.com/mahirlabibdihan/swe-shepherd)]
- (*Findings of ACL 2026*) **ToolRM**: Towards Agentic Tool-Use Reward Modeling. [[Paper](https://aclanthology.org/2026.findings-acl.419/)] [[Code](https://github.com/lirenhao1997/ToolRM)]
- (*arXiv 2026*) **V-Droid**: Advancing Mobile GUI Agent Through Generative Verifiers. [[Paper](https://arxiv.org/abs/2503.15937)] [[Code](https://github.com/V-Droid-Agent/V-Droid)]
- (*ACL 2025*) **AgentRM**: Enhancing Agent Generalization with Reward Modeling. [[Paper](https://aclanthology.org/2025.acl-long.945/)] [[Code](https://github.com/thunlp/AgentRM)]
- (*ICML 2025*) **Similar** — Boosting Virtual Agent Learning and Reasoning: A Step-Wise, Multi-Dimensional, and Generalist Reward Model with Benchmark. [[Paper](https://arxiv.org/abs/2503.18665)] [[Code](https://github.com/antgroup/Similar)]
- (*arXiv 2025*) **InversePRM** — Process reward models for LLM agents: Practical framework and directions. [[Paper](https://arxiv.org/abs/2502.10325)] [[Code](https://github.com/sanjibanc/agent_prm)]
- (*arXiv 2025*) **ProgRM**: Build Better GUI Agents with Progress Rewards. [[Paper](https://arxiv.org/abs/2505.18121)]
- (*arXiv 2024*) **OmegaPRM** — Improve Mathematical Reasoning in Language Models by Automated Process Supervision. [[Paper](https://arxiv.org/abs/2406.06592)]

#### Synthetic Supervision

Create additional evaluative evidence through generation or controlled construction, then use it to train evaluators.

- (*arXiv 2026*) **Rubric-Supervised Critic** — A Rubric-Supervised Critic from Sparse Real-World Outcomes. [[Paper](https://arxiv.org/abs/2603.03800)] [[Code](https://github.com/OpenHands/critic-rubrics)]
- (*Findings of ACL 2026*) **Agent-RRM** — Exploring Reasoning Reward Model for Agents. [[Paper](https://aclanthology.org/2026.findings-acl.95/)] [[Code](https://github.com/kxfan2002/Reagent)]
- (*ICML 2026*) **PolicyGuard** — Learning Efficient Guardrails for Compliance. [[Paper](https://proceedings.mlr.press/v306/wen26g.html)]
- (*ECCV 2026*) **OS-Oracle**: A Comprehensive Framework for Cross-Platform GUI Critic Models. [[Paper](https://arxiv.org/abs/2512.16295)] [[Code](https://github.com/numbmelon/OS-Oracle)]
- (*arXiv 2026*) **RoboReward**: General-Purpose Vision-Language Reward Models for Robotics. [[Paper](https://arxiv.org/abs/2601.00675)]
- (*ECCV 2026*) **ExeVRM** — Video-Based Reward Modeling for Computer-Use Agents. [[Paper](https://arxiv.org/abs/2603.10178)] [[Code](https://github.com/limenlp/ExeVRM)]
- (*ICLR 2026*) **WebArbiter**: A Generative Reasoning Process Reward Model for Web Agents. [[Paper](https://arxiv.org/abs/2601.21872)] [[Code](https://github.com/YaoZ720/WebArbiterCode)]
- (*NeurIPS 2025*) **GUI-Critic-R1** — Look Before You Leap: A GUI-Critic-R1 Model for Pre-Operative Error Diagnosis in GUI Automation. [[Paper](https://arxiv.org/abs/2506.04614)] [[Code](https://github.com/X-PLUG/MobileAgent/tree/main/GUI-Critic-R1)]
- (*NeurIPS 2025*) **Web-Shepherd**: Advancing PRMs for Reinforcing Web Agents. [[Paper](https://arxiv.org/abs/2505.15277)] [[Code](https://github.com/kyle8581/Web-Shepherd)]

<a id="policies"></a>

### Learning Behavioral Policies

#### Imitation Learning

Internalize demonstrated behavior by training a policy to predict recorded actions and reasoning in their interaction contexts.

- (*AAAI 2025*) **CITI**: Enhancing tool utilizing ability in large language models without sacrificing general performance. [[Paper](https://doi.org/10.1609/aaai.v39i22.34573)]
- (*NAACL 2025*) **NAT**: Enhancing Agent Tuning with Negative Samples. [[Paper](https://aclanthology.org/2025.naacl-long.378/)] [[Code](https://github.com/Reason-Wang/NAT)]
- (*ICLR 2025*) **ToolGen**: Unified Tool Retrieval and Calling via Generation. [[Paper](https://arxiv.org/abs/2410.03439)] [[Code](https://github.com/Reason-Wang/ToolGen)]
- (*ACL 2024*) **Agent Lumos**: Unified and modular training for open-source language agents. [[Paper](https://aclanthology.org/2024.acl-long.670/)] [[Code](https://github.com/allenai/lumos)]
- (*Findings of ACL 2024*) **Agent-FLAN**: Designing data and methods of effective agent tuning for large language models. [[Paper](https://aclanthology.org/2024.findings-acl.557/)]
- (*Findings of ACL 2024*) **AgentTuning**: Enabling Generalized Agent Abilities for LLMs. [[Paper](https://aclanthology.org/2024.findings-acl.181/)] [[Code](https://github.com/THUDM/AgentTuning)]
- (*arXiv 2023*) **FireAct**: Toward language agent fine-tuning. [[Paper](https://arxiv.org/abs/2310.05915)] [[Code](https://github.com/anchen1011/FireAct)]
- (*NeurIPS 2023*) **Pix2Act** — From pixels to UI actions: Learning to follow instructions via graphical user interfaces. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/6c52a8a4fadc9129c6e1d1745f2dfd0f-Abstract-Conference.html)] [[Code](https://github.com/google-deepmind/pix2act)]
- (*NeurIPS 2023*) **ToolkenGPT**: Augmenting frozen language models with massive tools via tool embeddings. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8fd1a81c882cd45f64958da6284f4a3f-Abstract-Conference.html)] [[Code](https://github.com/Ber666/ToolkenGPT)]

#### Preference Learning

Turn comparative evidence about actions or trajectories into policy updates that favor preferred behaviors over alternatives.

- (*arXiv 2026*) **EntroPO-DPO** — Building coding agents via entropy-enhanced multi-turn preference optimization. [[Paper](https://arxiv.org/abs/2509.12434)]
- (*arXiv 2026*) **TIPO** — Mobile GUI Agent Privacy Personalization with Trajectory Induced Preference Optimization. [[Paper](https://arxiv.org/abs/2604.11259)]
- (*ICLR 2026*) **HPL** — Solving the Granularity Mismatch: Hierarchical Preference Learning for Long-Horizon LLM Agents. [[Paper](https://arxiv.org/abs/2510.03253)] [[Code](https://github.com/PatrickG1014/HPL)]
- (*ICLR 2025*) **M-DPO** — Building math agents with multi-turn iterative preference learning. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/40eff1670d6b08bb1bda48b0c5f30110-Abstract-Conference.html)] [[Code](https://github.com/WeiXiongUST/Building-Math-Agents-with-Multi-Turn-Iterative-Preference-Learning)]
- (*AAAI 2025*) **WEPO**: Web Element Preference Optimization for LLM-based Web Navigation. [[Paper](https://doi.org/10.1609/aaai.v39i25.34863)] [[Code](https://github.com/KLGR123/WEPO)]
- (*EMNLP 2024*) **DMPO** — Direct Multi-Turn Preference Optimization for Language Agents. [[Paper](https://aclanthology.org/2024.emnlp-main.138/)] [[Code](https://github.com/swt-user/DMPO)]
- (*ACL 2024*) **ETO** — Trial and Error: Exploration-Based Trajectory Optimization of LLM Agents. [[Paper](https://aclanthology.org/2024.acl-long.409/)] [[Code](https://github.com/Yifan-Song793/ETO)]
- (*EMNLP 2024*) **IPR** — Watch Every Step! LLM Agent Learning via Iterative Step-level Process Refinement. [[Paper](https://aclanthology.org/2024.emnlp-main.93/)] [[Code](https://github.com/WeiminXiong/IPR)]

#### Reinforcement Learning

Use rewards from interaction experience to optimize behavioral policies for expected cumulative return, assigning credit across sequential decisions.

- (*ICLR 2026*) **AgentGym-RL**: An Open-Source Framework to Train LLM Agents for Long-Horizon Decision Making via Multi-Turn RL. [[Paper](https://arxiv.org/abs/2509.08755)] [[Code](https://github.com/woooodyy/AgentGym-RL)]
- (*arXiv 2026*) **BranPO**: Scalable Contrastive Branch Sampling for Long-Horizon Agentic Reinforcement Learning. [[Paper](https://arxiv.org/abs/2602.03719)] [[Code](https://github.com/YubaoZhao/BranPO)]
- (*ICLR 2026*) **IGPO** — Information Gain-based Policy Optimization: A Simple and Effective Approach for Multi-Turn Search Agents. [[Paper](https://arxiv.org/abs/2510.14967)] [[Code](https://github.com/GuoqingWang1/IGPO)]
- (*ICLR 2026*) **ReTool**: Reinforcement Learning for Strategic Tool Use in LLMs. [[Paper](https://arxiv.org/abs/2504.11536)] [[Code](https://github.com/ReTool-RL/ReTool)]
- (*Findings of ACL 2026*) **SQL-ASTRA**: Alleviating Sparse Feedback in Agentic SQL via Column-Set Matching and Trajectory Aggregation. [[Paper](https://aclanthology.org/2026.findings-acl.920/)]
- (*ICLR 2026*) **Tree-GRPO** — Tree Search for LLM Agent Reinforcement Learning. [[Paper](https://arxiv.org/abs/2509.21240)] [[Code](https://github.com/AMAP-ML/Tree-GRPO)]
- (*Findings of EACL 2026*) **Turn-PPO**: Turn-Level Advantage Estimation with PPO for Improved Multi-Turn RL in Agentic LLMs. [[Paper](https://aclanthology.org/2026.findings-eacl.328/)]
- (*arXiv 2026*) **T²PO**: Uncertainty-guided Exploration Control for Stable Multi-Turn Agentic Reinforcement Learning. [[Paper](https://arxiv.org/abs/2605.02178)] [[Code](https://github.com/WillDreamer/T2PO)]
- (*NeurIPS 2025*) **GiGPO** — Group-in-Group Policy Optimization for LLM Agent Training. [[Paper](https://arxiv.org/abs/2505.10978)] [[Code](https://github.com/langfengQ/verl-agent)]
- (*arXiv 2025*) **RAGEN**: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning. [[Paper](https://arxiv.org/abs/2504.20073)] [[Code](https://github.com/RAGEN-AI/RAGEN)]
- (*arXiv 2025*) **Search-R1**: Training LLMs to reason and leverage search engines with reinforcement learning. [[Paper](https://arxiv.org/abs/2503.09516)] [[Code](https://github.com/PeterGriffinJin/Search-R1)]
- (*NeurIPS 2025*) **SoLS** — Succeed or Learn Slowly: Sample Efficient Off-Policy Reinforcement Learning for Mobile App Control. [[Paper](https://arxiv.org/abs/2509.01720)]
- (*NeurIPS 2025*) **ToolRL**: Reward Is All Tool Learning Needs. [[Paper](https://arxiv.org/abs/2504.13958)] [[Code](https://github.com/qiancheng0/ToolRL)]
- (*ICML 2024*) **ArCHer**: Training Language Model Agents via Hierarchical Multi-Turn RL. [[Paper](https://arxiv.org/abs/2402.19446)] [[Code](https://github.com/YifeiZhou02/ArCHer)]
- (*NeurIPS 2024*) **POAD** — Reinforcing LLM agents via policy optimization with action decomposition. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/bc09efb501c801ed92e181e26a885c2d-Abstract-Conference.html)] [[Code](https://github.com/morning9393/ADRL)]

[↑ Back to contents](#contents)

<a id="p2p"></a>

## 5. Parametric to Parametric (P → P)

Use a parametric evaluator’s judgments to guide updates to an actor’s parametric policy.

### Evaluator-Guided Imitation Learning

Use a parametric evaluator to select or correct candidate behaviors, producing imitation targets for actor training.

- (*arXiv 2026*) **LEAFE** — Internalizing Agency from Reflective Experience. [[Paper](https://arxiv.org/abs/2603.16843)]
- (*Findings of ACL 2025*) **ATLaS**: Agent Tuning via Learning Critical Steps. [[Paper](https://aclanthology.org/2025.findings-acl.1299/)]
- (*ICLR 2025*) **LEAP** — Better than Your Teacher: LLM Agents That Learn from Privileged AI Feedback. [[Paper](https://arxiv.org/abs/2410.05434)] [[Code](https://github.com/sanjibanc/leap_llm)]
- (*NeurIPS 2025*) **CGI** — The lighthouse of language: Enhancing LLM agents via critique-guided improvement. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f09e8dd9274cb7c2dd0dc65ffc6f427a-Abstract-Conference.html)]
- (*arXiv 2025*) **STeP** — Training LLM-Based Agents with Synthetic Self-Reflected Trajectories and Partial Masking. [[Paper](https://arxiv.org/abs/2505.20023)]
- (*EMNLP 2024*) **Re-ReST**: Reflection-Reinforced Self-Training for Language Agents. [[Paper](https://aclanthology.org/2024.emnlp-main.861/)] [[Code](https://github.com/PlusLabNLP/Re-ReST)]
- (*arXiv 2024*) Training Agents with Weakly Supervised Feedback from Large Language Models. [[Paper](https://arxiv.org/abs/2411.19547)]
- (*arXiv 2023*) **ReST meets ReAct**: Self-Improvement for Multi-Step Reasoning LLM Agent. [[Paper](https://arxiv.org/abs/2312.10003)]

### Evaluator-Guided Preference Learning

Use parametric evaluative judgments to compare candidate actions or trajectories and construct preference supervision for actor updates.

- (*arXiv 2025*) **CollabUIAgents** — Advancing language multi-agent learning with credit re-assignment for interactive environment generalization. [[Paper](https://arxiv.org/abs/2502.14496)] [[Code](https://github.com/THUNLP-MT/CollabUIAgents)]
- (*Findings of ACL 2025*) **ECPO** — Expectation Confirmation Preference Optimization for Multi-Turn Conversational Recommendation Agent. [[Paper](https://aclanthology.org/2025.findings-acl.307/)] [[Code](https://github.com/XueyangFeng/ECPO)]
- (*NeurIPS 2025*) **SPORT** — Iterative Tool Usage Exploration for Multimodal Agents via Step-wise Preference Tuning. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/55d16334943f8728073e17139e5baa3d-Abstract-Conference.html)] [[Code](https://github.com/SPORT-Agents/SPORT-Agents)]
- (*ACL 2025*) **SDPO**: Segment-level direct preference optimization for social agents. [[Paper](https://aclanthology.org/2025.acl-long.607/)] [[Code](https://github.com/AlibabaResearch/DAMO-ConvAI/tree/main/SDPO)]
- (*arXiv 2025*) **STEVE**: A Step Verification Pipeline for Computer-Use Agent Training. [[Paper](https://arxiv.org/abs/2503.12532)] [[Code](https://github.com/FanbinLu/STEVE-R1)]
- (*arXiv 2025*) **SWEET-RL**: Training Multi-Turn LLM Agents on Collaborative Reasoning Tasks. [[Paper](https://arxiv.org/abs/2503.15478)] [[Code](https://github.com/facebookresearch/sweet_rl)]
- (*arXiv 2024*) **Agent Q**: Advanced Reasoning and Learning for Autonomous AI Agents. [[Paper](https://arxiv.org/abs/2408.07199)]

### Evaluator-Guided Reinforcement Learning

Translate a parametric evaluator’s assessments into rewards or advantage signals that guide actor policy optimization.

- (*arXiv 2026*) **CM2**: Reinforcement Learning with Checklist Rewards for Multi-Turn and Multi-Step Agentic Tool Use. [[Paper](https://arxiv.org/abs/2602.12268)] [[Code](https://github.com/namezhenzhang/CM2-RLCR-Tool-Agent)]
- (*Findings of ACL 2026*) **CriticSearch**: Fine-grained credit assignment for search agents via a retrospective critic. [[Paper](https://aclanthology.org/2026.findings-acl.596/)] [[Code](https://github.com/zhyaoch/CriticSearch)]
- (*ICML 2026*) **DR Tulu**: Reinforcement Learning with Evolving Rubrics for Deep Research. [[Paper](https://arxiv.org/abs/2511.19399)] [[Code](https://github.com/rlresearch/dr-tulu)]
- (*ACL 2026*) **CW-GRPO** — Enhancing LLM-based Search Agents via Contribution Weighted Group Relative Policy Optimization. [[Paper](https://aclanthology.org/2026.acl-long.1462/)] [[Code](https://github.com/zsxmwjz/CW-GRPO)]
- (*ICML 2026*) **ReSeek**: A Self-Correcting Framework for Search Agents with Instructive Rewards. [[Paper](https://arxiv.org/abs/2510.00568)] [[Code](https://github.com/TencentBAC/ReSeek)]
- (*ICLR Agents in the Wild (Spotlight) 2026*) **ATLAS** — Scaling Agentic Capabilities, Not Context: Efficient Reinforcement Finetuning for Large Toolspaces. [[Paper](https://arxiv.org/abs/2603.06713)]
- (*COLM 2025*) **SWiRL** — Synthetic Data Generation & Multi-Step RL for Reasoning & Tool Use. [[Paper](https://arxiv.org/abs/2504.04736)]
- (*ICLR 2025*) **WebRL**: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning. [[Paper](https://arxiv.org/abs/2411.02337)] [[Code](https://github.com/THUDM/WebRL)]
- (*NeurIPS 2024*) **DigiRL**: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning. [[Paper](https://doi.org/10.52202/079017-0397)] [[Code](https://github.com/DigiRL-agent/digirl)]

[↑ Back to contents](#contents)

<a id="composite"></a>

## 6. Composite Transformation Processes

These processes connect transformations through intermediate experience artifacts or coupled actor and evaluator updates.

<a id="coevolution"></a>

### 6.1 Evaluator–Actor Co-Evolution

#### Shared-Parameter Self-Judging

Couple acting and judging within a shared model that supplies evaluative feedback for its own improvement; successive updates also change the judging capability.

- (*arXiv 2026*) **Self-Guide** — Co-Evolution of Policy and Internal Reward for Language Agents. [[Paper](https://arxiv.org/abs/2604.03098)]
- (*arXiv 2026*) **CoNL** — Conversation for non-verifiable learning: Self-evolving LLMs through meta-evaluation. [[Paper](https://arxiv.org/abs/2601.21464)]
- (*ACL 2026*) **CoPC** — Measure Twice, Click Once: Co-Evolving Proposer and Visual Critic via Reinforcement Learning for GUI Grounding. [[Paper](https://aclanthology.org/2026.acl-long.960/)]
- (*EMNLP 2025*) **Meta-Rewarding** Language Models: Self-Improving Alignment with LLM-as-a-Meta-Judge. [[Paper](https://aclanthology.org/2025.emnlp-main.583/)]
- (*arXiv 2025*) **SCIR** — Self-Consistency of the Internal Reward Models Improves Self-Rewarding Language Models. [[Paper](https://arxiv.org/abs/2502.08922)]
- (*ICML 2024*) **Self-Rewarding** Language Models. [[Paper](https://arxiv.org/abs/2401.10020)]

#### Separated-Parameter Co-Training

Update distinct actor and evaluator models through a recurring exchange of actor-generated experience and evaluative feedback.

- (*ICLR 2026*) **iStar** — Agentic Reinforcement Learning with Implicit Step Rewards. [[Paper](https://arxiv.org/abs/2509.19199)]
- (*ACL 2026*) **ECHO** — No More Stale Feedback: Co-Evolving Critics for Open-World Agent Learning. [[Paper](https://aclanthology.org/2026.acl-long.576/)]
- (*TMLR 2026*) **PRIME** — Process Reinforcement through Implicit Rewards. [[Paper](https://arxiv.org/abs/2502.01456)] [[Code](https://github.com/PRIME-RL/PRIME)]
- (*ICML 2026*) **RLAnything**: Forge Environment, Policy, and Reward Model in Completely Dynamic RL System. [[Paper](https://arxiv.org/abs/2602.02488)] [[Code](https://github.com/Gen-Verse/Open-AgentRL)]
- (*ACL 2025*) **Mutual-Taught** for Co-adapting Policy and Reward Models. [[Paper](https://aclanthology.org/2025.acl-long.794/)] [[Code](https://github.com/Stycoo/Mutual-Taught)]
- (*NeurIPS 2025*) **Tango** — RL Tango: Reinforcing Generator and Verifier Together for Language Reasoning. [[Paper](https://arxiv.org/abs/2505.15034)] [[Code](https://github.com/kaiwenzha/rl-tango)]
- (*NeurIPS 2025*) **UI-Genie**: A Self-Improving Approach for Iteratively Boosting MLLM-based Mobile GUI Agents. [[Paper](https://arxiv.org/abs/2505.21496)] [[Code](https://github.com/Euphoria16/UI-Genie)]
- (*NeurIPS 2024*) **ReST-MCTS∗**: LLM self-training via process reward guided tree search. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/76ec4dc30e9faaf0e4b6093eaa377218-Abstract-Conference.html)] [[Code](https://github.com/THUDM/ReST-MCTS)]

<a id="e2e2p"></a>

### 6.2 Artifact Induction before Actor Training (E → E → P)

Induce explicit skills, reflections, or guidelines from interactions, then use these artifacts as privileged training guidance to internalize the resulting behavior in an actor.

- (*arXiv 2026*) **ERL** — Experiential Reinforcement Learning. [[Paper](https://arxiv.org/abs/2602.13949)] [[Code](https://github.com/microsoft/experiential_rl)]
- (*arXiv 2026*) **OPCD** — On-Policy Context Distillation for Language Models. [[Paper](https://arxiv.org/abs/2602.12275)] [[Code](https://github.com/microsoft/LMOps/tree/main/opcd)]
- (*arXiv 2026*) **OEL** — Online Experiential Learning for Language Models. [[Paper](https://arxiv.org/abs/2603.16856)] [[Code](https://github.com/microsoft/LMOps/tree/main/oel)]
- (*arXiv 2026*) **OPD-Evolver**: Cultivating holistic agent evolver via on-policy distillation. [[Paper](https://arxiv.org/abs/2606.17628)] [[Code](https://github.com/bingreeky/opd-evolver)]
- (*arXiv 2026*) **OPID**: On-policy skill distillation for agentic reinforcement learning. [[Paper](https://arxiv.org/abs/2606.26790)] [[Code](https://github.com/jinyangwu/OPID)]
- (*arXiv 2026*) Rethinking Continual Experience Internalization for Self-Evolving LLM Agents. [[Paper](https://arxiv.org/abs/2606.04703)] [[Code](https://github.com/RUCBM/ExpInternalization)]
- (*arXiv 2026*) **SEED**: Self-evolving on-policy distillation for agentic reinforcement learning. [[Paper](https://arxiv.org/abs/2607.14777)] [[Code](https://github.com/jinyangwu/SEED)]
- (*arXiv 2026*) **SIRI**: Self-internalizing reinforcement learning with intrinsic skills for LLM agent training. [[Paper](https://arxiv.org/abs/2606.02355)]
- (*arXiv 2026*) **Skill-SD**: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents. [[Paper](https://arxiv.org/abs/2604.10674)]
- (*arXiv 2026*) **UCOB**: Learning to utilize and evolve agentic skills via credit-aware on-policy bidirectional self-distillation. [[Paper](https://arxiv.org/abs/2606.29502)] [[Code](https://github.com/TU2021/UCOB)]

<a id="p2e2p"></a>

### 6.3 Self-Training and Distillation (P → E → P)

#### Self-Training

Train an actor on curated trajectories generated by itself or its earlier checkpoints, using selection, weighting, comparison, or repair to improve the training experience.

- (*ACL 2025*) **AgentEvol** — AgentGym: Evaluating and Training Large Language Model-Based Agents across Diverse Environments. [[Paper](https://aclanthology.org/2025.acl-long.1355/)] [[Code](https://github.com/WooooDyy/AgentGym)]
- (*ACL 2025*) **OpenWebVoyager**: Building Multimodal Web Agents via Iterative Real-World Exploration, Feedback and Optimization. [[Paper](https://aclanthology.org/2025.acl-long.1336/)] [[Code](https://github.com/MinorJerry/OpenWebVoyager)]
- (*Findings of ACL 2025*) **STeCa**: Step-level Trajectory Calibration for LLM Agent Learning. [[Paper](https://aclanthology.org/2025.findings-acl.604/)] [[Code](https://github.com/WangHanLinHenry/STeCa)]
- (*NeurIPS 2024*) **LFMs** — Policy Improvement Using Language Feedback Models. [[Paper](https://doi.org/10.52202/079017-1387)] [[Code](https://github.com/vzhong/language_feedback_models)]
- (*arXiv 2024*) **A³T** — ReAct Meets ActRe: When Language Agents Enjoy Training Data Autonomy. [[Paper](https://arxiv.org/abs/2403.14589)]
- (*NeurIPS 2022*) **STaR**: Bootstrapping Reasoning with Reasoning. [[Paper](https://arxiv.org/abs/2203.14465)] [[Code](https://github.com/ezelikman/STaR)]

#### Distillation

Train a student using behavioral experience or corrections supplied by a distinct teacher, curating the supervision to preserve useful behavior and support student learning.

- (*Findings of ACL 2026*) **SmartAD**: Capacity-Aligned Agent Distillation for Small Language Models. [[Paper](https://aclanthology.org/2026.findings-acl.1349/)]
- (*ICML 2026*) **SCoRe** — Student-Centered Distillation Narrows the Agentic Gap between Small and Large LLMs. [[Paper](https://proceedings.mlr.press/v306/lyu26j.html)] [[Code](https://github.com/haruhi-sudo/SCoRe)]
- (*EMNLP 2025*) **Agentic-R1**: Distilled Dual-Strategy Reasoning. [[Paper](https://aclanthology.org/2025.emnlp-main.604/)] [[Code](https://github.com/StigLidu/DualDistill)]
- (*ICLR 2025*) **AgentRefine**: Enhancing agent generalization through refinement tuning. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a3cc50126338b175e56bb3cad134db0b-Abstract-Conference.html)]
- (*NeurIPS 2025*) **Agent Distillation** — Distilling LLM Agent into Small Models with Retrieval and Code Tools. [[Paper](https://arxiv.org/abs/2505.17612)] [[Code](https://github.com/Nardien/agent-distillation)]
- (*Findings of EMNLP 2024*) **AgentBank**: Towards generalized LLM agents via fine-tuning on 50000+ interaction trajectories. [[Paper](https://aclanthology.org/2024.findings-emnlp.116/)]
- (*ICML 2024*) **DeDer** — Embodied CoT Distillation from LLM to Off-the-Shelf Agents. [[Paper](https://arxiv.org/abs/2412.11499)]
- (*ICML 2024*) **MAGDi**: Structured distillation of multi-agent interaction graphs improves reasoning in smaller language models. [[Paper](https://proceedings.mlr.press/v235/chen24ah.html)] [[Code](https://github.com/dinobby/MAGDi)]

[↑ Back to contents](#contents)

<a id="related-surveys"></a>

## 7. Related Surveys

Surveys and roadmaps on agent memory, adaptation, self-evolution, agentic reinforcement learning, and post-training.

- (*TMLR 2026*) A Survey of Agent Memory in the Second Half: Towards Self-Evolving and Long-Horizon Agents. [[Paper](https://arxiv.org/abs/2602.06052)]
- (*TMLR 2026*) A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence. [[Paper](https://arxiv.org/abs/2507.21046)]
- (*arXiv 2026*) Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills. [[Paper](https://arxiv.org/abs/2512.16301)]
- (*Findings of ACL 2026*) From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms. [[Paper](https://aclanthology.org/2026.findings-acl.2069/)]
- (*IEEE TPAMI 2026*) Lifelong Learning of Large Language Model Based Agents: A Roadmap. [[Paper](https://doi.org/10.1109/TPAMI.2025.3650546)]
- (*arXiv 2026*) Memory in the Age of AI Agents. [[Paper](https://arxiv.org/abs/2512.13564)]
- (*TMLR 2026*) The Landscape of Agentic Reinforcement Learning for LLMs: A Survey. [[Paper](https://arxiv.org/abs/2509.02547)]
- (*arXiv 2025*) A Survey on Post-Training of Large Language Models. [[Paper](https://arxiv.org/abs/2503.06072)]
- (*Frontiers of Computer Science 2024*) A Survey on Large Language Model Based Autonomous Agents. [[Paper](https://doi.org/10.1007/s11704-024-40231-1)]

[↑ Back to contents](#contents)

<a id="contributing"></a>

## 🤝 Contributing

Suggestions for missing papers, metadata corrections, and official code links are welcome. Please include the paper title, a public paper link, and the transformation category it relates to. For a new method, a brief explanation of its source experience, reusable target, and transformation approach helps place it in the taxonomy.
