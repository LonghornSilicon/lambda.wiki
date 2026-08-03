# Model Frontend

The frontend is the entry point of the inference stack. It takes a model as the training world produced it — framework code, weight files, config — and converts it into a normalized intermediate representation (IR) the [[Graph Compiler]] can reason about.

Its job is to eliminate variety. Downstream stages should never have to care which framework a model came from or which of five equivalent ways an operator was written.

---

# Objectives

- **Capture** — turn dynamic framework code into a static graph
- **Normalize** — collapse equivalent constructs into one canonical form
- **Preserve semantics** — the IR must mean exactly what the original model meant
- **Expose structure** — make patterns the compiler needs to recognize visible
- **Fail loudly** — an unsupported operator must be an error, never a silent approximation

---

# Where It Fits

```mermaid
flowchart LR
    A[Trained model] --> B[Model Frontend]
    B --> C[Graph Compiler]
    C --> D[Kernel Library]
    style B fill:#2d6a9f,color:#fff
```

Inputs are model source or an exchange format, plus weights and configuration. Output is a validated IR graph with static shapes where possible and weights in a known layout.

---

# Capture Strategies

| Strategy | How it works | Strengths | Weaknesses |
|---|---|---|---|
| **Tracing** | Run the model on sample input, record executed operations | Simple, handles most models | Bakes in control flow taken by that input |
| **Scripting / AST** | Parse the source directly | Preserves control flow | Must support the whole language subset |
| **Exchange format** | Import a pre-exported graph | Decoupled from framework versions | Format lags new operators |
| **Graph capture with guards** | Trace, but record conditions under which the trace is valid | Handles dynamism safely | More complex; may recapture at runtime |

**The tracing trap:** a traced model records one path through the code. If the model branches on sequence length, or takes a different path for the first token than subsequent tokens, a single trace silently captures only one. This is the most common source of "works in testing, wrong in production" bugs in inference stacks.

---

# The Intermediate Representation

An IR is a graph of operations over tensors. The design questions that matter:

| Question | Tradeoff |
|---|---|
| **How many op types?** | Few ops = simple backend, verbose graphs. Many ops = expressive, more to implement |
| **Static or dynamic shapes?** | Static enables aggressive optimization; dynamic is required for variable sequence length |
| **Single level or multi-level?** | One IR is simple; a lowering pipeline separates concerns cleanly |
| **Functional or mutable?** | Functional IR is easier to transform and reason about |

Most production stacks use **multi-level IR**: a high-level graph close to the model, progressively lowered toward hardware. Each level has its own legal operations and its own optimization passes. The benefit is that a fusion pass doesn't need to understand memory addressing, and an address-generation pass doesn't need to understand attention.

## Shape handling

Transformer inference is inherently dynamic — sequence length grows every decode step. Common approaches:

- **Symbolic shapes** — carry `seq_len` as a symbol, specialize late
- **Bucketing** — compile a few fixed sizes, pad to the nearest
- **Fully dynamic** — resolve shapes at runtime, sacrificing some optimization

Bucketing is the usual pragmatic answer: a small set of compiled variants covers most requests, with padding waste bounded by bucket granularity.

---

# Normalization Passes

Before any optimization, the graph is canonicalized:

| Pass | What it does |
|---|---|
| **Operator canonicalization** | Rewrite equivalent ops into one chosen form |
| **Constant folding** | Evaluate subgraphs with no runtime inputs |
| **Dead code elimination** | Drop operations whose outputs are unused |
| **Shape inference** | Propagate shapes and dtypes through the graph |
| **Layout normalization** | Put tensors in a consistent dimension order |
| **Decomposition** | Expand composite ops into primitives the backend supports |

Canonicalization matters more than it sounds. A fusion pass that must recognize six spellings of the same subgraph will miss some. Normalizing first means each later pass matches exactly one pattern.

---

# Weight Handling

Weights are the bulk of a model — often gigabytes — so how the frontend handles them is a real engineering concern, not a detail.

- **Load lazily.** Reading every tensor into memory to compile a graph wastes both time and RAM.
- **Preserve dtype intent.** The frontend records what precision weights *are*; [[Quantization]] decides what they *become*.
- **Plan layout early.** Weights will be reordered for the hardware's preferred access pattern. Doing it once offline beats doing it per load.
- **Checksum.** Weight corruption produces subtly wrong output rather than a crash, which is far harder to debug.

---

# Validation

The frontend must prove the imported graph matches the source model. Standard practice:

1. Run the original model on fixed inputs, capture outputs
2. Run the IR through a reference interpreter
3. Compare within tolerance
4. Compare **intermediate** activations, not just final logits

That last point is the one teams skip and regret. Final-output comparison can pass while an interior operation is wrong, because later layers mask the error. Layer-by-layer comparison localizes a bug in minutes instead of days.

---

# Metrics

| Metric | Why it matters |
|---|---|
| **Operator coverage** | Fraction of model ops supported natively; gaps force fallback |
| **Import time** | Affects developer iteration speed |
| **Graph size** | Node count after normalization; bloat slows every later pass |
| **Numerical deviation** | Max and mean error vs. the source framework |
| **Shape specialization count** | How many compiled variants a model needs |
| **Fallback rate** | Ops that couldn't be captured and run on a host path |

---

# Common Problems

| Problem | Root cause | Fix |
|---|---|---|
| Works on test input, wrong in production | Trace captured one control-flow path | Use guards, or capture per bucket and validate each |
| Unsupported operator | Model uses something the IR lacks | Decompose into primitives, or implement it |
| Silent numerical drift | Frontend substituted an approximate equivalent | Never approximate silently; compare layer by layer |
| Shape inference fails | Dynamic dimension the pass can't resolve | Symbolic shapes, or specialize by bucket |
| Enormous graph after import | No normalization or constant folding | Run canonicalization before anything else |
| Weights load slowly | Eager full-tensor reads | Memory-map and load lazily |
| Version skew breaks import | Framework changed op semantics | Pin versions; validate on upgrade |

---

# Best Practices

- **Normalize before optimizing.** Every later pass gets simpler.
- **Make unsupported operations fatal.** A loud failure at import beats a wrong answer at inference.
- **Validate layer by layer**, not just on final outputs.
- **Keep the IR printable and diffable.** Being able to read and diff a graph is worth enormous debugging time.
- **Separate capture from optimization.** The frontend's job is fidelity; the compiler's job is speed. Mixing them makes both harder to test.
- **Version the IR.** Serialized graphs outlive the code that produced them.
- **Test the ugly models**, not just the clean reference one. Real models have unusual operators and awkward shapes.

---

*See also:* [[Graph Compiler]] · [[Quantization]] · [[Inference Software]]
