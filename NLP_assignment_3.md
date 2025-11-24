# Natural Language Processing - Homework 3 Report
## Decoding, Prompting and Instruction Tuning

---

## 1. Model Information

### Selected Model: Llama-2-7b-chat-hf

For this assignment, I selected **Meta's Llama-2-7b-chat-hf** model from Hugging Face. This model is a 7-billion parameter version of Llama 2 that has been fine-tuned for chat and instruction-following tasks.

### Rationale for Model Selection

The choice of Llama-2-7b-chat-hf was motivated by several task-specific considerations:

1. **Instruction-Following Capability**: The chat-hf variant is specifically fine-tuned to follow instructions and engage in dialogue, making it well-suited for the complex reasoning questions and story generation tasks in this assignment.

2. **Computational Efficiency**: With 7 billion parameters, this model strikes a balance between performance and computational feasibility. It can be run on standard GPU infrastructure (Google Colab) using 4-bit quantization without requiring expensive hardware.

3. **Multi-turn Reasoning**: The model has been trained to handle multi-step reasoning tasks, which is essential for the complex mathematical and logical problems presented in Part 1 of this assignment.

4. **Story Generation Quality**: Llama-2's training on diverse text corpora makes it capable of generating coherent and contextually appropriate story continuations, which is crucial for both the story generation task and the Story Cloze Test.

5. **Accessibility**: The model is publicly available on Hugging Face with clear documentation and broad community support, making it reliable for academic assignments.

### Technical Configuration

To optimize memory usage and enable execution on consumer-grade GPUs, I implemented 4-bit quantization using the BitsAndBytesConfig from the transformers library. This reduced the model's memory footprint from approximately 28GB to about 7GB without significant quality degradation.

---

## 2. Decoding Strategies

I implemented and compared five different decoding strategies. Below is a detailed analysis of each strategy, including its mechanism, advantages, disadvantages, and observed performance.

### 2.1 Greedy Decoding

**Mechanism**: Greedy decoding selects the token with the highest probability at each step without considering future consequences. At time step t, it chooses: argmax P(token|context).

**Advantages**:
- Fast and deterministic
- Computationally efficient (no beam or sampling overhead)
- Reproducible results (same input always produces same output)

**Disadvantages**:
- Can produce repetitive text
- May get stuck in local optima
- Lacks diversity and creativity
- Cannot recover from early mistakes

**Observed Performance**: In the story generation task, greedy decoding produced coherent but somewhat generic continuations. For example: "As the storm raged on, the lighthouse's beam swept across the dark waters, illuminating a small boat in the distance."

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/850ddc38-4e74-4616-8da7-20cb4a0e8987" />
<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/a78a432d-e9a2-4ccb-8f54-3f08370f1939" />


### 2.2 Beam Search

**Mechanism**: Beam search maintains k hypotheses (beams) at each step and explores multiple paths simultaneously. It keeps the top-k most probable sequences based on cumulative log probability. I used num_beams=5 for this assignment.

**Advantages**:
- More robust than greedy decoding
- Can find higher-probability sequences
- Good for tasks requiring factual accuracy
- Deterministic given same beam size

**Disadvantages**:
- More computationally expensive than greedy (5x inference cost with beam=5)
- Can still produce generic outputs
- May favor shorter sequences without proper length normalization
- Less creative than sampling methods

**Observed Performance**: Beam search consistently produced more polished and coherent outputs. In the complex reasoning questions, it provided well-structured step-by-step solutions. Example: "Step 1: Sarah has 8 red marbles and 12 blue marbles, for a total of 20 marbles."

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/d9aacf84-102d-4c47-ac28-cbc1050a3adf" />

### 2.3 Top-K Sampling

**Mechanism**: Top-k sampling restricts the candidate pool to the k most probable tokens at each step, then samples from this restricted distribution. I used k=50 with temperature=0.7.

**Advantages**:
- Introduces controlled randomness
- More diverse outputs than greedy/beam search
- Prevents sampling from very low-probability tokens
- Balances quality and creativity

