---
layout: post
title: Book Notes 
published: True
tags: [book, AI]
date: 2026-04-02 13:58:39 +0400
excerpt: A Scratchpad for my reference readings while designing course at Queen's.
comments: True
thumbnail: img/rlhf/ch2_attari.png
---

I designed and taught [AI Engineering](https://awaisrauf.com/ecs8060/) at Queen's University Belfast in the summer of 2026, a course on building reliable and robust intelligent systems with foundation models. As part of designing the module, I have read two books that, together, serve as a comprehensive reference. This post is a collection of rough notes and reflections from those readings.

I am planning a complete redesign of the course for 2027 and will share more details soon.

[LLMs were not harmed for this post, only used for spelling and grammatical corrections.]

**Table of Contents**

- [Reinforcement Learning from Human Feedback](#rlhf)
  - [Chapter 1 -- Introduction](#rlhf-ch1)
  - [Chapter 2 -- Timeline](#rlhf-ch2)
  - [Chapter 3 -- Training Overview](#rlhf-ch3)
  - [Chapter 4 -- Instruction Finetuning](#rlhf-ch4)
  - [Chapter 5 -- Reward Modeling](#rlhf-ch5)
  - [Chapter 6 -- Reinforcement Learning](#rlhf-ch6)
  - [Chapter 6.1 -- Reinforcement Learning -- Policy Gradient](#rlhf-ch6-1)
  - [Chapter 6.2 -- Reinforcement Learning -- RLOO, PPO, GRPO](#rlhf-ch6-2)
  - [Chapter 6.3 -- Reinforcement Learning -- Implementation Details](#rlhf-ch6-3)
  - [Chapter 6.4 -- Reinforcement Learning -- PPO and GRPO Implementations](#rlhf-ch6-4)
  - [Chapter 7 -- Reasoning and Inference Time Scaling](#rlhf-ch7)
  - [Chapter 7.1 -- Reasoning and Inference Time Scaling -- Reasoning Training Methods](#rlhf-ch7-1)
  - [Chapter 8 -- Direct Alignment Algorithms](#rlhf-ch8)
- [AI Engineering](#ai-engineering)
  - [Chapter 5 -- Prompt Engineering](#aie-ch5)
  - [Chapter 6 -- RAG and Agents](#aie-ch6)
  - [Chapter 7 -- Finetuning](#aie-ch7)
  - [Chapter 8 -- Data Engineering](#aie-ch8)
  - [Chapter 9 -- Inference Optimization](#aie-ch9)

## Reinforcement Learning from Human Feedback {#rlhf}

### Chapter 1 -- Introduction {#rlhf-ch1}

Reinforcement learning with human feedback (RLHF) is a technique to incorporate human knowledge into AI systems.
    - For tasks that are hard to specify
    - Where signals available are human preferences
  
> Can we solve hard problems with basic preference signals guiding the optimization process

RLHF can be described in three basic steps:

1. An LLM trained to follow human instructions
2. Collection of reward data to model human preferences
3. Optimizing LLM with RL optimizer of choice on data generated with LLM and reward through reward model

<img src="/deepCuriosity/img/rlhf/ch1_three_steps.png" style="width: 75%;">

RLHF is one part of post-training, whereas post-training is a set of methods to make LLM more useful for downstream tasks. Three categories

1. Instruction / Supervised Fine Tuning (IFT / SFT): Training model to follow human instructions. More about learning language features. 
2. RLHF: Training models to follow human intent with preference signals. Learning style and subtle human prefs with preference signal
3. RL with Verifiable Rewards (RLVR): Boosts performance on domains where verifiable rewards can be extracted.

Instruction tuning allows these models respond reliably in question-answer format, while RLHF would instill format (e.g., markdown answers), style, warm tone etc.

RLHF generalizes better across domains compared to other methods. SFT learns next token prediction while RLHF is more focused on teaching a overall good vs bad answer to the model.

RLHF is more complex to implement and more costly in terms of compute, data and complexity. But it is also essential to get the best performance.

#### Intuition for Post Training

- Elicitation Interpretation: To amplify valuable behaviour in the base model.
   Base models have a lot of potential but because they answer with next token prediction, it takes a lot of building around them to realize their potential
    However, increasingly, post-training is becoming more important and going beyond just superficial alignment

    - Base language models trained with RL for reasoning on math problems also perform well on other reasoning tasks. 
   
- Post training's challenge is to transition model from a next word predictor machine to proper question answering while also extracting the intelligence it has learned from the internet scale data. 

#### How We Got Here

1. Release of ChatGPT renewed the mood for RLHF
2. Then the excitement of Alpaca, Dolly, Vicuna etc
3. Then there was an era of doubt and skepticism 
4. Direct Preference Optimization showed that you can do RLHF with few moving parts
5. Release of larger OS models (Nemotron, llama) showed extensive use of post-training
6. Now, the innovation is mainly in RLVR

#### Book Outline

It Mainly Consists of three themes

1. Core Training Pipeline
2. Data and Preferences
3. Practical Considerations

Overarching theme of the book: "How to map the complexities of human values and objectives into systems that we use every day. 

### Chapter 2 -- Timeline {#rlhf-ch2}

<img src="/deepCuriosity/img/rlhf/ch1_timeline.png" style="width: 75%;">

TAMER proposed to use iterative scoring of agent actions to train reward models 

Christiano et al. applied RLHF on Atari, showing that human selecting trajectories of game could be more useful than environment interaction.

<img src="/deepCuriosity/img/rlhf/ch2_attari.png" style="width: 50%;" >

From 2019 to 2022, started with GPT2 and GPT3, labs started using RLHF to scale LLM.

From 2023, after the release of ChatGPT, started the era of extensive use of RLHF.

### Chapter 3 -- Training Overview {#rlhf-ch3}

RLHF, while optimizing a simple loss function, involves training a multiple different models in sequence and then linking them in complex online optimization.


#### Problem Formulation



RLHF is based on classical RL, where an agent takes an action $$a_t$$ sampled from a policy $$\pi(a_t \mid s_t)$$ to maximize the reward $$r_t(a_t, s_t)$$, where $$s_t$$ is state of the environment.

- A policy is a function that maps state to probability distribution over actions. In, deep reinforcement learning, the policy is learned through a deep neural net.

- Traditionally, environment evolves with a transition (dynamics) $$p(s_{t+1} \mid s_t,a_t)$$ with an initial state of $$\rho_0(s_0)$$.

- Together with policy and transition defines trajectory distribution. A trajectory's overall probability is

$$
p_{\pi}(\tau) = \rho_0(s_0) \prod_{t=0}^{T-1} \pi(a_t | s_t) p(s_{t+1} \mid s_t, a_t)
$$

- Across a finite horizon of $$T$$, the goal of an RL agent is to solve following optimization, where $$\gamma$$ is discount factor for future reward vs reward now.

$$
\max_{\pi} \mathbf{E}_{\tau \sim p_{\pi}} \sum_{t=0}^{T-1} \gamma^t r(s_t, a_t).
$$

The expected reward for a policy is $$J(\pi)$$ with optimal value $$J^{\star} = \max_{\pi} J(\pi)$$.

- For continuing tasks, $$T \to \infty$$ and formulation relies on discount factor to keep objective well defined. 

<img src="/deepCuriosity/img/rlhf/ch3_rl_loop.png" style="width: 50%;">


##### Difference Between Standard RL and RL for LLMs

RLHF is less open ended. There are 3 major differences compared to standard RL. 

1. Reward function instead of environment-based static reward
2. No next states. Each rollout is a prompt and a completion.
3. No discount factor (or $$\gamma=1$$) and single reward at the end. 

Given the single turn nature and no discount factor, the optimization problem becomes

$$
\max_{\pi} \mathbf{E}_{\tau \sim \pi} r_{\theta}(s_t, a_t)
$$

So, RLHF is heavily inspired from RL but quite distinct in actual optimization. Other differences are as follows: 

<img src="/deepCuriosity/img/rlhf/ch3_rl_rlhf.png" style="width: 75%;">


##### Fine Tuning and Regularization

In RLHF, base model starts with strong capabilities. To avoid it drifting away and over optimization, a regularization penalty is added to the optimization that penalizes divergence from the original point.

$$
\max_{\pi} \mathbf{E}_{\tau \sim \pi} [r_{\theta}(a_t, s_t)] + \beta \mathcal{D}_{KL}(\pi(.|s_t) | \pi_{ref}(.|s_t))
$$

A lot of effort in RLHF goes into how to setup KL budget. 

<img src="/deepCuriosity/img/rlhf/ch_3_rlhf_loop.png" style="width: 50%;">

##### Optimization Tools

- Reward models: Model trained to mimic human preferences, given a text gives a reward scalar
- Instruction Fine tuning: Finetuning before applying RLHF to make model follow conversation format. 
- Rejection Sampling: Candidate completions in IFT are filtered by reward model.
- Policy Gradients: RL used in seminal paper to update parameters. 
- Direct alignment Algorithms: Where model learns directly from preference data instead of training a reward model

##### Subtle Advantages of RL in Post-training Language Models

Many alternative post-training optimization tools have come out and are simpler compared to RL (e.g., rejection sampling). Although RL requires larger infrastructure compared to these optimization tool but RL still wins out. The gradients updates provided by RL generally help model much better: 

1. RL can fix the rough edges making model easier to chat with
2. RL can be done surgically. The model does a good job of learning where prompt distribution lies, not squashing general capabilities.

Overall, RLHF methods are robust, scalable, effective and flexible, opening large new fields of experimentation.

#### Canonical Training Methods

##### InstructGPT

1. Instruction tuning on 10k examples to teach model to follow question-answer format and basic skills
2. Training a reward model on 100k pairwise prompts. Based on instruction tuned model and captures diverse values one want to instill.
3. Training instruction tuned model on 100k separate prompts with RLHF.

This recipe is foundational but have been changed significantly.

<img src="/deepCuriosity/img/rlhf/ch3_instructGPT.png">


##### Tulu

Modern models go through much more optimization stages. Example following.

<img src="/deepCuriosity/img/rlhf/ch3_tulu3.png">

Most capable model's training recipes have not been released. They have been trained many more times and may even have specialized models that are merged at the end to get models that work really well at the end.

1. Instruction tuning on 1M samples gathered from GPT-4o and Anthropic
2. On-policy preference data on 1M reference pairs
3. RL with verifiable rewards on 10k samples

<img src="/deepCuriosity/img/rlhf/ch3_tulu_v2.png" style="width: 75%;">

##### DeepSeek R1

1. Cold start with 100k+ on policy reasoning samples. Sampled from earlier checkpoint and heavily filtered to instill a specific reasoning process.

2. Large Scale Reinforcement Learning Training. Repeatedly covers reasoning problems with the model, doing RLVR until model converges on several benchmarks.

3. Rejection Sampling and SFT. Near convergence, they apply rejection sampling to the RL checkpoint to build a IFT of 800k samples. Then finetune the model on 3/4 reasoning and 1/4 general queries. 

4. Mixed RL training on reasoning problems (with verifiable rewards) with general preference tuning to polish the model.

### Chapter 4 -- Instruction Finetuning {#rlhf-ch4}

IFT is simplest method to adapt a language model to a task distribution. 

#### Chat Templates and Structure of Instructions

- Defining a pattern to user queries so model can follow. 
- Pre-trained model only knows <bos_token>, padding token to train on batches and <eos_token> for end. 
  - When prompted with <bos_token>, base model will keep generating until it runs out of its context window or encountered <eos_token>.
- All post training methods rely on this formatting also called **chat template**.
  
Chat template. All information passed has an associated role (system, assistant, user, etc). Special tokens are used to separate

```text
<|im_start|>system
You are a helpful assistant ....<|im_end|>
<|im_start|>user
How many helicopters are there in the universe.<|im_end|>
<|im_start|>assistant
```

This is the format modern language models follow consistently to exchange information and can be extended for multi-turn conversations.

Many other formatting exist.

#### Best Practices for Instruction Finetuning

IFT is well established. Many ways to achieve successful xxx. Instruction tuning with quantization of some model parameters makes training very accessible (QLoRA). In narrow domains, without harder skills (math), smaller focused datasets can achieve better performance (Lima).

1. High dataset is crucial. Models mostly learn from completions and not prompts.

2. Around 1M prompts can be used to create a model for excellent RLHF and post-training. Further, scaling has diminishing returns.

3. Best prompts are those in similar with distribution of downstream tasks.

4. If multiple stages are done after IFT (e.g., RLHF), model can recover from noise of IFT. Crafting overall optimization is more important.

#### Implementation Details

Loss function is same as pretraining and many other details remain same, but some other differ. 

1. Compared to pretraining, IFT uses much small batch size to optimize well on narrower task while keeping overall generalization of model.
   Example: OLMo 7B uses 1024 batch size for pretraining but only 256 prompts for IFT. This means less concurrent GPU usage.
2. Prompt masking. Prompts are masked, unlike pretraining. So model only learns from responses. 
3. Multi-turn masking. Two ways of masking
   1. Final turn only. Tokens in the final assistant turn are included, earlier turns are masked. Longer conversations can be unrolled to create N examples with only last user assistant turn unmasked. 
   2. User turn masking. All user turns are masked, all assistant turn included in the loss. 
4. Same loss as pretraining but data differs.
5. Smaller LR. Uses LR 1-2 orders of magnitude smaller than pretraining to optimize different dynamics (small batch size, strong initialization, ).
   for instance, OLMo uses learning rate of 3x10-4 for pretraining and 10-6 for IFT. Large batch sizes create small variance gradient which means less destabilizing update.
   LR is warmed over a small fraction of steps and then decayed linearly. Teams sweep over multiple learning rates and select best one on heldout set. 

### Chapter 5 -- Reward Modeling {#rlhf-ch5}

Reward models enable LLMs learn hard to specify preferences. Success of reward also show capacity of deep learning to learn complex dynamics. These models are reward proxies for downstream optimization. Unlike RL's static environment based reward, reward gives dynamic reward. 

Reward models output probability of a given text being of high quality. Bradley-Terry model of preference defines the probability that a given text is close to preferred response in training.


#### Training a Bradley Terry Reward Model

Bradley-Terry model of preference defines probability that in a pairwise comparison of two item, a judge preferring response $$i$$ over response $$j$$

$$
p(i>j) = \dfrac{p_i}{p_i+p_j}.
$$

The model assumes that each item has a latent strength $$p_i$$ ($$p_i >0$$) and observed preferences are noisy reflection of these noisy values.

The formulation is reformulated to the unbounded version with $$p_i = e^{r_i}$$ and probability becomes

$$
p(i>j) = \dfrac{e^{r_i}}{e^{r_i} + e^{r_j}} = \sigma(r_i - r_j).
$$

To train a reward model, we need a loss function. A linear head is attached to an LLM to produce a scalar score. Given a prompt $$x$$ and two responses $$y_1$$ and $$y_2$$, the model output conditional probability of each response $$r_{\theta}(y_1 \mid x)$$ and $$r_{\theta}(y_2 \mid x)$$, then the probability that $$y_1$$ is preferred over $$y_2$$ is

$$
P(y_1 > y_2|x) = \dfrac{exp^{r_{\theta}(y_1|x)}}{exp^{r_{\theta}(y_1|x)} + exp^{r_{\theta}(y_2|x)}}
$$

and $$y_c$$ is chosen one while $$y_r$$ is the rejected, dejected and cursed one. 

The resulting loss encourages model to give higher score to human preferred response. 

$$
\arg \max_{\theta} P(y_c > y_r | x) = \arg \max_{\theta} \dfrac{exp^{r_{\theta}(y_c|x)}}{exp^{r_{\theta}(y_c|x)} + exp^{r_{\theta}(y_r|x)}}
$$

We can derive following minimization formulation from here 

$$
\arg \max_{\theta} \dfrac{1}{1 + \exp^{-(r_{\theta}(y_c|x) - r_{\theta}(y_r|x))}}
$$

and

$$
\mathcal{L}(\theta) = \arg \min_{\theta} -\log \sigma(r_{\theta}(y_c|x) - r_{\theta}(y_r|x))

= - \log \sigma (\Delta)
$$



And equivalent softplus

$$
\mathcal{L}(\theta) = \arg \min_{\theta} \log(1 + e^{(r_{\theta}(y_r|x) - r_{\theta}(y_c|x))})

$$

#### Default Model Arch

The reward model computes score only from the EOS token's hidden state and applies contrastive loss $$-\log(y_c-y_r)$$.

<img src="/deepCuriosity/img/rlhf/ch5_loss.png" style="width: 50%;">

#### Implementation Example

Implementation of model and loss is straightforward. The complexity lies in setting up data loader and inference pipeline, and distributed learning systems.

#### Reward Model Variants

##### Preference Margin Loss

It is possible to use magnitude of preference when scores or rankings are provided. However, most common approach is to binarize the data along preference direction. 

LLama 2 proposed to use margin $$m(y_c, y_r)$$

$$
\mathcal{L}(\theta) = \arg \min_{\theta} - \log (\sigma( r_{\theta}(y_c \mid x) - r_{\theta}(y_r \mid x))\ - m(y_c, y_r)))
$$

It was dropped from llama3 because of diminishing returns. 

##### Balancing Multiple Comparisons per Prompt

InstructGPT used $$K=4-7$$ completions per prompt and explored $$(K, 2)$$ combinations. Because the comparisons are too correlated, shuffling them naively causes reward model to overfit. To avoid overfitting, they re-weighted contribution to the loss based on prompts rather than pairs. Without this re-weighting, prompts with more completions would contribute more to the loss.

In practice, they kept all the completions of one prompt to one batch, averaging in single group, reducing overfitting and loss becomes.

$$
\mathcal{L}(\theta) = 
    - \dfrac{1}{(K, 2)} \mathbf{E}_{(x, y_c, y_r) \sim D} - \log ( \sigma(r(y_c \mid x) - r(y_r \mid x))
)
$$

#### Outcome Reward Models

For reasoning heavy tasks. Data is constructed similar to preference tuning. Architecture of the model is also similar: a linear layer appended to lm producing a single logit for each token predicting binary label (correct 1, incorrect 0). The loss is a bit different. It consists of language modeling objective and per token binary classification loss

$$
\mathcal{L}(\theta) = \mathbf{E}_{(s, r) \sim D} [ r \log(p(s)) + (1-r) \log(p(s))],
$$

where r is binary label, $$p(s)$$ is the probability of correctness by model. Completions tokens are used while prompt tokens are masked with -100.


#### Process Reward Models

Train to generate reward at every step of the chain of thought reasoning. It requires reward at the end of each reasoning step.

<img src="/deepCuriosity/img/rlhf/ch5_prm.png" style="width: 50%;">

A binary labeled PRM is optimized with per-step loss cross entropy loss.

$$
\mathcal{L}_{PRM} = - \mathbf{E}_{x, s \sim D} \big[ \sum_{i=0}^K y_{s_i} \log(r(s_i \mid x, s<i )) + (1-y_{s_i} \log (1- r(s_i \mid x, s<i)) \big],
$$

where $$s$$ is a sampled chain of thought with $$K$$ annotated ($$y_{s_i}$$) reasoning steps.

<img src="/deepCuriosity/img/rlhf/ch5_reward_compare.png" style="width: 50%;">

#### Inference 

**Bradley-Terry or Preference Model**

Input: x, y
output: reward scalar
Usage: rerank completions, choose top-k or use in RLHF

How good is whole answer

**Outcome Reward Models**

Input: x, y
Output: per token correctness
Usage: what parts of output looks good, score finished candidates, aggregate via mean, min (tail risk), product 
Aggregate: mean correctness, minimum $$p_t$$, average over last m token, thresholding

which parts are good

**Process Reward Model**

Input: x, steps
Output: score at step boundaries
Usage: score completed chain of thought, guide search

which steps are good


#### Generative Reward Modeling

Ask a good llm to be reward model. 

```text
[System]
Please act as an impartial judge and evaluate the quality of the responses provided by
two AI assistants to the user question displayed below.
You should choose the assistant that follows the user's instructions and answers the
user's question better.
Your evaluation should consider factors such as the helpfulness, relevance, accuracy,
depth, creativity, and level of detail of their responses.
Begin your evaluation by comparing the two responses and provide a short explanation.
Avoid any position biases and ensure that the order in which the responses were
presented does not influence your decision.
Do not allow the length of the responses to influence your evaluation.
Do not favor certain names of the assistants.
Be as objective as possible.
After providing your explanation, output your final verdict by strictly following this
format: "[[A]]" if assistant A is better, "[[B]]" if assistant B is better, and "[[C]]"
for a tie.
[User Question]
{question}
[The Start of Assistant A's Answer]
{answer_a}
[The End of Assistant A's Answer]
[The Start of Assistant B's Answer]
{answer_b}
[The End of Assistant B's Answer]
```

But it is still behind reward modeling.

To reduce variance of ratings, common approach is to get ratings at sampling temperature of 0. 

### Chapter 6 -- Reinforcement Learning {#rlhf-ch6}

In RLHF, RL algorithm slowly updates model weights based on reward from reward model. The policy (model being trained) takes prompts and generates completions, reward model scores completions, and RL optimizer takes gradient step based on this. RL algos run for many epochs, and often thousand or millions of batches across a larger set of prompts.

<img src="/deepCuriosity/img/rlhf/ch6_rl_loop.png" style="width: 75%;">

#### Role of RL in RLHF

The algos that popularized RLHF were policy gradient reinforcement learning algos, such as proximal policy optimization (PPO), Group Relative Policy Optimization and REINFORCE that use recently generated samples to update their model rather than storing role plays in a buffer like DQN.

While RL part is complex, largest determining factor for success is data provided as inputs.

After ChatGPT, efforts to recreate it were built with PPO. Later studies showed potential of REINFORCE like algorithms, *touted* for their simplicity over PPO. These algos do not require reward model, saving memory. Later Group Relative Policy Optimization came for reasoning tasks.

##### Basics of RL Algo

- Two models are required a policy (models being trained) and reward model. A frozen copy of previous weights of policy model as reference.
- PPO requires another model -- a learned value function that estimate how good each token was in action, also an LLM updated during training. 

- The main difference in algorithms in this chapter are
  1. how they estimate a quantity called advantage: how good current action (completion) is compared to average
  2. how they constrain policy updates so the optimization is stable


#### Policy Gradient Algorithms

At its core, this chapter is dedicated to understanding following shape,


$$
\Delta \theta \propto \Psi_t \nabla_{\theta} \log \pi_{\theta}(a_t \mid  s_t)
$$

Two components

1. $$\nabla_{\theta} \log \pi_{\theta}$$ -- which direction in parameter space makes more likely for action $$a_t$$
2. $$\Psi_t$$ -- scalar, how good was it

By putting these two components, you get policy update. $$\Psi_t$$ is simple, <0 makes action $$a_t$$ makes action less likely and >0 makes it more likely . 

$$\nabla_{\theta}\log\pi_{\theta}$$ or policy gradient is computing which parameter contribute to making action $$a_t$$ more or less likely and if we should make it more or less likely to occur in future.

The objective of RL algos is to maximize future discounted rewards across trajectories comprising of $$s \in \mathcal{S}$$ and actions $$a \in \mathcal{A}$$. The objective is discounted reward

$$
 G_t = R_{t+1}+ \gamma R_{t+2} + ... = \sum_{k=0}^{\infty} \gamma^{k} R_{t+k+1}
$$

or 

$$
G_t = G_{t+1} + R_{t+1}
$$

This return is basis for a learning function that estimates future reward given current state

$$
V(s)= \mathbf{E}[G_t \mid  S_t=s]
$$

All policy algos optimize a policy $$\pi_{\theta}(s\mid a)$$ to maximize expected return. This objective can be expressed using induced value function $$V^{\pi_{\theta}}(s)$$.

The objective we want to maximize can be written as, where $$d^{\pi_{\theta}}$$ is state visitation distribution induced by policy $$\pi_{\theta}(a\mid s)$$

$$
J(\theta) = \sum_{s} d^{\pi_{\theta}}(s) V^{\pi_{\theta}}(s)
$$

In finite MDP, this is sum over all states. However, in reality we estimate it by sampling rollouts from current policy. In RLHF, this would be giving prompts $$x_i$$ to the policy (language model) and getting responses

$$
J(\theta) = \dfrac{1}{B} \sum_{i=0}^{B} R(x_i, y_i)
$$

and in MDP, per step view

$$
\tilde{J}(\theta) = \dfrac{1}{B} \sum_{t=0}{T_i} \sum_{i=0}{B} \gamma^t r_{t,i}
$$


The core of policy algorithm is determining the gradient w.r.t. finite-time expected return over current policy. Then parameters can be updated with 

$$
\theta \leftarrow \theta + \Delta_{\theta} J(\theta)
$$

##### Derivation of Policy Gradient

Another way to represent $$J$$ is

$$
J(\theta) = \mathbf{E}_{\tau \in \pi_{theta}} [R(\tau)],
$$

where $$\tau = (s_0,a_0, ...., )$$ is a trajectory sampled from policy and $$R(\tau)$$ is total reward for the trajectory: $$R(\tau) = \sum_{t=0}^{\infty} r_t$$ and 

$$
J(\theta) = \int_{\tau} p_{\theta}(\tau) R(\tau) d\tau.
$$

where $$p$$ can be represented as

$$
p_{\theta}(\tau) = p(s_0) \Pi_i \pi_{\theta}(a_t\mid  s_t)p(s_{t+1} \mid a_t,s_t )
$$

and taking gradient of objective function 

$$
\nabla_{\theta} J(\theta) = \int_{\tau} \nabla_{\theta} p_{\theta}(\tau) R(\tau) d\tau
$$

we can replace $$p_{\theta}$$ from $$J$$ by using log gradient trick

$$
\nabla_{\theta} \log p = \dfrac{\nabla_{\theta} p}{ p} \implies \nabla p = p \nabla \log p
$$

Replacing this in the original equation, we get 

$$
\nabla_{\theta} J = \int_{\tau} p(\tau) \nabla_{\theta} \log p(\tau) R(\tau) d \tau 

= \mathbf{E}_{\tau \sim \pi_{\theta}} [\nabla_{\theta} \log p_{\theta}(\tau) R(\tau)]
$$

writing it as trajectory is useful as we can approximate it as Monte Carlo rollouts $$\dfrac{1}{B} \sum_{i=0}^B R(\tau_i)$$ for a trajectory sampled $$\tau_i \sim \pi_{\theta}$$.

Let's get back to $$p$$

$$
\log p_{\theta}(\tau) = \log p(s_0) + \sum_{i=0}^{\infty} \log \pi_{\theta}(a_t\mid  s_t) +  \log \sum_{i=0}^{\infty}p(s_{t+1} \mid a_t,s_t )
$$

Taking the gradient of this, the first and last terms are 0 because $$p(s_0)$$ does not depend on $$\theta$$, only middle term survives.

$$
\nabla_{\theta} \log  p_{\theta}(\tau) = \sum_{i=0}^{\infty} \nabla_{\theta} \log \pi_{\theta}(a_t\mid  s_t)
$$

This is important because this means that gradient of trajectory distribution collapses to  sum of gradient of language model policy probabilities.

```python
seq_log_probs = (token_log_prob * completion_mask).sum(dim=1)
loss = - (seq_log_probs * advantage).mean()
loss.backward()
```

Policy gradient can be written as

$$
\nabla_{\theta} J(\theta) = \mathbf{E}_{\tau \sim \pi_{\theta}} \left[
    \sum_{t=0}^{\infty} \nabla_{\theta} \log \pi_{\theta}(a_t\mid s_t) R(\tau)
\right]
$$

which is often written as

$$
\nabla_{\theta} J(\theta) = \mathbf{E}_{\tau \sim \pi_{\theta}} \left[
\sum_{t=0}^{\infty} \nabla_{\theta} \log \pi_{\theta}(a_t \mid s_t) \Psi(\tau) 
\right]
$$

where $$\Psi(\tau)$$ can take many forms. One form is advantage that is more relevant to LLMs. 

$$
A(s_t, a_t) = Q(s_t, a_t) - V(s_t) = r_t + \gamma V(s_{t+1}) - V(s_t)
$$ 

This is temporal difference (TD) residual, a fundamental quantity in RL that predicts gap between value function prediction and what actually happened, deriving value function updates. In practice, a learned function $$\tilde{V}$$ is used to derive the residual.

### Chapter 6.1 -- Reinforcement Learning -- Policy Gradient {#rlhf-ch6-1}

##### Vanilla Policy Gradient

A vanilla implementation optimizes the above expression for $$J$$ w.r.t. to policy params. 

$$
\nabla_{theta} J(\theta) = \mathbf{E}_{\tau} \left[

    \sum_{t=0}{T} \log \pi_{\theta}(\tau)(a_t \mid s_t) R_t
\right]
$$

A common problem is high variance in gradient updates. 

The variance comes from gradient updates from estimating return G which comes from small set of rollouts from the environment that are susceptible to noise due to the fact the stochastic nature of LLM generation with temperature $$>0$$. The variance across return estimates is higher in domains with sparse reward (0, 1)

To avoid this, value estimate is normalized called baselines. effectively normalizing by the value of the state relative to the downstream action. Simplest ones are average or moving average over batch of rewards.

##### REINFORCE

Three components to reward function (e.g., policy upgrade)

1. Positive learning rate or $$\alpha$$
2. Offset reinforcement: baseline $$b$$ or other normalization to improve the stability.
3. e: $$\Delta_{\theta} = \alpha(r-b)e$$, where $$e$$ is the eligibility term which would be policy update $$\nabla_{\theta} \log \pi_{\theta}(a_t\mid s_t)$$

In policy gradient terms, generalized return $$G_t$$

$$
\nabla_{\theta} J(\theta) = \mathbf{E}_{\tau \sim \pi_{\theta}} \left[ \sum_{t=0}^{T} \nabla_{\theta} \log \pi_{theta}(a_t\mid s_t) (G_t - b(s_t))\right]
$$

Here, $$G_t - b(s_t)$$ is advantage of policy at current state

$$
\nabla_{\theta} J(\theta) = \mathbf{E}_{\tau \sim \pi_{\theta}} \left[ \sum_{t=0}^{T} \nabla_{\theta} \log \pi_{theta}(a_t\mid s_t) A_t \right]
$$

REINFORCE is a specific implementation of vanilla policy gradient that uses Monte Carlo to estimate gradient.

<img src="/deepCuriosity/img/rlhf/ch6_reinforce.png" style="width: 75%;">

### Chapter 6.2 -- Reinforcement Learning -- RLOO, PPO, GRPO {#rlhf-ch6-2}

##### REINFORCE Leave one out (RLOO)

Basic difference with REINFORCE: it takes average over other sample rewards in batch rather than taking average over all samples. Leaves current sample out, making the gradient estimator unbiased.

This only works if there are multiple trajectories per prompt. Specifically, given $$k$$ trajectories per prompt $$s$$, the baseline is defined as

$$
b(s, a_k) = \dfrac{1}{1-K} \sum_{i=1, i\neq k}^n R(s, a_i)
$$

and advantage is, 

$$
A(s, a_k) = R(s, a_k) - b(s, a_)
$$

This is simple low variance, per prompt advantage. RLOO does not use value network. RLOO aggregates per token KL over the completion and folds that scalar into sequence reward. 


##### Proximal Policy Optimization (PPO)

PPO is one of the foundational algorithms behind RLHF and has been used in DOTA and OpenAI's Five. Here is the objective it maximizes 


$$
J(\theta) = \mathbf{E}_{t} [\min(p_t(\theta)A_t, clip(p_t(\theta), 1-\epsilon, 1+\epsilon)A_t)]
$$

where

$$
p_t(\theta) = \dfrac{\pi_{\theta}(a_t \mid s_t)}{\pi_{\theta}^{old}(a_t \mid s_t)}
$$

And in practice, for sequence, we can calculate this as follows

$$
J(\theta) = \dfrac{1}{\mid a \mid} \sum_{t=0}^{\mid a \mid} \min(p_t(\theta)A_t, clip(p_t(\theta), 1-\epsilon, 1+\epsilon)A_t)
$$

Here 

- Ratio $$p$$ is importance sampling. This is because expectation in original formulation of $$\nabla_{\theta} J(\theta)$$ is taken over trajectories from updated policy. However, we have sampled make multiple gradient updates over a batch.
- Clipping is to make sure there no destructively large policy update when ratio is much higher than 1.
- Ratio is calculated by subtracting log probs and exponentiating them.

<img src="/deepCuriosity/img/rlhf/ch6_ppo.png" style="width: 75%;">

###### Understanding Updates with PPO Objective

The main part in PPO objective is the ratio $$p(\theta)$$. Let's see how different advantage and ratio affects the updates.

For any batch of data, ratio starts with 1. In the next step, it may be more or less than 1 given step direction. Common practice is to take 1-4 gradient steps before updating old policy.

The PPO objective is maximized by changing the probability of sampled actions. The objective controls both positive and negative advantage and make sure that updates are within $$\epsilon$$ away from the ratio. 

###### Value Function in PPO

Another copy of model that predicts per token value. In traditional RL, it is future return from current state discounted. In PPO, it is learned function that acts as baseline similar to Monte Carlo estimation of baseline in REINFORCE, except that it is learned. In practice, this is per-token return after subtracting KL term. 

PPO has two losses. One to learn new policy and one to learn value function. Value function uses GAE which SOTA. Other, Monte Carlo based methods can also be used.

##### Group Relative Policy Optimization (GRPO)

Introduced by DeepSeekMath. Very similar to PPO but avoids learning value function. It simplifies value estimation by assigning same value to each token in a sequence. The estimate is done by collecting multiple completions ($$a_i$$) and rewards $$r_i$$ i.e. Monte Carlo Estimation accumulated over a group of completions. 

Given a prompt $$s_t$$ and a group of completions $$a_1, a_2, ..., a_G$$.

$$
J(\theta) = \dfrac{1}{G} \sum_{t=0}^{G} \left[ \min\left(

p_t(\theta)A_t, clip(p_t(\theta), 1-\epsilon, 1+\epsilon)A_t
\right) -
\beta KL(\pi_{\theta} \mid \pi_{\theta}^{old})
\right]
$$

And this can be expanded into per token objective:

$$
J(\theta) = \dfrac{1}{G} \sum_{t=0}^G \dfrac{1}{\mid a_i \mid} \sum_{i=0}^{\mid a_i \mid} \min \left(p_{t, i}(\theta) A_{i, t}, clip(p_{i, t}(\theta), 1-\epsilon, 1+\epsilon) \right) - \beta KL(\pi_{\theta} \mid \pi^{old})
$$

where $$p_t(\theta) = \dfrac{\pi}{\pi^{ref}}$$ is the ratio as in PPO and advantage calculated as follows: 

$$
A_i = \dfrac{r_i - mean(r_1, r_2, ..., r_G)}{std(r_1, ..., r_G)}
$$

<img src="/deepCuriosity/img/rlhf/ch6_gpro.png" style="width: 75%;">


Intuitive Understanding: For a group of completions, GRPO is trying to make completions more like correct solutions and unlike incorrect solutions for a single prompt. Easier way to calculate advantage: how much better is a specific action compared to average at a given state.

Compared to other methods, GRPO can run with significantly more responses per prompt because advantage entirely about relative value of completion for a prompt.

A single prompt generates multiple responses by current policy and gives valuable context to group-wise GRPO advantage estimate. 


##### Group Sequence Policy Optimization (GSPO)

GRPO with sequence level importance ratios. 



#### Summary of Algorithms

**REINFORCE**

$$
J(\theta) = -\dfrac{1}{T} \sum_{t=0}^{T} \log \pi_{\theta}(a \mid s_t) (G_t - b(s_t))
$$

### Chapter 6.3 -- Reinforcement Learning -- Implementation Details {#rlhf-ch6-3}

#### Implementations

Using RL for language models requires careful implementation of many small details. 

- EOS token may not be generated when working with batched generated texts. Reward model may penalize this. To circumvent, reward from EOS token is considered and otherwise assign a penalty.

- What version of pre-trained model (base, sft-ed, rlhf-ed) as an initialization for value network.

##### Policy Gradient Basics

A simple implementation of policy gradient is to use advantages to estimate policy gradient: 

```python
pg_loss = - advantages * ratio
```

ratio: per-token probability ratio computed from log probability difference.

Policy parameters needs to be changed in a direction that makes pg_loss decrease. Positive advantages, with negative sign, means that higher ratio would be better, which means model parameters will increase likelihood of current sequence of tokens. 

##### Loss Aggregate Tradeoffs

One decision is how to convert per-token loss to a final scalar via aggregating.

Per-Sequence Normalization: each sequence contributes to the loss equally, irrespective of length. Used in PPO, DRPO.
$$
\mathcal{L} = \dfrac{1}{B} \sum_{i=1}^B \dfrac{1}{\mid a_i \mid} \sum_{t=1}{\mid a_i\mid} l_{i,t}
$$

```python
pg_loss = ( 
    (per_token_loss * completion_mask).sum(dim=1) / completion_mask.avg(dim=1) 
).mean()
```

Per-token Normalization: longer sequences contribute more.

$$
\mathcal{L} =   \dfrac{ \sum_{i=0}^B \sum_{t=0}{\mid a_i\mid} l_{i,t}}{\sum_{i=1}^B \mid a_i\mid}
$$

```python
pg_loss = (per_token_loss * completion_mask).sum() / completion_mask.sum()
```

And based on maximum length sequence.

$$
\mathcal{L} = \dfrac{1}{B} \sum_{i=1}^B \dfrac{1}{L_{max}} \sum_{t=1}{\mid a_i\mid} l_{i,t}
$$

```python
pg_loss = ((per_token_loss * completion_mask).sum(dim=1) / l_max).mean()
```

Often in RLHF, method with best numerical stability or least loss variance is preferred. 

##### Bandits vs. MDP Framing

Per-token level loss means each token is an action and given a reward. This is MDP view and used when token level advantage using learned network and add per-token KL penalty. 

Bandit view (sequence level) views each sequence token and given a scalar reward for each sequence. This reward is then broadcasted to each token in sequence.

This framing also explains why discounting is not used in RLHF.

##### Asynchronous RL Systems

On-policy execution is default for policy gradient algorithms. This means generated sequences, getting reward and updating policy immediately. Models is always updated with latest rollouts. 

However, this is not how it is done in practice in large systems or even possible. 

Common practice is to run inference and training on separate GPUs that are optimized for said task. Common practice is to use a distributed process management library (e.g. Ray) that hands information between policy gradient update loop and inference loop often run by an engine like vLLM. 

Primary challenge is to keep training stable and maintaining learning signal.

<img src="/deepCuriosity/img/rlhf/ch6_distr_rl.png" style="width: 75%;">

##### Truncated Importance Sampling

For async training, we need estimation of expectation for a distribution (updated policy) but can only sample from non-updated policy. So to get estimate expectations in that way, importance sampling is used. 

Given differences in inference and training infrastructure and engines, it is also useful to differentiate between $$\pi^{learner}$$ and $$\pi^{sampler}$$. 

There are two ratios. One is $$\dfrac{\pi_{\theta}(a_t \mid s)}{\pi_{\theta}^{old}(a_t\mid s)}$$ that corrects for policy drift and kept closer to 1. 

Second one is TIS. TIS can account for numerical stability issues such as different engines for sampler vs learner. 

$$
\rho_t^{learner} = \dfrac{\phi_{\theta}^{learner}(a_t \mid s_t, a_{<t})}{\phi_{\theta}^{sampler} (a_t \mid s_t, a_{<t})}
$$

$$
\hat{\rho}_t^{learner} = \min(\rho_t^{learner}, C)
$$

and this is only capped on the upper side, no lower side capping, which means it can go down as close to zero as it may.

Both ratio are complementary and for different reasons and depend upon the algo. 

**For REINFORCE**:

$$
\nabla_{\theta} J(\theta) = \mathbf{E}_{s \sim \pi_{\theta}^{sampler}} \left [
    \rho_t^{learner} \cdot A_t \cdot \log \nabla_{\theta} \pi_{theta}^{learner}(a_t \mid s_t, a_{<t}) 
    \right]
$$

No old vs new ratio as there both are same.

**For PPO et al.**:

$$
\nabla_{\theta} J(\theta) = \mathbf{E}_{s \sim \pi_{\theta}^{sampler}} \left[
       \rho_t^{learner} \cdot \min( (\rho_t^{policy} A_t), clip(\rho_t^{policy}, 1+\epsilon, 1-\epsilon) \cdot A_t )

    \right]
$$

```python
C = 2.0

log_ratio = learner_probs - sampler_probs 
log_ratio = log_probs_ratio.clamp(-10, 10) # numerical safety 

tis_weight = torch.exp(log_ratio).clamp(max=C)

per_token_pg_loss = per_token_pg_loss * tis_weight.detach()
```

A major part of RL infra is bookkeeping around these logprobs.

### Chapter 6.4 -- Reinforcement Learning -- PPO and GRPO Implementations {#rlhf-ch6-4}

##### PPO Implementation 

```python
# Dims: B*G x T where G is num of generations

## This is for G or discounted return
# 1. subtract per-token kl penalty
rewards = rewards - self.beta * per_token_kl

values = value_network(completions)

# 2. Returns
B, T = rewards.shape[0], rewards.shape[1]
returns = torch.zeros_like(rewards)
running = torch.zeros(B)
# R_{t+1} + gamma * G_{t+1}
for t in reversed(range(T)):
    running = (rewards[:, t] + self.gamma * running) * completion_mask[:, t]
    returns[:, t] = running

## Advantage

advantages = returns - values.detach()
# numerical stability
advantages = (advantages - advantages.means()) / (advantages.std() + 1e-8)

ratio = torch.exp(new_log_pbs - log_pbs)

## loss
eps = 0.01
pg_loss_p1 = - ratio * advantages 
pg_loss_p2 = - torch.clamp(ratio, 1-eps, 1+eps) * advantages
pg_loss = torch.max(pg_loss_p1, pg_loss_p2)


## value function loss
val_loss = 0.5 * ((values - returns)**2)

per_token_loss = pg_loss + self.val_coeff * val_loss

## Sequence Loss
loss = (((per_token_loss * completion_mask).sum(dim=1))/completion_mask.sum(dim=1)).mean()


## some logging and stuff
torch.no_grad():
    # 
    loss_prf = (loss_p1 > loss_p2).to(float).sum()
    per_token_kl_approx = None
    ## blah

```

##### GRPO Implementation

```python

# rewards shape: (B*G, 1)
# Seq shape: (B*G, T)

# calculate group-wise mean and std
mean_group_rewards = rewards.view(-1, group_gens).mean(dim=1)
std_group_rewards = rewards.view(-1, group_gens).std(dim=1)

mean_group_rewards = mean_group_rewards.repeat_interleave(group_gens, dim=0)
std_group_rewards = std_group_rewards.repeat_interleave(group_gens, dim=0)

# Advantage calc
advantages = (rewards - mean_group_rewards) / (std_group_rewards + 1e-8)
advantages = advantages.unsqueeze(1)

ratio = torch.exp(log_probs - old_log_probs)

pg_loss_1 = -advantages * ratio
pg_loss_2 = -advantages * torch.clamp(ratio, 1-self.eps, 1+self.eps)
pg_loss_max = torch.max(pg_loss_1, pg_loss_2)

per_token_loss = pg_loss_max + self.beta * per_token_kl

## summation 
loss = (((per_token_loss * completion_mask).sum(dim=1)) / (completion_mask.sum(dim=1))).mean()

```

The main difference with PPO are

1. KL term is subtracted from loss rather than rewards
2. rewards are per sequence rather than per token
3. No value function, instead group-wise

##### RLOO 

RLOO follows very similar implementation to that of GRPO except the PPO clipping part.

### Chapter 7 -- Reasoning and Inference Time Scaling {#rlhf-ch7}

- Reasoning models and inference time scaling did a massive step in LLMs performance in 2024-2025 and future.
- Inference time scaling=using more compute during generation (e.g., longer reasoning chains)

#### Role of Reinforcement Learning with Verifiable Rewards (RLVR)

The reasoning emerged with thinking models use combination of RL training to align preferences along with RL with verifiable rewards to dramatically increase capabilities of LLMs in several areas such as coding, reasoning, mathematics, and beyond. 

RLVR is very similar to RLHF but main difference being the reward model being optional and rather based on correctness of answer.

For instance, a natural language answer would need reward model but a math question usually have a crisp final answer that can be used to calculate final answer.

<img src="/deepCuriosity/img/rlhf/ch7_example.png" style="width: 75%;">

The answer may be produced in `boxed{}` or with any other similar tag to ease extraction. In coding, it could be unit tests. Unit tests based reward could be 0-1 or partial reward based on number of tests passed.

While RLVR idea is quite similar to classical RL idea, its core difference is how to apply it to LLMs without losing general capabilities while model being finetuned. 

The core progress on RLVR is having variety and depth of verifiable problems even if exact solution is not known a priori.

<img src="/deepCuriosity/img/rlhf/ch7_rlvr_loop.png" style="width: 60%;">

First models that deployed this were OpenAI's o1 and DeepSeek R1. 

Core challenge is reallocation of training stages and priority of different behaviours.

It's a three step process.

1. Get multiple answers to multiple questions 
2. Take gradient steps towards right answers
3. Keep revisiting the questions. 

This simple approach helps when done with careful distribution of data and stable training infrastructure by revisiting the same question again and again. And this approach even generalizes to questions of domains models have never seen. 

This approach allows model to search behaviour space and RL increases likelihood of behaviours that are correlated with correct answers. 

#### Origins of New Reasoning Models

The progress of RL-based training indicate progress in many areas 

1. Stability of RL can be solved.
2. Open source versions already exist. TRL, Instruct, veRL, OpenRLHF are among many frameworks available.

Multiple sources point to RL only being viable with models that came out after 2024, showing some sort underlying capabilities required to overcome the issues.

Inference time scaling is closely linked to RL training. RL training is used to elicit reasoning in LLMs. Training models with RL allows them to produce more tokens. But there is trade-off between tokens produced and performance gains. 


##### Future and Going Beyond RLVR

In many domains, RLVR is more aligned with goals of developers to be more focused on performance rather than behaviours. 

RLVR is focused on matching answers. RLVR helps model learn to produce right answers. While standard SFT is 1-2 passes over training data, RLVR takes 100s or even 1000s passes over data to make model learn behaviours. It could be seen as: Reinforcing positive behaviours that would work sparingly in the base model version into robust behaviours with RLVR. 

This shows that there are more ways to train LLMs to potentially useful behaviours.

#### Understanding Reasoning Training Methods 

The core challenge is using far more RLVR and applying other training methods in different orders. Traditionally, for a reasoning model, the core training step is either a large-scale RL run OR a large scale instruction tuning run on outputs of another model that has gone substantial amount of RLVR (aka distillation).

### Chapter 7.1 -- Reasoning and Inference Time Scaling -- Reasoning Training Methods {#rlhf-ch7-1}

#### Understanding Reasoning Training Methods

There is a revolution in reasoning-based training. These methods still use SFT, RL and RLVR but main change is using way more RLVR and applying each in diff order.

2025 was the first year with substantial inference time scaling.

##### Common Practices in Training Reasoning Models

1. **Offline Difficulty Filtering**. A core intuition of RLVR is that model only improves if there is a gradient in examples. If a model can solve 0% or 100% of the time, there is not gradient. So, one approach is to get N (e.g., 16) completions for each prompt and keep only if they are in 20-80% correct. 
2. **Per Batch Online Filtering**. In what order the problems should be presented to the model. Many models use online filtering: pre-built schedulers, saving hard problems for later run. 
3. **Removing KL Penalty** After a certain length of training, as objective becomes less prone to over-optimization, KL penalty is removed to allow model to explore more. 
4. **Relaxed Policy Gradient Clipping**. Some algorithms such as DAPO, has proposed modified version of clipping as clipping has shown to enable learning of spurious correlations when reward is sparse. 
5. **Off-policy Data (or fully async training)**. As response length in RL training and variance increases, compute can sit idle. To circumvent this, training is moving to async updates or how problems are arranged in batches to improve overall throughput. 
6. **Additional Format Rewards**. To encourage model to answer with right format, models have used minor reward for right format (e.g., <think> tags).
7. **Language Consistency Rewards**. To encourage models not to change language during reasoning
8. **Length Penalties**. Many models have introduced length penalties to avoid overthinking in models or for other purposes.
9. **Loss Normalization**. Group normalization in GRPO may introduce some biases so some algos tend to normalize at batch level.
10. **Parallel Test Time Compute Scaling**. Use multiple rollouts for a prompt and select best answer. 
11. **Text-only reasoning Boosts multimodal performance**. Training a multimodal model and then performing a text-only reasoning improves multimodal performance.
12. **Toggleable Reasoning with System Prompt**.



<img src="/deepCuriosity/img/rlhf/" style="width: 60%;">

### Chapter 8 -- Direct Alignment Algorithms {#rlhf-ch8}

DAA allows us to update models with RLHF without needing to train reward model OR using rl optimizers. DAA solves same preference learning problem with the same data that used in previous chapters. 

The lack of reward model and online optimizer reduces implementation complexity. 

The most important algo in this space is Direct Preference Optimization (DPO). At its core, DPO uses gradient ascent to solve the same constrained RLHF problem

$$
\max_{\pi} \mathbf{E}_{x \sim \mathcal{D}} \mathbf{E}_{y\sim \pi_{\theta}(y\mid x)} 
\left[

r_{\theta}(x, y) - \beta KL(\pi_{\theta}(y\mid x) \mid  \pi_{\theta}^{ref}(y\mid x))
\right]
$$

Best thing about DPO and other DAA is that it lowers barrier to entry as it is easier to setup on both toy and production problems. 

#### Direct Preference Optimization 

Directly optimizing policy directly optimizes policy to solve RLHF objective. The loss function compares how much of policy for accepted vs rejected samples shifted compared to reference model. The loss function derived from Bradley-Terry model is as follows. 

$$
\mathcal{L}_{DPO} = - \mathbf{E}_{x, y_c, y_r \sim \mathcal{D}} \left[
    \log \sigma \left(
   \beta \log \dfrac{\pi_{\theta}(y_c|x)}{\pi_{\theta}^{ref}(y_c|x)} - \beta \log \dfrac{\pi_{\theta}(y_r|x)}{\pi_{\theta}^{ref}(y_r|x)}
   \right)
\right]
$$

First term is how much policy has increased the prob of chosen completion relative to ref policy. Second does same for rejected one.

The $$\beta$$ is hp for balance between reward and KL divergence. This relies on implicit reward of DPO which is replaced the reward model,

$$
r_(x,y)= \beta \log \dfrac{\pi_r}{\pi_{ref}}
$$

DPO objective reparameterize to get probability of human preference data in terms of optimal policy rather than reward model.

##### Loss and Gradient

The loss for DPO is, which the optimizer must decrease. 

$$
\mathcal{L}_{DPO} = - \mathbf{E}_{x, y_c, y_r \sim \mathcal{D}} \left[
    \log \sigma \left(
   \beta \log \dfrac{\pi_{\theta}(y_c|x)}{\pi_{\theta}^{ref}(y_c|x)} - \beta \log \dfrac{\pi_{\theta}(y_r|x)}{\pi_{\theta}^{ref}(y_r|x)}
   \right)
\right]
$$

The loss will decrease when log ratio of chosen response is higher than log ratio of rejected one, normalized by reference response. In practice, it is sum of log-probs of model across sequence in data. Hence, DPO increases gap between log probabilities between chosen and rejected ones. 

## AI Engineering {#ai-engineering}

### Chapter 5 -- Prompt Engineering {#aie-ch5}

Prompt engineering is easiest method to adapt methods for specific applications. Make most out of it before moving to next steps. Prompt engineering is more like human-to-AI communication and it needs time to be an effective communicator.

#### Introduction to Prompting

It is an instruction to a model to perform a task and could be simple or complex. It has three components.

1. Task description. What should model do, including role you want it to play.
2. Examples of how to do the task.
3. The task. concrete task model needs to be done.

<img src="/deepCuriosity/img/ai_engineering/ch5-prompt_example.png">

Amount of prompt engineering depends on robustness of model. If model is robust to smaller changes in prompt, you may need less prompt engineering. Experiment with different structures.

##### In-context Learning: Zero-shot and Few Shot

The [GPT Paper](https://arxiv.org/abs/2005.14165) introduced in-context learning of GPT, which means model can learn from examples in the prompt without needing to update weights as was previously known. In-context learning allows models to learn continually (i.e., a form of continual learning) without needing model updates. So, a new JavaScript version does not require model to retrain.

The number of examples in prompt is called shot. No example: zero shot. 2 examples: 2 shot and so on. The number of examples in prompt can be found experimentally. As models are becoming more powerful, they may require fewer prompts.

##### System and User Prompt

System prompt is task description. User prompt is task. Usually, added together.

```python
<s>[INST]

<<SYS>>
{{ system_prompt }}
<</SYS>>

{{ user_message }} [/INST]
```

Both system and user prompt are added together and passed to the model. Models may focus on system prompt either because they have been post-trained to do so or they just focus more on initial part of the prompt.

Another important aspect is a model's chat template. This is how model is given the input. Different models use different chat templates. Make sure to use chat template compatible with the model.

```python
<|begin_of_text|><|start_header_id|>system<|end_header_id|>
{{ system_prompt }}<|eot_id|><|start_header_id|>user<|end_header_id|>
{{ user_message }}<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

##### Context Length and Context Efficiency

Context length of models is increasing from 1K for initial GPT-3 to 2M for Gemini. For comparison, 100k context fits a book. 2M context length can fit a whole codebase such as PyTorch.

However, not all parts of prompt are equal. To test which part of prompt model focuses more, needle in the haystack tests are used, where a random number and key is hidden somewhere (initial, middle or last) in the prompt and model is asked to retrieve value based on key. It is also possible to test it with question-answer pairs.

#### Prompt Engineering Best Practices

Distilled from model provider guides, Anthropic, Google, OpenAI and Meta.

##### Write Clear Instructions

Communications with AI should have clarity.

1. **Explain**. For instance, if you want model to score essays, tell scoring scale (0-5 or 0-10), tell what to do when uncertain (e.g., I don't know). Experiment with it to observe undesirable behaviour, e.g., if model gives fractional score, update instructions to not output fraction score. Tell it what sort of [audience these answers are for](https://x.com/simonw/status/1998083046990545203).
2. **Provide Examples**. Provide examples.
3. **Specify Output Format**. If you want model to be concise, tell it (e.g., no preamble before score). Downstream app may require a structured output such as JSON. Tell model structure, give example and provide markers of start and end of the prompts to tell where structured output starts and ends.

##### Provide Sufficient Context

Gathering required context is called context construction. Often necessary, e.g., company requirements. RAG, web search etc are also part of it. Model can be instructed to only use context to answer questions but no guarantee as knowledge may leak.

##### Break Complex Tasks into Simpler Subtasks

##### Give the model time to think

E.g., use Chain of Thought. Ask model to do step-by-step reasoning to make more systematic approach. Or, give a CoT template for the model to follow.

Self-critique can ask the model to check its own outputs. It may nudge model to think critically.

<img src="/deepCuriosity/img/ai_engineering/ch5-CoT_example.png">

##### Iterate on your Prompts

Play with model to find heuristics that work for a specific model. Look for people's experiences online, use model playground.

Test changes systematically and version your prompts.

Test prompts for whole system as well as sub system.

##### Evaluate Prompt Engineering Tools

You can also try a lot of tools available online. However, better to keep things simple at the start.

##### Organize and Version Prompts

Use git or other prompt-specific tools to version and organize prompts. 

#### Defensive Prompt Engineering

### Chapter 6 -- RAG and Agents {#aie-ch6}

Instructions tell models what to do. But for each task, model also needs context. Retrieval Augmented Generation (RAG) and Agents are two ways to provide the context. RAG provides external sources and Agents are about using external tools (e.g., calculator). Agents also allow models to interact with the world, address their shortcomings and gather information.

#### RAG

RAG is retrieving external data to enhance model's generation with better and relevant info, be it Wikipedia, users chat records or an internal database.

Sometimes, it is possible to give entire database (if it is small enough) to the model in the prompt but in many cases, it is not possible.

[Anthropic guide to RAG](https://www.anthropic.com/engineering/contextual-retrieval)

##### RAG Architecture

A RAG system consists of retriever and generator, where retriever gets the relevant information and a generator (e.g., an LLM) uses that to generate information. Both retriever and generator can be trained together to improve performance, but often they are taken off the shelf and used independently. 

The retriever quality is important. It comprises of two parts: an indexing step to index all the documents for quick later retrieval and a querying. Data is divided into chunks (process called chunking), so that retriever can retrieve smaller, relevant parts from the database. These retrieved chunks (or docs) are added with the user query and model generates output.

##### Retrieval Algorithms

Retrieval is finding relevant information from a database based on relevance to a given query. Retrieval algorithm first ranks all the documents based on the query. 

###### Term-based Retrieval

A simpler way to retrieve relevant document for a query is based on how many times words of that query occur in the documents. Based on this idea, a famous algorithm is TF-IDF, which is a combination of two different metrics.

1. Term Frequency. How many times a term has occurred in a document. Then, include documents that have highest number of occurrence of a term. Suppose $$f(t_i, D)$$ is occurrence of $$i-th$$ term in document D.

2. Inverse Document Frequency (IDF). The main idea is that the more a term appears, less its relevance. If $$N$$ denotes total number of document and $$C(t_i)$$ denotes number of documents that contain term $$t_i$$, then $$ IDF(t_i) = \log \dfrac{N}{C(t_i)}$$. The higher the term, more the frequency.

Simplest way to calculate TF-IDF score of a document $D$ with respect to query Q is

 $$Score(D, Q) = \sum_{i=1}^{q} IDF(t_i) \times f(t_i, D)$$.

Two most famous methods for TF-IDF are Elasticsearch and BM25. [Elasticsearch](https://github.com/elastic/elasticsearch?tab=readme-ov-file) is basis of many vector databases. These are based on a data structure called inverted index, a dictionary that maps from terms to documents that contain them. A simple sample of data structure is as follows.

A great document to understand BM25 is [The Probabilistic Relevance Framework:
BM25 and Beyond](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf).

|Term |Document Count| (Document Index, Term Frequency)|
|---|---|---|
|banana|2|(5, 2), (100, 1), ..|
|apple|9|(11, 3), (100, 1), ..|

It is also important to do basic post processing, such as lower case, tokenization (often part of standard NLP libraries such as spaCy, CoreNLP). 

###### Embedding-based Retrieval

Embedding-based retrieval uses lexical similarity instead of frequency to find relevant documents. Embedding-based retrieval has the following main components

1. An embedder (a model) that embeds query into vectors, same model is used during indexing to convert database into vector database
2. Retriever. Given an embedded query, fetch $$k$$ document chunks that are closest to query embedding.
3. Vector database. It stores vector of original database embedded with embedding model. Vectors must be embedded and stored so that they are easy to fetch. Fetching can use nearest neighbour algorithm, naive implementation could be
   1. Embed query and find similarity score between query vector and all document vectors
   2. Rank all documents by similarity and find $$k$$ that are closest to query vector

<img src="/deepCuriosity/img/ai_engineering/ch6-embedding_rag.png">

This naive kNN solution is expensive. There has been a lot of work in the space of approximate nearest neighbours (FAISS (Facebook AI Similarity Search) (Johnson et al., 2017), Google’s ScaNN (Scalable Nearest Neighbors) (Sun et al., 2020), Spotify’s Annoy (Bernhardsson, 2013), and Hnswlib (Hierarchical Navigable Small World)).

For fast retrieval, vector databases organize docs in buckets, graphs or trees. Vectors can be quantized or sparse. Different algorithms use different heuristics.

1. [Hierarchical Navigable Small World graphs](https://arxiv.org/pdf/1603.09320)
2. Product quantization for nearest neighbor search
3. https://zilliz.com/learn/vector-index

###### Comparing Retrieval Algorithms

Term-based retrieval is faster but embedding-based retrieval can be significantly improved over time. Embedding-based system may overlook obscure terms (e.g., ErrorNumber, product names). Hence, it is important to evaluate retrieval methods for your task.

The quality of a RAG can be judged based on data it fetches. Two main metrics are: 

**Retrieval Quality**. Two metrics.

1. Context Precision. Out of all docs retrieved, what percentage is relevant to query. 
2. Context Recall. Of all the documents relevant to query, what percentage is retrieved.

Create a test set with docs and queries. Annotate each document for being relevant for each query, either with humans or AI judge. For production, some systems only allow context precision. 

**Ranking Metrics**
Ranking of retrieved documents can be used to see relevancy of fetched documents. Metrics such as NDCG, MAP, MRR can be used. 

**Semantic Quality**
For semantic retrieval, also need to evaluate quality of embeddings. Can be evaluated independently (similar docs are closer in embeddings space) or how well they work for tasks. 

**Evaluate for Whole RAG**. Does it help generating high quality answers.

**Time and Cost**. RAG can add latency which may affect user experience. Embedding generation costs money. Vector storage and querying could be expensive.

More detailed indexing would increase the quality of fetching but would also increase cost of indexing and querying. For example, HNSW provides high accuracy and fast querying but more cost to build index. LSH is quicker but slower during querying.

[ANN Benchmarks](https://ann-benchmarks.com/index.html) benchmark several ANN algorithms on following metrics. 

1. Recall. Fraction of nearest neighbours found by the algorithm.
2. Query Per Second. Number of queries algo can handle per second.
3. Build time. Indexing time. Imp if frequent indexing.
4. Index size. important for scalability and storage requirements.

[BEIR](https://arxiv.org/abs/2104.08663) is benchmarking harness.

###### Combining Retrieval Algos

Hybrid search. First, a cheaper algorithm (i.e., Term-based) fetches a lot of relevant docs. Then, more precise algo can find nearest neighbours. Example Reciprocal Rank Fusion (RRF). It calculates aggregation of score by each retriever. Final ranking is,

$$S(D) = \sum_{i=0}^{n} \dfrac{1}{k + r_i(D)}$$, 

where for $$D$$ document and $$i$$-th retriever the rank is $$r_i$$. r=1 if document is 1st retrieved, 2 if it is second retrieved, etc.  

##### Retrieval Optimization

Four tactics to use to optimize chance of relevant docs being fetched: 1) chunking, 2) reranking, 3) query rewriting, and 4) contextual retrieval.

###### Chunking

How to divide docs.

**Simplest**. Divide equally based on a unit (chars, words, paragraphs, sentences). Recursive splitting (increasingly small units) can help prevent arbitrary split. 

**Overlapping** To make sure important boundary info is present. 

**Based on Tokenizer**.

Chunk size matters. Smaller chunk means more docs can be fitted in the context. You have to find optimal chunk size experimentally. 

###### ReRanking

Initial fetch can be ranked in multiple ways.

###### Query Rewriting

Reformulate the query.

###### Contextual Retrieval

Add contextual information with each retrieval.

1. Add metadata (tags, keywords, dates). Automatically extracted entities can also be included.
2. For docs divided into multiple chunks, add doc-level context for each chunk. [Anthropic](https://www.anthropic.com/engineering/contextual-retrieval) does this by generating it via a prompt. 

##### RAG Beyond Text

**Multimodal RAG**. If images have metadata, that can be used. Otherwise, CLIP-like model can be used for embedding and retrieval. 

**Tabular Data RAG**. Tabular data needs different solution as you may need a SQL query to get the relevant data, so a model needs to generate an SQL query. Then, you also need to add schema as a context which may or may not fit in the context window.

#### Agents

##### Tools

Tools can increase capabilities of agents but more tools also result in challenges.
**Knowledge Augmentation**. Tools to add more information. RAG. Tools to augment organizational info. Web browsing. 

**Capability Extension**. To alleviate limitations of LLMs. Calculator. Calendar. Timezone convertor. Unit convertor. Code interpreters. Image generation. 

Tools can significantly improve performance as shown by [Chameleon Paper](https://arxiv.org/abs/2304.09842).

##### Planning




#### Memory

### Chapter 7 -- Finetuning {#aie-ch7}

Finetuning can improve a model's domain specific capabilities, strengthen safety, improve instruction following capabilities (esp. specific output format and styles). However, it is more expensive, higher memory footprint.

#### Finetuning Overview

Foundational models ideally may have all the capabilities but finetuning makes it easier for the users to unlock certain capabilities that are not possible with just prompting. Finetuning data refines model to align with human usage and preference.

Finetuning is part of training. Hence, before finetuning on expensive annotated data, it is possible to finetune model on unsupervised task-related data. For example, before finetuning a model on legal question-answer data, maybe train it on legal documents in an unsupervised manner.

Finetuning can be done via.

- During finetuning, model is trained on (input, output) pairs, where input could be open ended (e.g. book summary) or close-ended (e.g., class label).
- Or, model can be finetuned to maximize human preference with (instruction, winning response, losing response).
- Finetune to extend context-length. For instance [Code Llama](https://arxiv.org/abs/2308.12950) increased context

#### When to Finetune

Finetuning should be done after extensive experimentation with prompting, although both can be used together at the end.

##### Reasons to Finetune

- The main reason: improve quality for general and task-specific capabilities. A model that works on general tasks may not perform well on a certain task. For instance, a model trained for SQL may not work for a specific dialect of SQL or special use case.
- It is also possible to reduce bias by finetuning.
- Finetuning smaller models for a specific task. For instance, distilling a larger model into a smaller model. A smaller model finetuned on a task may outperform larger model.

##### Reasons not to Finetune

- Many tasks can be achieved with careful prompting and context building
- Finetuning for a specific task may reduce model's performance on other tasks
- Project at the start should not be focused on finetuning
- Finetuning also requires knowledge of training, deployment. OTOH, API-based usage with prompting may not require all this.
- Number of input tokens can be minimized with finetuning as more examples can be crammed in finetuning. However, this may not be as useful after prompt caching.

##### Finetuning and RAG

The decision between finetuning and RAG is based on whether model's failure is based on failure of behaviour or information. The paper [Finetuning or Retrieval](https://arxiv.org/pdf/2312.05934) discusses this.

Behavioural issues (e.g., failure to bring relevant information, failure to follow expected output format) can be corrected with finetuning. Moreover, semantic parsing may also require finetuning. Most models perform well on famous less complex syntaxes (e.g., JSON, YAML) and may fail for less common syntax.

> Finetuning for form and RAG for facts.

If model has both behavioural and information issues, start with RAG and then go for finetuning.

###### Workflow to Adapt a Model for a Task

<img src="/deepCuriosity/img/ai_engineering/ch7-workflow.png">

1. First define your evaluation criteria, and design evaluation criteria (follow chapter 4). 
2. Try to make model with Prompt Engineering (use Chapter 5), version your prompts
3. Add more examples to the prompts (1-50 examples based on task)
4. If model often fails because of missing information, connect it to data sources that can supply relevant information with RAG (Chapter 6). Start with basic retrieval methods (term-based) and then go for more complex ones. 
5. Depending on the failure, explore following options
   1. if failure is information related: go for advance RAG with more data
   2. If failure is behavioural (e.g., irrelevant, malformatted, unsafe responses), finetune. 
6. Combine RAG and finetuning for performance boost. 

#### Memory Bottlenecks

Memory is major bottleneck for inference and finetuning and most efficient finetuning methods focus on reducing memory. Major contributors are 1) num of params, 2) num of trainable params 3) numerical representation.

- PEFT (parameter-efficient finetuning) often aims to reduce number of trainable params as it reduces memory required
- Quantization -- convert a model from a format with more bits to fewer bits. E.g., 13B with 4 byte is 52GB and with 2 Byte it is 26GB.
- Inference is done with as small number of bits as possible (16, 8 and 4 bits)
- Finetuning is more sensitive to numerical precision and often done with fixed precision

##### Backpropagation and Trainable Parameters

During inference, only forward pass is performed, which only requires parameters. During backpropagation, weights are adjusted which require the memory to hold params, their gradients and optimizer state, which increase memory usage.

##### Memory Math

###### Inference Memory Math

Let's assume $N$ being the number of parameters and $M$ memory needed to hold one parameter (e.g., 8, 16, 32, 64 bits). Then total memory would be $N\times M$. However, activation values need to be stored, which could be considered as 20% of the weights. Hence, the overall memory required for inference is $$1.2 \times N\times M$$. For example, a 13B model with 16bit precision may require 31.2GB. 

[Transformer Inference Arithmetic](https://kipp.ly/transformer-inference-arithmetic/) explains it in detail.

###### Training Memory Math

For training, you need

Training memory = (weight + activations + gradients + optimizer state) * numerical representation

Activation overhead may be minuscule compared with weights. Hence, approximately we need $$size \times 3 \times numerical_rep$$.

**Example 1**
Memory need for weight, gradient, and optimizer state:
1. Full finetuning a 13B model: 13B×3×2 = 78GB
2. PEFT finetuning a 13B model with 1B trainable params: 1B×3×2 = 6GB

A more detailed analysis is by this [Transformer Math 101](https://blog.eleuther.ai/transformer-math/).

A way to reduce memory required for activation is not to store them, called gradient checkpointing. It increases training time.

**Example 2**:

Fully training a 7B model with Adam optimizer
   1. with 16 bit quantization, 7x2 = 14 GB
   2. Adam optimizer, gradients, 7x3x2 = 42 GB
   3. Total = 56 GB

##### Numerical Representation

Floating point (FP) in NNs follow IEEE's floating point arithmetic standard. FP32 (single precision), FP64 double precision and FP16 half precision.

FP16, 32 are most commonly used in NNs. BF16 (by Google for TPUs) and TF32 (by NVIDIA) are also used. Integer formats are INT4 and INT8. 

Each float has 1 bit for sign and rest are divided for range and precision. Range bits means what range can be represented and precision means how precisely can a number be represented.

<img src="/deepCuriosity/img/ai_engineering/ch7-numerical.png">

Formats with higher bits have high precision. It is possible to go from high to low precision, but it may add errors.

##### Quantization

Reducing number of bits to represent model's weight is cheap and extremely effective way of reducing memory footprint that generalizes across tasks and architecture. In ML, low precision means anything lower than 32 bits. Mostly weights are quantized and quantization can happen during training as well as post training, but post training (PTQ) is more common. 

###### Inference Quantization

Most models are served in 16 or lower precision or even mixed precision (reduced precision where possible, while keeping original bits for others). 8 bit and under is trickier but possible to do 8-4 bit quantization. ML frameworks offer a few line PTQ options. 

Reduced precision improves training speed, reduces latency, etc but may cause some degradation in performance.

Two famous works on inference quantization by Tim Dettmers: [LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale](https://arxiv.org/abs/2208.07339) and [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314).

###### Training-time quantization

Training time quantization is possible and reduces computation requirements, often done in mixed precision where weights are kept in full precision and gradients and activations are in low precision. Automatic mixed precision in ML frameworks can do it automatically. Finetuning is often done in quantized (16 bit) version.

#### Fine-tuning Techniques

Memory efficient finetuning since fine tuning is costly business in terms of memory, e.g., A 7B model may take up to 56GB with 16bit full finetuning.

There are several methods to reduce memory footprint: quantization, PEFT, [CPU offloading](https://dl.acm.org/doi/10.1145/3394486.3406703).

##### Parameter Efficient Finetuning

[PEFT](https://arxiv.org/abs/1902.00751) aims to reduce memory requirements by orders of magnitude, often by adding adapters during finetuning and then merging them after training. PEFT is often parameter and sample efficient as it may require a few thousand examples for significant performance compared with 10-100 thousand examples for full finetuning.

There are two types of PEFT: adapter based methods (e.g., LoRA) that introduce adapters in the parameters, and soft prompt-based methods that train prompts (e.g., prefix tuning or prompt tuning). 

**LoRA**

[LoRA](https://arxiv.org/abs/2106.09685), unlike PEFT, does not add inference latency as adapters are merged to original weights after training. LoRA is applied to individual weight matrices. 

LoRA works as follows. Given a weight matrix $$W$$ with dimension $$n\times m$$, 

1. Select an intermediate dimension $$r$$, choose two matrices $$W_A$$ of dim $$n \times r$$ and $$W_B$$ of dim $$r \times m$$. The product of these two is $$W_{AB}$$ of dim $$n\times m$$. Where, $$r$$ is rank of LoRA. 

2. During training, use $$W^{'}=W+\dfrac{\alpha}{r} W_{AB}$$, where $$\alpha$$ is a hyperparameter to determine contribution of $$W_{AB}$$ in weights.

3. During training, only update $$W_A$$ and $$W_B$$.
4. During inference merge and use $$W^{'}$$.

LoRA is most commonly applied to weight matrices of attention (query, key, value, and projection matrices). LoRA could be applied to specific attention layers and specific parts (e.g., only query matrix) based on the training budget. The LoRA rank $$r$$ also depends on the computation budget and an $$r$$ of between 4 and 64 is sufficient. The ratio a/r depends on use cases but larger r could mean smaller alpha and vice versa.

LoRA allows you to efficiently serve multiple specialized models without need to store large amounts of weights.

Popular frameworks are:  Hugging Face’s PEFT, Axolotl, unsloth, and LitGPT.

**QLoRA** [Paper](https://arxiv.org/abs/2305.14314)

While LoRA significantly reduces number of parameters to train, weights still need to be loaded in memory, which contribute significantly to overall memory usage. To reduce memory required for loading weights, QLoRA stores weights in 4bit quantization and converts to BF16 when computing forward and backward. Moreover, QLoRA also uses paged optimizers to automatically transfer data between CPU and GPU when GPU does not have enough space. QLoRA reduces memory but increases computation since it needs to convert NF4 quantized weights back to BF16. 

With QLoRA, it is possible to finetune a 65B model on 48GB GPU with competitive performance. 

##### Model Merging / MultiTask Finetuning

Possible to create new custom models by adding multiple models. You can finetune two models in parallel on two different tasks, and merge them for better performance. This is important since models tend to forget previous things when trained on new data. It also offers efficient way of serving functionality of multiple models and in federated learning where access to multiple private datasets is not possible.

<img src="/deepCuriosity/img/ai_engineering/ch7-merge_vs_ensemble.png">

Merging is different from ensembling and can be done in multiple ways, such as layer adding, layer stacking and layer concatenation.

An interesting technique in model merging is [Task Arithmetic](https://arxiv.org/abs/2212.04089). 

##### Finetuning Tactics

Finetuning is easy, acquiring data, maintaining models, observing them, serving them etc. are hard. 

Before doing following steps, it is important to first do other steps from the previous chapter

**Select a base model**.
Start with most powerful model you can afford, if this model struggles, weaker models may not be helpful. If stronger model is good, explore weaker models as well.

The process, as mentioned by OpenAI docs, is as follows.

   1. First finetune with smallest model to make sure everything is working
   2. Then, finetune a middle model, if loss is not going down with more data, something is wrong
   3. Finetune best model to see how much the performance can be pushed
   4. After good results, map price/performance frontier and select best model

Another possible way is to do data distillation

   1. start with small data and larger model. Finetune best model possible. 
   2. Use best model to generate more data
   3. Train a weaker model on larger data

**Select fine tuning method**.
Full finetuning may result in higher performance but it also requires larger data to perform well. LoRA is efficient to train and serve. Hence, type of finetuning depends on data and how to serve the model.

**Finetuning Framework**.

1. Easier way is to use an API to finetune. However this limits kind of models you can finetune and what sort of finetuning you can do. 
2. Another way is to use great frameworks: LLaMA-Factory, unsloth, PEFT, Axolotl, and LitGPT
3. Many models provide sample code on GitHub for full finetuning.
4. Your own finetuning may also require distributed training framework such as DeepSpeed or PyTorchDistributed.

**Find optimal Hyperparameters**.
Important hyperparameters are learning rate, batch size, number of epochs and prompt loss function. 

- Learning Rate. 
  - Experiment between 1e-7 and 1e-3. 
  - Common practice is to take learning rate at the end of pretraining and multiply it between 0.1 and 1
  - Loss curve is important. Fluctuating loss curve means too high and stable with longer time to converge means too low. 
  - Schedulers could be used for varying learning rates during training. 
- Batch size. Determines how many samples a model sees on each step.
  - Too small batch sizes (<8) make learning unstable, larger batch size means better, reliable feedback signal
  - If memory is limited, gradient accumulation can be used to accumulate gradients across multiple epochs to have the same effect as larger batch size
- Number of epochs. 
  - Smaller datasets may need more epochs compared with larger ones. E.g., million-sample dataset may require 1-2 epochs but 1000s sample dataset may require 2-4 epochs.
  - Difference between training and validation loss helps determine it. A large difference (high validation loss) means you may require more epochs. If validation loss is increasing while training loss is decreasing, model is overfitting. 
- Prompt Loss Weight. During finetuning, model should mainly learn from the response as prompts are user given. Hence, need to give loss weight for prompt vs response. Usually, it is set at 10% for prompt and 90% for response. 

### Chapter 8 -- Data Engineering {#aie-ch8}

#### Data Curation

Data curation is important as it is difference between model producing right, safe outputs and poor, bias-ridden and hallucinated outputs. Data format depends on the kind of training (e.g., pre-training -> sequences of data, fine tuning -> (instruction , response), RLHF -> (instruction, winning response, losing response)).

The main idea is that training data should exhibit behaviour you want your model to learn. Annotations are challenging for more complex behaviours. A few examples: 

**Chain of Thought Behaviour**. Training data should have step-by-step responses to teach model CoT but more challenging to produce such data. [CoT Improves performance](https://www.jmlr.org/papers/v25/23-0870.html).

**Tool Use**. Showing examples so that model can decide when to use a tool, which requires such examples with actions need to be taken, special format responses, etc. [Llama 3](https://arxiv.org/abs/2407.21783) team built a message protocol for this purpose. 

Data curation is both learning new behaviours and deleting old, harmful behaviours. In general, data curation is about three main criteria: quality, coverage and quantity. 

##### Data Quality

Data is high quality iff

1. Relevant
2. Aligned with the task requirements, e.g., factual consistency, creativity etc
3. Consistent across examples and annotations
4. Correctly formatted. Redundant formatting can cause issues.
5. Sufficiently unique.
6. Compliant.

[10K carefully crafted instructions are superior to 100,000s noisy instructions](https://arxiv.org/abs/2403.04652)

##### Data Coverage

Should cover data distribution of problem application is trying to solve. For instance, LLaMA3's performance gains are primarily driven by improvement in quality and diversity.

##### Quantity

Other than quality and diversity, 3 other factors influence how much data you need.

1. Fine-tuning methods. Full fine-tuning requires order of magnitude more data (1000-1M) while PEFT (LoRA) requires 100-1000s  (inst, response) pairs.
2. Task Complexity.
3. Base Model performance. Larger models if you have fewer examples (100s). Full finetuning on 1000s of examples could result in different sized models performing similarly.

<img src="/deepCuriosity/img/ai_engineering/ch8-model_size_vs_data_size.png">

Overall, if smaller sized data, focus on PEFT with larger, advanced models, if larger data, full fine-tuning use smaller models. Start by small well-crafted dataset to see if fine-tuning improves. If improvement --> larger data may help, otherwise bigger data would rarely help. Other silent factors (e.g., hyperparams) may also hinder improvements hence, do due diligence. In general, finetuning on 50-100 examples should lead to performance improvements.

Start with low quality, less relevant before going to high quality data.
1. self-supervised -> Supervised data. For legal GPT, start by training on legal docs then legal question, answer pairs
2. less relevant -> relevant data. for product sentiments, start by Twitter sentiment and then go to relevant product data. 
3. Synthetic  -> real. Start with synthetic. 

Experiments with subset of data to see how much more data you need. Train on [20, 30, 50, 75, 100]% and plot to see saturation or steep slope indicating possible future improvements.

Diversity also matters, which could be reflected in task type, topic diversity, and expected output formats.

##### Data Acquisition and Annotations

Most important is data from your own application. It is better to create your own flywheel of data. Otherwise, many public datasets are available and there are many online marketplaces. Better to mix-and-match. The process of creating dataset would look like following.

1. Find available dataset with desirable characteristics. 10,000 examples
2. Remove low quality instructions. 9,000 examples
3. Set low quality responses aside. 6000 vs 3000.
4. Manually write responses for 3,000 high quality instructions.
5. If topic X does not have sufficient examples, create a set of 100 instruction templates, use an AI model to synthesize 2000 instructions using these templates.
6. Manually annotate these 2000 instructions.

##### Public Dataset Resources

1. HuggingFace and Kaggle
2. Google data search
3. Govt provided open datasets, e.g., Data.gov, data.gov.in
4. ICPSR has social research data
5. UC Irvine ML Repo. OpenML
6. Open Data Network
7. Cloud Providers, AWS Open Data
8. ML frameworks, e.g., TensorFlow datasets
9. Evaluation harness tools, e.g., EleutherAI
10. Stanford large network dataset collection for graph data

#### Data Augmentation and Synthesis

Industry's long standing dream is to produce data programmatically. Two ways. Synthesis and augmentation.

In software engineering, there are some libraries, such as [Faker](https://faker.readthedocs.io/en/master/) or [Chance](https://chancejs.com/), that let you get data in certain narrow formats.

Three methods for synthesis. Rule-based, simulation, and AI-model based. 

AI synthesis could be quite powerful. For instance, AI paraphrasing and translation abilities to augment data. [Yu et al](https://arxiv.org/abs/2309.12284) took 15000 examples from MATH and GSM-8K, created a new dataset MetaMath and showed model outperformed on related benchmarks. Similarly, can get data for low-resource languages, with verifying with backtranslating and checking fidelity with original text. Code can also be translated to wide variety of languages and automatically verified.

For instruction data synthesis, 1) start with list of keywords/topics/instruction types, 2) generate certain number of instructions with templates, and generate certain number of templates, 3) generate one or more responses for each instruction. 

LLMs hallucinate when generating larger text, and humans find it difficult. A more clever approach is to start with existing long content and ask LLM to produce instruction for the content.

The Llama 3 paper is a good read to understand data synthesis.

##### Data Verification

There are two ways to verify synthetic data: 1) functional verification and 2) LLM-as-a-judge.

Synthesizing data with LLMs may suffer from issues: model collapse (a mix of synthetic and real data may alleviate this issue), [mimicking issue](https://arxiv.org/abs/2305.15717)

#### Data Processing

A few tips: 1) take any order, 2) trial run scripts on subset 3) avoid changing inplace, make a copy.

##### Inspect Data

After getting data: inspect data to get a sense of quality.  

Be creative. Some suggestions.

- Get data's info and stats.
- Where is it coming from.
- Who else has used it, how is it processed.
- Plot the distribution of tokens (input lengths, response lengths,).
- Distribution of topics, languages.
- Relevancy of topics to task
- Use different stats of data, e.g., distribution of (verb, direct object, noun) pairs and response lengths by [paper](https://arxiv.org/pdf/2304.03277) to compare GPT4 and GPT3. <img src="/deepCuriosity/img/ai_engineering/ch8-stats1.png"> <img src="/deepCuriosity/img/ai_engineering/ch8-stats2.png"> 
- plot distribution by data source, time, annotator. Look for outliers (response length, score etc). Are scores following normal distribution

> Manual inspection of data is most essential aspect of understanding data. Stare at the data for a few minutes. Annotate some examples yourself. See how unique, consistent and trustworthy are the annotations. 


##### Deduplicate Data

Duplicate examples can cause issues (consistency etc). Deduplication is an important aspect. There are many ways to perform it such as pairwise comparison, hashing, dimensionality reduction, 

##### Clean and Filter Data

- Remove extraneous formatting (e.g., HTML tags)
- Make it compliant with internal and external policies (e.g., remove PII, sensitive data, copyrighted data)
- Remove low quality data
- Stare at the data to find heuristics to clean it
- If more data than you can afford to use, then do importance sampling. This [Paper](https://arxiv.org/abs/2206.14486) introduced data pruning.

##### Format Data

Convert it into a format that aligns well with your data format. 

### Chapter 9 -- Inference Optimization {#aie-ch9}

Inference optimization could be considered at three levels.

 1. Model: Reducing size, changing architecture of the model.
 2. Hardware: getting more powerful GPUs/ hardware
 3. Service: optimize model for a specific hardware and optimizing based on usage patterns.

#### Understanding Inference Optimization First

Inference focuses on forward pass compared with training which has both forward and backward pass. An inference server is usually tasked with returning response to application requests, which has access to model and resources.

There are two major bottlenecks in inference: 1) **Compute bound**, tasks that are constrained by compute and 2) **Memory (Bandwidth) bound**, tasks that are constrained by data transfer rates (CPU, GPU bandwidth).
An operation can be classified either compute-bound or memory bound based on arithmetic intensity, which is arithmetic operations per byte memory accessed.
NSIGHT is one tool that can be used for profiling and getting [Roofline charts](https://dl.acm.org/doi/pdf/10.1145/1498765.1498785). There are different solutions to both types of constraints. For compute bound tasks, they can be spread across GPUs and if memory-bound, get better bandwidth chips.

LLMs have two phases for inference: 1) Prefill --- parallel processing of input tokens and it's compute-bound 2) Decode -- Generation of output tokens, one token at a time, autoregressive manner. It is memory-bound.  ![](/deepCuriosity/img/ai_engineering/llm_prefill_decode.png)

Both phases have different profiles and could be decoupled. Factors that affect the prefilling and decoding computing are context length, operation length, and request batch strategies. 

Different model providers provide different ways of API. 1) Online API -- Optimize for latency, processed as soon as it comes 2) Batch API -- optimize for cost, can be batched, use cheaper hardware, but takes more time. Example cases are synthetic data generation, 3) Streaming Mode -- return tokens as they are generated, reduces time to first token. 

##### Inference Performance Metrics

Generally speaking, users care about latency and devs care about utilization and cost. There are several ways to measure metrics for these purposes.

###### Latency -- TPOT and TTFT

Latency is time between user query and complete response. Time To First Token (TTFT) is how quickly first token is generated and depends on prefill phase. Time Per Output Token (TPOT) is how fast each token produced after first token. For chatbot like applications, it should be based on how fast humans can read, which is 120ms/word or 6-8 words per second. TPOT is also known as inter token latency (ITL) or time between tokens. ![](/deepCuriosity/img/ai_engineering/metrics.png)

Total latency could be calculated as $TTFT + (TPOT x num_of_tokens)$. Moreover, latency is distributed and average latency could be misleading. For this reason, it is better to use percentile for latency, such as p50 (latency for half of the words), p90, p95, p99. 

For CoT and agentic use, raw latency is not a good use and model first generates a chunk of text of internal use. A better way to calculate latency in this case is Time to Publish. 

###### Throughput and Goodput

Throughput is number of output tokens per second across users and requests. Different for input processing as it is different for LLMs. In LLM context, throughput means throughput for output. Two metrics that could be used are tokens per second (TPS) or tokens per second per user (more useful for scaling). Latency and throughput are at odds, for instance, batching increases throughput but decreases latency. 

Another way to calculate throughput is number of requests fulfilled per time (second or minute) or RPS. This is useful for checking concurrent request processing. 

Throughput improvements also reduce cost. Total cost is prefilling + decoding. **Example**: 

Decoding: $2/H compute, 100 token/s, --> $5.55 per 1M Tokens, Prefilling: 

Goodput is alternative to throughput because only focusing on throughput and cost could result in bad user experience (delayed response). goodput measures number of requests per second that satisfies software level objective (SLO). 

###### Utilization -- MFU and MBU

Utilization is how efficiently a resource is being used. It is quantification of proportion of resource being actively used compared to its availability. One famous metric for this is `nvidia-smi`. However, it is misleading and not quite useful because it calculates amount of time GPU is processing tasks in a specific period (e.g. last second). So, even if a GPU is being used at 1% capacity but it is active for an hour, its utilization will be 100%. Alternative tools may be used such as [gpustat](https://github.com/wookayin/gpustat).

There are two main metrics for utilization. 1) **Model FLOP/s Utilization (MFU)** -- which is ratio of observed throughput (tokens per second) vs. theoretical maximum throughput at peak FLOP/s. 2) **Model Bandwidth Utilization (MBU)** -- % of achievable memory bandwidth. MBU is calculated as ratio of memory bandwidth being used by LLM divided by theoretical bandwidth: $$\dfrac{parameter count \times bytes per parameter \times tokens/s}{theoretical bandwidth}$$. It is easy to calculate, for instance for a 7B model with FP16 and 100 tokens per second:

$$7B \times 2 \times 100 = 700 GB/s/$$.

MFU for training is usually higher as workload is more predictable. For training, MFU of >50% is good. While these metrics are useful, keep in mind that the ultimate goal is faster and cheaper job done.

##### AI Accelerators

An accelerator is a chip that is designed to accelerate a specific type of load, e.g., GPUs are AI accelerators, designed for parallel processing. CPUs have a few cores (<=64), excel at high single threaded performance. GPUs, OTOH, have thousands of small, less powerful cores and good for tasks that have many independent components, such as multiplication which [accounts for major part of AI](https://arxiv.org/abs/2007.00072).

Training and Inference have different compute needs, and [most of ml system is inference](https://www.sciencedirect.com/science/article/pii/S2210537923000124). Training requires more memory, focuses on throughput compared with inference focusing on latency. Inference chips focus on low-precision and faster memory access rather than larger memory capacity. Examples of chips for inference: Apple Neural Engine, AWS Inferentia, Meta's MTIA, Google's Edge TPU and NVIDIA's Jetson Xavier.

Chips are often optimized for different primitives: scalar, vector, matrix and tensor. <img src="/deepCuriosity/img/ai_engineering/ch9-comp_primitive.png">

Chips often have different specs based on different requirements but four metrics are always useful: 1) compute capability 2) memory bandwidth 3) memory size, and 4) power consumption. 

**Compute Capabilities**: Measured in number of FLOP (floating point operations) in given time, aka FLOP/sec or FLOPs. Reported number is often peak number of floating point operations and utilization is ratio between actual being used and theoretical. Number of operations a chip can perform in second also depend on precision (16 vs 32 bit).

**Memory Bandwidth and Size**: GPUs have parallel cores which means there is frequent data movement, hence data speed is important. AI models have large weight matrices, which also means frequent data transfer to keep cores efficiently occupied. Hence, GPU memory needs to have higher bandwidth and lower latency compared with CPU, which is why it's more expensive. CPU RAM is DDRAM with 2D structure while GPU HBM (high bandwidth memory) with 3D structure. In general, GPU interacts with three types of memory.

1. CPU DRAM: Slowest but largest. Speed 25-50 GB/s, size 16GB to 1TB.
2. GPU HBM: Faster than CPU RAM. Speed 256 - 1500 GB/s, size 24  80 GB.
3. GPU on Chip SRAM. Integrated in the GPU. To access frequently accessed data and instruction. L1, L2 (, L3) caches. Speed > 10TB/s, size 40MB.

Generally, TensorFlow and PyTorch do not allow direct access to memory and require CUDA-level programming (CUDA, Triton, ROCm).

**Power Consumption**: GPUs are power hungry and generate heat. Usually measured in max power draw (MPD) or TDP (thermal design power).

> Selection of AI Accelerator: Main question, whether your workload is memory bound or compute bound. FLOP/s, memory size and memory bandwidth are three main metrics.

#### Inference Optimization

Inference optimization can be performed at three levels: model, hardware, service. 

##### Model Optimization

Three aspects of foundational models make them expensive: 1) model size 2) auto-regressive (sequential) decoding 3) attention mechanism.

###### Model Compression

Pruning is one option. It is finding a subnetwork within original model that captures most of the model's behaviour. There are encouraging results but it is less used in practice. **Weight-only Quantization** is most useful as it works out-of-the-box and works extremely well. For instance, going from 32 to 16 reduces model's footprint to half. Distillation is also useful.

###### Autoregressive Bottleneck

Models usually operate at 1 token per second, for each step, entire model's parameters shift from GPU's memory to compute units. It takes more time (100ms per token means 100 tokens 10s) and expensive (sometimes 100 input token = 1 output token). Hence, small improvement here can have a higher impact on user experience and latency. 

**Speculative Decoding**. A smaller model produces draft that is verified by larger model. Here is the process. 

1. Smaller model produces $k$ draft tokens: $$x_{t+1}, x_{t+2}, ..., x_{t+k}$$
2. Target (Big) model verifies $k$ tokens. Efficient to verify.
3. Target model accepts largest subsequence it verifies, $j$ tokens: $x_{t+1}, ..., x_{t+j}$.
4. Target model generates one extra token $t+j+1$.
5. Process goes back to step 1, with smaller model generating $k$ tokens.
   
<img src="/deepCuriosity/img/ai_engineering/ch9-speculative_decoding.png">

If all draft is rejected, target model will produce entire sequence, which may lead to higher latency.

**Inference with Reference**. Sometimes, it is useful to just copy an entire chunk from the input. For example, if a model needs to cite a certain quote. The main challenge is to design an algorithm for efficient referencing.

**Parallel Decoding**. Main Idea is to break the sequential dependency and produce multiple future tokens. These tokens can be produced by same decoder ([paper](https://arxiv.org/abs/2402.02057)) or by adding multiple heads that can predict multiple tokens at specific positions ([Medusa](https://arxiv.org/abs/2401.10774)). It starts by generating $$k$$ future tokens and then verifying it, and if verification fails, regenerating. However, it is more challenging to implement. 

###### Attention Mechanism Optimization

During inference, generating next token requires all previous token keys and values. In order to avoid repetitive computation, KV cache stores these values (not required during training as all future tokens are known in advance). The KV cache is useful as recomputation grows quadratically while KV cache grows linearly. 

A challenge is size of KV cache as context etc increases, which restricts application based on hardware. The KV cache size can be calculated with following equation. 

$$ KV Cache Size = 2 \times B \times S \times L \times H \times M$$, 

where B is Batch Size, S is sequence length, L is number of transformer layers, H is model dimension, M is memory needed for cache's numerical representation (e.g., FP16 vs FP32). 

**Example of Cache Size**. LLaMA2 13B, 40 Layers, 5120 model dimension, BS=32, Sequence Length =2040, 2 Bytes per value means it requires KV cache size of 54GB without optimization. 

There are three major methods to make it efficient: Redesign attention mechanism, Optimize KV cache, Writing kernel for attention computation.

###### Redesign Attention

Redesign can only be applied during training or fine-tuning. One option is local windowed attention which only attends to fixed size windowed tokens instead of all tokens. [Cross-layer attention](https://arxiv.org/abs/2405.12981) and [multi query attention](https://arxiv.org/abs/1911.0215) share KV across layers. Grouped-query attention groups certain attention blocks and share KV values. Character.AI used these three methods (multi-query, interleaving local attention and global attention), which helped reduce KV cache by 20x.

###### Optimize KV Cache

Several methods that utilize different optimization methods to reduce size of cache. For instance, vLLM's paged attention, KV cache quantization, adaptive cache compression and selective KV cache. 

###### Writing Kernel for Attention Computation 

Write new kernel code (lower GPU-level code) to compute attention calculations more efficiently. It requires deep understanding of underlying hardware, specific to single (or family) of hardware and usually kept as business secret. [FlashAttention](https://github.com/Dao-AILab/flash-attention) is a famous example. These codes are first converted into language compatible with the hardware. 

##### Inference Service Optimization

It's about resource management given dynamic workload (inference requests from different users with diff models.) and fixed amount of resources (memory and compute). No model modifications.

###### Batching

Inference from multiple users batched together. Three ways: static, dynamic and continuous batch. 

**Static Batching**. Wait until batch is full

**Dynamic Batching**. Wait till a specific time and go with whatever you have. 

**Continuous Batching**. Return response when any input of the batch is completed and fill it with new input. [Paper](https://www.usenix.org/conference/osdi22/presentation/yu).

###### Decoupling Prefilling and Decoding

Both phases of LLM have different profiles (e.g., compute bound vs memory bound), hence better to decouple them, even different machines.

###### Prompt Caching

Cache system prompt or any part of prompt that is overlapping or repetitive. It requires significant engineering effort to implement. Available in many model APIs. 

###### Parallelism

1. Replicate Parallelism. Models replicated across machines.
2. Model Parallelism. Divide models and put them in diff machines
3. Intra-operator parallelism. Divide operation across machines. Communication overhead could be an issue.
4. Pipeline Parallelism. Divide model into multiple stages and scatter them across machines.
