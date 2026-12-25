+++
title = "Hardwired Pause"
date = 2026-12-24
+++

## Introduction

A major concern with maintaining a multi-year international pause on AI development is the compute overhang—if the production of high-end GPUs continues during the pause, eventually a country could decide that it has amassed enough compute to justify breaking the treaty and doing an enormous training run to secure a decisive advantage.

One possible solution is to simply prohibit the production of the powerful GPUs that are currently essential to frontier AI training. This is the position taken in the working paper *The Feasibility of a Hardwired Pause of Frontier AI Training*, which proposes that general *training-capable* GPUs be replaced with specialized *inference-only* chips, thereby quashing global training capacity without eliminating the ability to run approved LLMs. The continued allowance of inference avoids completely upending the increasingly AI-integrated economy.

We find the overall thesis of the *Hardwired Pause* proposal compelling, but given the stakes at hand, we believe that more evidence is needed to establish sufficiently robust quantitative guarantees on the feasibility of inference-only chips. In particular, we identify two broad questions that we think warrant further discussion:

1. How do we actually prove that hardware designed exclusively for inference cannot be repurposed for large-scale training by a sufficiently capable adversary?
2. Can such chips be verified, manufactured and deployed quickly enough to outpace algorithmic improvements?

The first concerns whether the technological basis for such a hardwired pause is actually robust against an adversarial nation-state-level actor deciding to restart the AI race. If not, then this would fail to solve the problem of the compute overhang. The second addresses the analogous issue of the algorithmic overhang—if AI training algorithms continue to become increasingly compute-efficient, an insufficiently fast transition to inference-only chips could still result in a growth of effective training capacity. For example, generating RL rollouts is essentially an inference workload, so RL capabilities could increase when a cluster is built only for high-throughput token generation.

In this post we identify a number of open questions aimed at addressing these two concerns. We study some of the fundamental difficulties in giving unconditional bounds on the training capacity of a given inference-only chip architecture. We also develop a simple model of the tension between algorithmic improvements and inference-only buildout, and see that effective training capacity could quadruple within 5 years of a pause despite more than half of the original hardware being replaced.

## Inference-Only Models and Phases

The core technological assumption in *Hardwired Pause* is that there exist specialized inference-only chips which satisfy the following four assumptions:

1. They are capable of serving efficient inference for whitelisted models,
2. They have low capacity to carry out training,
3. They preserve the previous two properties even if completely controlled by an adversarial party with nation-state level capabilities,
4. They can be produced at scale for a whitelist of models which may be determined on short notice.

These chips are meant to be integrated into the broader economy as a replacement for general training-capable chips, in a process that occurs in four broad phases.

- **Phase 0:** This is the period before a formal international agreement has been ratified, but the groundwork for a hardwired pause is being laid.
- **Phase 1:** This occurs immediately after a pause has been agreed upon. A whitelist of approved models is standardized, a global census is carried out to account for the existing stock of training-capable chips, and the design and production of inference-only chips begins.
- **Phase 2:** Mass-production of inference-only chips is now possible, and they begin replacing training-capable chips throughout the economy.
- **Phase 3:** This is the stable portion of the treaty, during which inference-only chips serve most of the world’s inference demand.

During Phase 1 the pause will need to be sustained by other verification mechanisms, such as physical inspections, satellite data, zero-knowledge proof methods, etc. These do not address the issue of the compute overhang, and therefore it is in our interest to shorten the duration of Phase 1 as much as possible. One way to do so involves developing robust designs for inference-only chips in Phase 0.

In *Hardwired Pause* the authors discuss two broad categories of potential inference-only chips:

1. **Model-Specific Integrated Circuits (MSICs):** These chips have the weights of a specified model hardwired into their physical design, thus enabling efficient inference by bypassing the usual memory latency bottlenecks on reading weights. The two examples of MSICs covered in *Hardwired Pause* are the products of the company Taalas, recently acquired by AMD, and the hardwired-neuron language processing unit (HNLPU), introduced in [this preprint](https://arxiv.org/abs/2508.16151v2).
2. **Authenticated-Weight Inference Only Chips (AWICs):** These hardwire the model architecture and fix the in-memory weights via authentication against a hardwired cryptographic hash.

Some prototype MSICs (also referred to as HWICs) and AWICs can be found in a [GitHub repo](https://github.com/Berkeley-AI-Risk/inference-only) maintained by Wesley Holliday, one of the organizing authors of *Hardwired Pause*.

One of our main concerns is that these examples do not provide strong evidence for Assumptions 3 and 4 above, which are the biggest obstacles to near term implementation of a hardwired pause.

## Bounding the Training Capacity

How do you actually measure whether a chip is inference-only? The authors of *Hardwired Pause* propose the notion of the *residual training factor* of a chip, defined as the ratio of the following two quantities (normalized in terms of H100 equivalents so that they have the same units):

1. **Training FLOPs/Second:** The peak number of dynamic multiplication FLOPs/second, used to either run inference or compute loss gradients for generic, updating weights.
2. **Inference Tokens/Second:** The peak tokens/second the chip can serve, with a maximum taken over all the models that can run on the chip.

In a less technical fashion: if we replaced a datacenter full of training-capable chips with inference-only chips so that the amount of inference it can serve stays the same, the residual training factor measures how much less training can the datacenter run.

The issue is that it is not clear how to calculate a useful bound on the residual training factor under the assumption that a nation-state level actor has full possession of the chip. Looking at the examples of potential inference-only chips discussed above, we see:

1. The architectures of the Taalas chips are not public, and are likely trade secrets. Moreover, the second generation Taalas chips capable of running larger models have yet to be revealed.
2. The HNLPU design in the original arXiv preprint “leaves open adversarial channels for GEMM laundering.” This means that the party in possession of the chips could, in theory, dictate the inputs and read the outputs of dynamic (i.e. using values that are not hardwired) matrix multiplications, and repurpose them for training.
3. Some of the AWICs prototyped in the associated GitHub have [conditional bounds](https://github.com/Berkeley-AI-Risk/inference-only/blob/main/demos/simplestories-v2-5m/TRAINING-CAPACITY.md) on their residual training factors assuming that the operator controlling the chips can extract additional training operations via specific methods; however, the repo itself acknowledges that “[no demonstrated design has a certified residual training factor](https://github.com/Berkeley-AI-Risk/inference-only/blob/main/docs/EVIDENCE.md#4-how-much-training-could-an-owner-recover).”

Given this, we believe that the most urgent question to answer is:

**Problem 1: Compute strong, unconditional bounds on the residual training factor of an inference-only chip design, under full nation-state level access.**

Such a bound would give the rest of the proposal a firm theoretical ground to stand upon. The reason that providing such a bound is difficult is because we do not really know, in the worst case, how many dynamic matrix multiplication operations a motivated adversary can redirect towards training.

The authors of *Hardwired Pause* do give arguments ruling out certain pathways to extracting training from inference-only architectures. In Section 4.1, Footnote 40 they show that an inference-only chip which exposes “just the token interface” to the user has highly limited capacity for GEMM laundering; the residual training factor is also computed under other assumptions on how much training can be extracted in the [GitHub repo](https://github.com/Berkeley-AI-Risk/inference-only/blob/main/demos/simplestories-v2-5m/TRAINING-CAPACITY.md#what-changes-with-access). However, the contents of the GitHub do not exhaustively rule out the methods by which an adversary may attempt to repurpose operations for training, even if they only have software level access.

Moreover, they acknowledge that the issue of physical tampering remains unaddressed. One potential solution could be to place most compute outside the borders of countries most capable of successfully defecting. The authors of *Hardwired Pause* discuss the possibility of compute relocation as an intermediary assurance during the transition from training-capable chips (see Section 6.5.2), but keeping the inference-only chips located in other countries throughout the duration of the pause could remove most of the concern about covert training via physical tampering. Even the prospects of an overt breakthrough effort can be mitigated via locating compute in third-party countries—this is discussed in the “Mutually Assured Compute Destruction” section of AI 2040: Plan A.

**Problem 2: Flesh out a proposal which mitigates significant training extraction via physical tampering; this could include the aforementioned relocation proposals, in-person inspections, etc.**

Another issue is that serving larger models may require distributing computations across multiple chips; for example, the second generation Taalas chips have 20B parameters and are meant to be chained together. In the case of the HNLPU design, the inter-chip links are explicitly identified as being exploitable (Hardwired Pause, Footnote 47).

**Problem 3: Calculate strong bounds on the residual training factor on a large collection of chips, either by ruling out exploits of inter-chip communications or by bounding the additional training obtainable that way.**

Note that the associated GitHub has some [work in progress](https://github.com/Berkeley-AI-Risk/inference-only/blob/main/research/qwen3-32b-cards/README.md) on running Qwen3-32B across four chips with encrypted connections, but once again there are many [caveats](https://github.com/Berkeley-AI-Risk/inference-only/blob/main/research/qwen3-32b-cards/README.md#what-this-does-not-show).

## Timelines

Assuming we resolve the problems in the previous section and provide sufficiently low residual training factors for inference-only chips, we still have to address production time. More specifically, how long does it take to manufacture and deploy these chips quickly enough to sustain a hardwired pause? Under this proposal, existing GPUs would still continue to serve licensed inference while improvements in training algorithms would increase capabilities on the remaining compute. Thus, even if the number of GPUs stays fixed, better training algorithms could make that residual compute increasingly valuable to a country that is considering breaking the agreement.

In Section 6.5.2, the authors estimate that assuming annual training efficiency gains of 57% and no replacement, the US would go from having 20% of the compute it would need for an overt breakout to 53% in around 26 months. This is also how long the authors think it will take for some manufacturers to ship inference-only hardware at scale. Thus, we think it is worthwhile to discuss the details of what drives these timelines. We identify two uncertainties in the estimates presented in Section 4.4.

1. In Phase 1, how long does it take to manufacture and roll out inference-only silicon at scale for whitelisted models following their selection?
2. In Phase 2, how long does it take for inference-only hardware to displace training capable compute when accounting for production bottlenecks and specific structural features of approved architectures?

### Phase 1

Taalas claims that its existing hardware platform can fit a previously unseen model in silicon within two months ([Bajic, 2026](https://taalas.com/the-path-to-ubiquitous-ai/)). However, the time required to produce a functioning implementation could be much different than the time taken to produce an implementation that is fully verified and treaty compliant.

Consider the difficulties discussed in Problem 3. While Taalas’s initial implementation of Llama 3.1-8B was able to fit on a single die, they report that their simulation of DeepSeek-R1 involves approximately 30 dies ([EE Times](https://www.eetimes.com/taalas-specializes-to-extremes-for-extraordinary-token-speed/)). Therefore, it is possible that fitting a different model could necessitate changes to the system’s inter-chip communication and thus require more verification of its residual training capacity (see Problem 3 above).

An important question is to figure out how much of this verification process can be offloaded to Phase 0. We want to know whether manufacturers can establish guarantees that are platform-agnostic and independent of the particular model being implemented. The extent to which these guarantees generalize across models determines how much verification work must be repeated following the announcement of a whitelist.

**Problem 4: Measure how long it takes to go from model weights to producing an inference-only implementation of this model that is treaty compliant. Moreover, this must distinguish between work that can be completed during Phase 0 and work that depends on the final model whitelist during Phase 1.**

### Phase 2

In Section 4.4, the authors estimate that replacing 47 million H100-equivalents of training-capable compute would take approximately 16 months with the assumption that manufacturers can install 2.9 million inference-H100-equivalents of replacement capacity per month. This 2.9 million number comes from an estimate of accelerator shipments. However, in order to faithfully invoke this number, we need to know how much of the existing GPU capacity can be replaced by inference-only chips.

For dense models, counterintuitively, we see that increasing model size has two opposing effects on the rate at which MSICs can replace GPUs. On one hand, doubling the number of parameters requires twice as many MSIC dies to store the model’s weights. On the other hand, it also roughly doubles the computation required per token on a GPU. Assuming the larger MSIC system maintains the same inference throughput, it can thus replace twice as many GPUs using twice as many dies. These two effects roughly cancel out and leave the amount of GPU capacity displaced per wafer approximately independent of model size.

For MoEs, the computation looks different as the number of parameters stored is not the same as the number of parameters used to process tokens due to sparsity. An MSIC must hardwire all $N_{\text{total}}$ parameters whereas a GPU only needs to perform computations involving the $N_{\text{active}}$ parameters activated per token. As a result, under the same simplifying assumptions and with insufficient batching to keep most experts occupied, an MSIC could displace a factor of $N_{\text{total}}/N_{\text{active}}$ less GPU capacity per wafer than it would for a dense model. This factor is approximately 18 for DeepSeek-V3 (37B active out of 671B parameters) and 31 for Kimi K2 (32B active out of 1T parameters). Note: these figures should be understood as rough estimates under our simplified assumptions. Actual displacement rates will certainly depend on other factors like batching, hardware utilization and bandwidth.

**Problem 5: Measure how much GPU capacity a wafer of inference-only chips can replace for dense and sparse models to match the output quality, throughput and latency of a GPU.**

### How fast is fast?

To illustrate the point that effective training capacity does not immediately drop after Phase 1, we model the effective training capacity of the remaining training-capable compute under three different Phase 2 timelines (see Appendix A for details on equations). Following the assumptions in Sections 4.4 and 6.5 of Hardwired Pause, we assume a 26-month Phase 1 and annual training efficiency improvements of 57%. We further assume that training-capable accelerators are no longer produced upon agreement and that existing accelerators are replaced at a constant rate throughout Phase 2.

We calculate effective training capacity by multiplying the fraction of the original compute remaining in service by the cumulative improvement in training efficiency. For simplicity, we assume that displaced accelerators are permanently unavailable for training and that inference-only hardware has negligible residual training capacity.

Under a 60-month substitution scenario, we see that effective training capacity reaches approximately four times its initial level by the fifth year of the pause even if one replaces over half of the original compute. Note that these results are sensitive to our assumptions about algorithmic progress and hardware substitution. Regardless, they are a good metric to intuit how improvements in training algorithms could temporarily outpace the substitution of training-capable hardware, making reliable verification during the transitory period very important.

Given these assumptions, we find that replacement (Phase 2) must take less than approximately 26.6 months for effective training capacity to begin declining immediately upon the commencement of Phase 2 (Appendix A). For the authors’ estimated residual training compute of 47 million H100-equivalents, this corresponds to a replacement rate of approximately 1.77 million H100-equivalents per month, or 61% of their assumed replacement rate.

We emphasize that this threshold only describes the conditions under which effective training capacity begins to decline immediately upon entering Phase 2. A hardwired pause does not necessarily become unsustainable if one were to exceed this threshold.

[![Training capacity rises to 2.66× after 26 months. It then falls with a 16-month replacement, briefly rises with a 34-month replacement, or reaches 4.13× at five years with a 60-month replacement.](/images/hardwired-pause/training-capacity.png)](/images/hardwired-pause/training-capacity.png)

## Conclusion

In this post we’ve addressed two major ways in which a country could defect from a hardwired pause, either via extracting significant quantities of training operations from the inference-only hardware in their possession, or simply by using their training-capable GPUs during the transition to inference-only chips. Both issues are interdependent as stricter verification requirements could prolong the transition to inference-only hardware while accelerating deployment at the expense of verification could compromise long-term durability of the pause. Being able to effectively bound the amount of training done in these ways is essential to the adoption and subsequent durability of a hardwired pause, and we will elaborate on how we think this can be done by investigating the five proposed problems in later posts.

## Appendix A: Modelling Effective Training Capacity Against Different Phase 2 Timelines.

Here, we construct a simplified model to show how improvements in training efficiency affect the gradual displacement of training-capable accelerators. Following Sections 4.4 and 6.5 of Hardwired Pause, we assume a Phase 1 duration of 26 months and annual training efficiency improvements of 57%. We additionally make the following simplifying assumptions:

- Training-capable accelerators are no longer produced upon agreement.
- No training-capable accelerators are replaced during Phase 1.
- Training-capable compute is replaced at a constant rate throughout Phase 2.
- Displaced accelerators become permanently unavailable for training.
- Inference-only hardware has negligible residual training capacity (this is the most unrealistic assumption)

### A1. Computing effective training capacity

We define the fraction of training-capable compute remaining in service as follows

<div>
$$
R(t) = \begin{cases}
1 &amp; 0 \le t \le T_1 \\
1 - \dfrac{t-T_1}{T_2} &amp; T_1 &lt; t &lt; T_1+T_2 \\
0 &amp; t \ge T_1+T_2
\end{cases}
$$
</div>

where $T_1$ and $T_2$ denote the duration of Phases 1 and 2 in months, respectively, and $t$ denotes the number of months since the beginning of the pause. Moreover, let $g$ denote the annual fractional improvement in training efficiency. The cumulative improvement in training efficiency is then:

<div>
$$
A(t) = (1+g)^{t/12}
$$
</div>

We normalize the effective training capacity at the beginning of the pause to 1 and we obtain

<div>
$$
C(t) = R(t)(1+g)^{t/12}
$$
</div>

The graph is made by plotting this function and letting $T_1=26, g=0.57$ and three different Phase 2 durations— 16, 34, 60 months. The 16-month scenario corresponds to the authors’ estimate in Section 4.4. The 34-month scenario corresponds to the maximum period of time that is consistent with a 5-year transition conditional on the fact that we have a 26-month Phase 1. Finally, we arbitrarily consider a 60-month scenario to investigate the sensitivity of effective training capacity to substantially slower hardware substitution, corresponding to approximately a quarter of the authors’ assumed replacement rate.

### A2. How quickly must substitution occur to outpace algorithmic progress?

We are interested in determining the maximum duration of Phase 2 for which effective training capacity begins declining immediately upon the commencement of substitution. During Phase 2, we have that

<div>
$$
C(t) = \left(1-\frac{t-T_1}{T_2}\right)(1+g)^{t/12}
$$
</div>

and differentiating this with respect to time, we get

<div>
$$
C'(t) = (1+g)^{t/12}\left[\frac{\ln(1+g)}{12}\left(1-\frac{t-T_1}{T_2}\right)-\frac{1}{T_2}\right]
$$
</div>

Since we are evaluating at the beginning of Phase 2, we require $C'(T_1^+)<0$. Thus, upon rearranging our equation, we get

<div>
$$
T_2 &lt; \frac{12}{\ln(1+g)}
$$
</div>

and substituting $g=0.57$ gives us $T_2\approx 26.6$ months. Given the authors’ estimated initial stock of 47 million H100-equivalents, this corresponds to a replacement rate exceeding approximately 1.77 million H100-equivalents per month.

### A3. How sensitive is this model to algorithmic progress?

The minimum monthly GPU replacement rate is particularly sensitive to the assumed rate of algorithmic progress. Assuming a replacement rate of 2.9 million H100-equivalents per month (which the authors assume), we see that replacement would initially outpace algorithmic progress under the 57% annual improvement scenario. However, under the alternative 2.7× annual improvement scenario discussed in Section 6.5, this would no longer hold. We emphasize that this model simply estimates the potential effective training capacity of the remaining compute provided we have access to all of its hardware. It does not account for how effective the interim verification mechanisms are or directly estimate the probability of treaty breakout.