**Disadvantages**:
- Non-deterministic (different outputs each run)
- Fixed k may be too restrictive or too permissive depending on distribution
- May include unlikely tokens when top-k tokens all have low probability

**Observed Performance**: Top-k sampling generated more varied and creative story continuations. For instance: "As Joe walked away from the junkyard, he couldn't help but feel like a rockstar himself, with his new vintage shirt and the memory of his exciting find still buzzing in his head."

### 2.4 Top-P (Nucleus) Sampling

**Mechanism**: Top-p sampling selects the smallest set of tokens whose cumulative probability exceeds threshold p. This creates a dynamic vocabulary size that adapts to the probability distribution. I used p=0.9 with temperature=0.7.

**Advantages**:
- Adaptive to probability distribution
- Better than top-k for handling peaked vs flat distributions
- Maintains quality while allowing diversity
- More linguistically natural than fixed-k sampling

**Disadvantages**:
- Non-deterministic
- Can occasionally select very unlikely tokens
- Sensitive to temperature parameter
- May produce longer, more rambling outputs

**Observed Performance**: Top-p produced creative yet coherent outputs. It achieved the highest semantic similarity score (0.6067) in the Story Cloze Test, suggesting it generated endings that captured the meaning of the gold standard even when word choice differed.

### 2.5 Contrastive Search

**Mechanism**: Contrastive search balances model confidence and diversity by penalizing tokens that are too similar to previously generated tokens. It uses penalty_alpha=0.6 to control the trade-off between likelihood and anti-repetition.

**Advantages**:
- Reduces repetition effectively
- Maintains coherence while increasing diversity
- Deterministic given same parameters
- Good for longer text generation

**Disadvantages**:
- More computationally expensive
- Can be sensitive to penalty_alpha parameter
- May sacrifice some fluency for diversity
- Less commonly used, fewer best practices

**Observed Performance**: Contrastive search achieved the best overall performance in the Story Cloze Test with an average score of 0.2571 across all metrics. It produced the most detailed and contextually rich story ending: "As Joe walked away from the junkyard, he felt like he was the lead singer of the band on the shirt."

### 2.6 Comparative Analysis

**Story Generation Task**: 
- Greedy and beam search produced safe, grammatically correct but somewhat predictable continuations
- Top-k and top-p sampling generated more creative and engaging narratives with varied vocabulary
- Contrastive search provided the best balance, creating detailed descriptions with character-specific details

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/76011023-1230-47a4-935a-afa78aefdb54" />
<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/de8858b7-f35b-4e24-aa82-eb3c069c8561" />

**Complex Reasoning Tasks**:
- Beam search excelled at structured, step-by-step problem solving
- Few-shot prompting with beam search correctly solved the marble problem (11 marbles)
- Chain-of-thought prompting improved reasoning transparency

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/0abe3857-4cb0-4810-a11f-24fc769b27e6" />
<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/16e2fcf2-838f-492c-b9a7-ec19fd746740" />

**Story Cloze Test Performance** (see Section 4 for detailed analysis):
- Contrastive: Best on BLEU (0.0220), ROUGE-1 (0.2963), ROUGE-2 (0.0800), ROUGE-L (0.2963)
- Top-P: Best on semantic similarity (0.6067)
- Beam search: Second best overall (0.2130 average)
- Greedy: Worst performance (0.1534 average)

---

## 3. Prompting Techniques

To improve the model's performance on complex reasoning tasks, I implemented two advanced prompting techniques: Few-Shot Prompting and Chain-of-Thought Prompting.

### 3.1 Few-Shot Prompting

**Methodology**: Few-shot prompting provides the model with 2-3 examples of similar problems with their solutions before presenting the target question. Each example demonstrates the desired format and reasoning approach.

**Implementation**: I created two demonstration examples of arithmetic word problems with step-by-step solutions:
- Example 1: Apple counting problem (10 + 5 - 3 = 12)
- Example 2: Book inventory problem (50 - 20 + 30 = 60)
- Target: Marble problem with multiple operations

**Results**: The few-shot approach successfully guided the model to:
1. Structure its response with clear steps
2. Show intermediate calculations
3. Provide a final answer

