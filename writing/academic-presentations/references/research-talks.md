# From paper to research talk

## Select a route through the material

Write down the question the result answers, what the audience already knows, and one obstacle the obvious approach encounters. Choose a small instance that actually exhibits that obstacle. Carry its labels into the explanation of the new idea so listeners can see which step changed. A listener should be able to explain the advance even if they forget the formal notation.

| Setting | What earns time | What can move to backup |
| --- | --- | --- |
| Short conference talk | A motivating instance, the result with its scope, and one mechanism or piece of evidence | A second application, secondary bounds, or a full proof |
| Broad colloquium | Why the problem arises, a familiar baseline, and a simple case the audience can work through | Specialist notation and the generalization beyond that case |
| Specialist seminar | The obstruction in prior work, a precise theorem, and the lemma or experiment that resolves the obstruction | Routine derivations or variations that use the same idea |
| Defense | The candidate’s contribution, reasons for crucial choices, and evidence bearing on the claims | Alternate analyses, detailed proofs, and likely committee questions |

A possible allocation for a **15-minute slot including 3 minutes of questions** is 2 minutes for the problem and example, 2 for the result and its scope, 5 for the key idea, 2 for the evidence or proof insight, and 1 for the conclusion. These are planning estimates. With 15 minutes of speaking plus separate questions, budget those 15 minutes for the talk. Rehearse aloud, including time to read figures and pause at definitions. Mark a passage that can be skipped while leaving a clear route to the closing slide.

## Give a theorem or experiment a visual argument

- **Theorem.** State the strongest claim the slide can faithfully explain. For an asymptotic bound, say which parameter grows. A correct special case can be more memorable than the general theorem. Label it as a special case, retain its hypotheses, and say what the full result additionally covers. Keep a condition on screen if removing it changes the claim.
- **Proof.** Choose the step that creates understanding. It might be an invariant, a change of representation, or a place where the old proof fails. One effective layout keeps the familiar argument visible and annotates the step that must change. Mark intuition and proof sketches accurately. A talk about a proof technique may deserve an entire worked proof.
- **Experiment.** Write the comparison in words first. Show which quantity was measured, its unit and denominator, what varied, and the baseline. Keep uncertainty or omitted work visible when it affects the inference. Credit the source at the figure or claim with a short author/year or venue reference and put full details where the audience can retrieve them.
- **Cryptography.** A protocol diagram should let someone trace a message from sender to recipient and distinguish local operations from communication. When stating a guarantee, keep the corruption model, setup, and material assumptions next to it. Label the aggregation for an online cost. In a comparison, identify the phases included on each side. One useful backup is the exact theorem or cost accounting from the source.

## A small worked revision

Suppose a slide says “Breadth-first search finds the shortest path.” A listener may reasonably interpret *shortest* as travel time. Draw three vertices with a direct edge costing 5 and a two-edge route costing 1 per edge. Ask which route uses fewer edges, then which costs less. Leave the drawing in place while the question changes. The two answers establish why the metric matters.

Now state what generalizes. Breadth-first search from the source first reaches each reachable vertex at minimum hop count. If every edge has the same positive cost, minimizing hops minimizes total cost. The three-vertex example demonstrates the failure with unequal costs. The general hop guarantee follows from the layer order of the search. The [Beamer example](../assets/route-example.tex) turns this revision into three frames. The BFS statement is covered in MIT 6.006, spring 2020. [Lecture 9 and notes](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-9-breadth-first-search/)

## Academic sources worth reading

- Simon Peyton Jones, John Hughes, and John Launchbury, November 1993, §§2 and 4. A four-page guide to choosing a motivating example, explaining one idea in depth, and planning what to omit when time runs short. Their setting is a 30–60 minute CS talk for listeners outside the immediate specialty. [How to Give a Good Research Talk](https://simon.peytonjones.org/assets/pdfs/giving-a-talk.pdf)
- Terence Tao, undated, opening discussion. His advice to teach an old argument in the order needed for the new one is especially useful when the novelty sits in one step of a proof. [Talks Are Not the Same as Papers](https://terrytao.wordpress.com/career-advice/talks-are-not-the-same-as-papers/)
- Bianca Viray and John Voight, 2023, §§2–3. Their examples help decide when a special case, counterexample, or heuristic gives listeners a faithful route into a theorem. [The Value of Mathematical Storytelling](https://jvoight.github.io/articles/storytelling-notices-040523.pdf)
- Jason Eisner, 2015, “Finding the right example,” “Consistency,” and steps 6–7. Try his exercise of reusing one example across the talk, then rehearse for someone who lacks the speaker’s background. [How to Prepare a Talk](https://www.cs.jhu.edu/~jason/advice/how-to-give-a-talk.html)