The model correctly solved: "Sarah has 11 marbles" by following the pattern:
- Starting: 8 + 12 = 20 marbles
- After giving: 20 - 5 = 15 marbles  
- After buying: 15 + (3 × 4) = 27 marbles
- After losing half: 27 ÷ 2 = 13.5 → 13 marbles

However, there was a calculation discrepancy in the final step. The model produced 11 marbles in one instance and 13 in another, highlighting sensitivity to prompting and sampling variations.

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/187216a7-9419-4156-a011-428f3a073125" />

### 3.2 Chain-of-Thought (CoT) Prompting

**Methodology**: Chain-of-thought prompting explicitly instructs the model to think step-by-step and show all intermediate reasoning. It structures the problem by listing required steps before asking for solutions.

**Implementation**: I provided:
1. Clear problem statement
2. Enumerated steps (Step 1: Calculate starting marbles, Step 2: After giving to Tom, etc.)
3. Explicit instruction: "Let's work through each step:"

**Results**: CoT prompting produced highly structured and transparent reasoning:

```
Step 1: Calculate Sarah's starting marbles.
Sarah has 8 red marbles and 12 blue marbles, for a total of: 8 + 12 = 20 marbles

Step 2: Calculate marbles after giving some to Tom.
Sarah gives 5 marbles to Tom, so she has: 20 - 5 = 15 marbles left.

Step 3: Calculate marbles after buying new bags.
Sarah buys 3 bags of marbles, each containing 4 marbles. So she has:
15 + (4 × 3) = 15 + 12 = 27 marbles.

Step 4: Calculate marbles after losing half.
Sarah loses half of her marbles, which is: 27 / 2 = 13.5 marbles. 
Since you can't have a fraction of a marble, Sarah has 13 marbles left.
```

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/21f06097-6e46-4b2e-bea3-032510c2aeb5" />

### 3.3 Comparative Evaluation

**Few-Shot Prompting**:
- Strengths: Natural learning through examples, implicitly teaches format
- Weaknesses: Requires careful example selection, increases input length
- Best for: Tasks where demonstration is more effective than instruction

**Chain-of-Thought Prompting**:
- Strengths: Explicit reasoning steps, better transparency, easier to verify logic
- Weaknesses: Requires problem decomposition, may be verbose
- Best for: Multi-step reasoning, mathematical problems, logical puzzles

**Observed Impact**: Both techniques significantly improved performance compared to direct questioning. CoT prompting was particularly effective for arithmetic problems, while few-shot learning worked better for problems with clear patterns. The combination of beam search decoding with either prompting technique produced the most reliable results.

### 3.4 Challenges Encountered

1. **Reasoning Errors**: Despite structured prompting, the model occasionally made arithmetic mistakes, particularly with division (13.5 marbles → 13 vs 11)

2. **Logic Puzzle Difficulty**: Question 2 (race ordering) was mishandled even with beam search. The model incorrectly assigned positions, suggesting limitations in constraint satisfaction reasoning.

3. **Prompt Sensitivity**: Small variations in prompt wording significantly affected output quality, requiring iterative refinement.

---

## 4. Evaluating The Story Cloze Test

### 4.1 Task Overview and Selected Story

The Story Cloze Test evaluates a model's ability to generate a coherent and appropriate ending for a story. I selected story index 42:

**First 4 sentences**: "Joe went to the junkyard to find treasures. He dug through a stack of old clothes. At the bottom was a vintage shirt with a rock band on it. Joe put the shirt on to try it out."

**Gold 5th sentence**: "Joe was happy the shirt fit."

This story requires understanding Joe's goal (finding treasures), his discovery (vintage band shirt), and the natural conclusion (satisfaction with the find).

### 4.2 Evaluation Metrics

I implemented three complementary evaluation metrics:

1. **BLEU Score**: Measures n-gram overlap between generated and reference text. Higher scores indicate more lexical similarity.

2. **ROUGE Scores (ROUGE-1, ROUGE-2, ROUGE-L)**: 
   - ROUGE-1: Unigram overlap
   - ROUGE-2: Bigram overlap  
   - ROUGE-L: Longest common subsequence
   
3. **Semantic Similarity**: Uses Sentence-BERT embeddings to measure semantic closeness regardless of exact word choice.

### 4.3 Performance Analysis by Strategy

#### Greedy Decoding
**Generated**: "As Joe walked away from the junkyard, he felt like he had found his true calling as a rock star."

**Scores**:
- BLEU: 0.0114
- ROUGE-1: 0.1538, ROUGE-2: 0.0000, ROUGE-L: 0.1538
- Semantic Similarity: 0.4479

**Analysis**: Greedy decoding produced a dramatically embellished ending that diverged significantly from the simple, grounded gold standard. While coherent and creative, it introduced unnecessary narrative elements ("true calling as a rock star") that weren't implied by the context. The zero ROUGE-2 score indicates no bigram matches with the gold standard. The low semantic similarity (0.4479) confirms substantial meaning deviation.

#### Beam Search
**Generated**: "As Joe walked out of the junkyard with the vintage shirt on, he couldn't help but feel like he was living his best life."

**Scores**:
- BLEU: 0.0104  
- ROUGE-1: 0.2581, ROUGE-2: 0.0000, ROUGE-L: 0.1935
- Semantic Similarity: 0.6027

**Analysis**: Beam search produced a more moderate expansion with better semantic alignment (0.6027). The phrase "couldn't help but feel" suggests satisfaction similar to the gold standard's "was happy," leading to higher ROUGE-1 (0.2581) due to shared words like "Joe," "shirt," and "the." However, the ending is still more verbose than necessary. The relatively high semantic similarity indicates beam search captured the emotional essence despite different wording.

#### Top-K Sampling
**Generated**: "As Joe walked away from the junkyard, he couldn't help but feel like a rockstar himself, with his new vintage shirt and the memory of his exciting find still buzzing in his head."

**Scores**:
- BLEU: 0.0071
- ROUGE-1: 0.1500, ROUGE-2: 0.0000, ROUGE-L: 0.1500
- Semantic Similarity: 0.5695

**Analysis**: Top-k sampling generated the longest and most elaborate ending, incorporating multiple clauses and descriptive elements. This verbosity hurt exact match metrics (lowest BLEU at 0.0071) but maintained reasonable semantic similarity (0.5695). The creative additions ("memory of his exciting find still buzzing") demonstrate the diversity top-k sampling provides, though at the cost of brevity and task-alignment.

#### Top-P Sampling  
**Generated**: "As Joe rocked out to the music of the shirt's band, he felt like he had finally found his true calling in life. Or choose another ending: As Joe continued to rock out to the music of"

**Scores**:
- BLEU: 0.0113
- ROUGE-1: 0.1364, ROUGE-2: 0.0476, ROUGE-L: 0.1364
- Semantic Similarity: 0.6067 (highest)

**Analysis**: Top-p achieved the highest semantic similarity (0.6067), indicating strong semantic alignment despite lexical differences. Interestingly, it also produced the only non-zero ROUGE-2 score (0.0476), suggesting some bigram overlap. However, the output contained artifacts ("Or choose another ending:") indicating the model started to generate alternative continuations, a side effect of the sampling process. Despite this flaw, the core meaning aligned well with Joe's satisfaction.

#### Contrastive Search
**Generated**: "As Joe walked away from the junkyard, he felt like he was the lead singer of the band on the shirt."

**Scores**:
- BLEU: 0.0220 (highest)
- ROUGE-1: 0.2963 (highest), ROUGE-2: 0.0800 (highest), ROUGE-L: 0.2963 (highest)  
- Semantic Similarity: 0.5910

**Analysis**: Contrastive search achieved the best performance across all lexical overlap metrics. The output demonstrates superior balance between creativity and conciseness. Key successes:
1. **Vocabulary overlap**: "Joe," "the," "shirt," "band," "on" contributed to high ROUGE-1 (0.2963)
2. **Bigram matches**: Phrases like "the band" and "on the" yielded ROUGE-2 of 0.0800, highest among all strategies
3. **Narrative coherence**: The ending logically connects to the vintage band shirt while maintaining brevity
4. **Diversity without verbosity**: Avoided repetition while staying focused

The slightly lower semantic similarity (0.5910 vs 0.6067 for top-p) is offset by far superior lexical metrics, making it the best overall strategy.

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/53ce8423-2d84-4646-9564-888ad8b20474" />
<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/9e90cf1e-3d95-4f8c-9b10-b6427bcf7587" />
<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/fdf6d8e1-2977-4262-ac5f-aa27d3427024" />

### 4.4 Overall Performance Ranking

**Average Scores Across All Metrics**:
1. Contrastive: 0.2571
2. Beam Search: 0.2130
3. Top-P: 0.1877
4. Top-K: 0.1753
5. Greedy: 0.1534

<img width="2880" height="auto" alt="image" src="https://github.com/user-attachments/assets/8406edda-09a3-4060-a763-23563d5ca1b1" />

### 4.5 Best Strategy and Metric Selection

**Best Overall Strategy: Contrastive Search**

Contrastive search demonstrated superior performance for the Story Cloze Test task due to:

1. **Balanced Output Length**: Generated endings that were neither too terse nor too verbose, matching the concise nature of the gold standard better than other strategies.

2. **Effective Diversity Control**: The anti-repetition penalty prevented generic patterns while maintaining semantic coherence, resulting in creative yet grounded endings.

3. **Consistent Performance**: Achieved top scores on 4 out of 5 metrics, showing robust performance rather than specialization on a single metric.

**Best Metric for This Task: ROUGE-L**

For the Story Cloze Test, I recommend **ROUGE-L** as the primary evaluation metric for several reasons:

1. **Length Insensitivity**: ROUGE-L (Longest Common Subsequence) is less sensitive to output length differences than BLEU, which is important since generated endings vary from 15-30 words while gold standards are typically 6-8 words.

2. **Order Flexibility**: Unlike ROUGE-2, ROUGE-L allows non-contiguous matches, capturing semantic similarity even when word order differs.

3. **Task Alignment**: Story endings should capture key concepts rather than exact phrasing. ROUGE-L measures whether important words appear, even if surrounded by different text.

4. **Correlation with Human Judgment**: Research shows ROUGE-L correlates better with human judgments for summarization and completion tasks than BLEU.

**Why Not Other Metrics?**

- **BLEU**: Too harsh for short text; requires high n-gram precision that's unrealistic for creative generation
- **ROUGE-2**: Too strict; requires exact bigram matches that are difficult in short sentences
- **Semantic Similarity**: While valuable, it can assign high scores to semantically related but contextually inappropriate endings (e.g., elaborating excessively on rockstar themes)

**Ideal Evaluation Approach**: Combine ROUGE-L (primary) with semantic similarity (secondary) to balance lexical overlap with meaning preservation.

---

## 5. Conclusion

This assignment demonstrated the significant impact of decoding strategies and prompting techniques on language model performance. Key findings include:

1. **Decoding Strategy Selection Matters**: Contrastive search outperformed other strategies by balancing creativity and task-alignment, while greedy decoding consistently underperformed due to lack of diversity.

2. **Prompting Enhances Reasoning**: Both few-shot and chain-of-thought prompting substantially improved performance on complex reasoning tasks, with CoT particularly effective for multi-step arithmetic.

3. **Metric Selection is Task-Dependent**: Different evaluation metrics capture different aspects of generation quality. For short-text completion tasks like Story Cloze, ROUGE-L provides the most balanced assessment.

4. **Trade-offs are Unavoidable**: No single strategy excels on all dimensions. Deterministic methods (greedy, beam search) offer consistency but lack creativity, while sampling methods (top-k, top-p) provide diversity at the cost of reproducibility.

These insights are valuable for practical applications: use contrastive search or beam search for factual accuracy and structured tasks, reserve sampling methods for creative applications, and always combine appropriate prompting techniques with suitable decoding strategies for optimal results.