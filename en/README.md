[Repository home](../README.md) · [Português](../pt/README.md)

**Other formats:** [PDF](academy-of-counterexamples.pdf) · [HTML](academy-of-counterexamples.html) · [Markdown](academy-of-counterexamples.md) · [LaTeX](academy-of-counterexamples.tex)

---

# The Academy of Counterexamples

*or, On the Impossibility of Approving a Pull Request*

An apocryphal philosophical dialogue · Athens · Python 3 · Satirical edition, revised and not yet approved

> “Let no one enter here without a Python environment with exact arithmetic and a `.tex` file that compiles without warnings.”
>
> — Inscription over the entrance to the Academy

---

## Contents

- Persons of the Dialogue
- **Canto I** — The Allegory of the Assert
- **Canto II** — The Number the World Cannot Hold
- **Canto III** — Being, Becoming, and CI/CD
- **Canto IV** — The Cave of the Degrees of Freedom
- **Canto V** — The Equilibrium of What No One Sees
- **Canto VI** — Alexander and the Dimension of the Server
- **Canto VII** — The Theory That Did Not Pass Review
- **Canto VIII** — Minutes of the Extraordinary Meeting
- Closing Note

---

## Persons of the Dialogue

- **Socrates**, reviewer. Has questions.
- **Plato**, author. Has an idea.
- **Aristotle**, maintainer. Has a notebook.
- **Diogenes**, resident of a barrel. Has a counterexample.
- **Pythagoras**, for whom all is number.
- **Democritus**, for whom all is bits and void.
- **Protagoras**, for whom it all depends.
- **Heraclitus**, for whom everything changes.
- **Parmenides**, for whom nothing changes.
- **Zeno**, for whom nothing ever finishes.
- **Epicurus**, for whom it is already dinnertime.
- **Alexander the Great**, sponsor. Has credits.

*Scene: the Academy, in Athens. Date: unpinned.*

---

## Canto I — The Allegory of the Assert

*Philosophers from incompatible eras gathered at the Academy. No one consulted the calendar: Zeno was still working out how long remained until the meeting began. Aristotle opened his notebook.*

**Aristotle** — Gentlemen, behold the first computational demonstration of truth. The residual is 10⁻¹⁶. All tests passed.

**Socrates** — You say the test passed because the residual was 10⁻¹⁶. But tell me, noble programmer: what is a zero to a machine of finite precision? Do you perhaps mistake the absence of an error in your `assert` for the presence of truth in the system? And what if there is a hidden degree of freedom laughing at your code coverage?

**Aristotle** — We have 100% coverage.

**Diogenes** — And I have 100% coverage of my barrel, where I live inside an SSH terminal. That does not prove the nonexistence of Athens.

**Plato** — Perhaps there is a perfect zero, of which computational zeros are but shadows cast on the wall of the cave.

**Democritus** — Zero is a sequence of bits.

**Plato** — But your zero and mine may have different representations. There is even a negative zero — equal to the positive one, the standard assures us, except when it isn’t.

**Democritus** — Then there are two zeros.

**Socrates** — And how many zeros does it take to have none?

**Aristotle** — For the love of the gods, import SymPy.

**Diogenes** — Before importing anything, I have a question. What property does your test actually verify?

**Aristotle** — It verifies that the result is close to the expected value.

**Socrates** — And who verified that the expected value is close to the truth?

*Aristotle opened an issue. Socrates requested more information. The first meeting adjourned without anyone managing to declare the value of zero.*

---

## Canto II — The Number the World Cannot Hold

*Pythagoras, who until then had kept the dignity of a man who had discovered the harmony of the universe, presented his library of rational arithmetic.*

**Pythagoras** — All is number. Behold the perfect representation: `Fraction`. No approximation, no error.

**Diogenes** — Compute the diagonal of this square of side one.

**Pythagoras** — The square root of two.

**Diogenes** — Now store that in your class.

*Pythagoras typed. The terminal answered without blinking:*

```
>>> Fraction(2 ** 0.5)
Fraction(6369051672525773, 4503599627370496)
```

*Almost the square root of two. The silence that followed was deemed the first existential crisis ever logged in a terminal.*

**Pythagoras** — But I can increase the denominator!

**Socrates** — You can. And at which denominator does the square root of two become rational?

**Pythagoras** — Hippasus asked me that very question. We closed the issue at sea.

**Protagoras** — Depends on the epsilon. Man is the measure of all things. Every developer should choose his own tolerance.

**Pythagoras** — But the square of the approximation will not be exactly two. There is a residual of 10⁻¹⁶ left over.

**Protagoras** — Works on my machine.

*Aristotle, whose tests would have passed as well, quietly closed his notebook.*

**Plato** — The square root of two exists perfectly in the world of forms. The problem is your container.

**Aristotle** — We can represent it symbolically, as `sqrt(2)`. We do not need it to be a fraction.

**Democritus** — And that expression is stored in bits, too. Therefore, I was right.

**Socrates** — Did you store the root, or instructions for operating with it?

**Diogenes** — And when they ask for a decimal with infinitely many places, will you hand over the entire computer?

**Pythagoras** — So the number exists, the representation exists, but the exact realization in this class does not.

**Aristotle** — At last, a useful distinction. Write it up as a theorem.

**Protagoras** — I would rather fix it by changing the tolerance.

**Diogenes** — I wiped your machine. Now it works nowhere: a reproducible result, at last.

---

## Canto III — Being, Becoming, and CI/CD

*Zeno was given the task of publishing the library. The continuous-integration dashboard had been showing 87.5% since the previous morning.*

**Zeno** — To reach the end, the pipeline must first cover half of what remains. Then half of what still remains. And so on.

**Aristotle** — The sum converges to one. A geometric series has a limit.

**Zeno** — The CI service bills by the step, not by the limit.

**Heraclitus** — There is no problem. No one runs the same script twice, for neither the memory pointers nor the state of the kernel are the same.

**Parmenides** — Change is an illusion. My repository contains only `Initial commit`.

**Heraclitus** — Show me the hash.

**Parmenides** — Immutable.

**Heraclitus** — And the dependencies?

**Parmenides** — …

**Socrates** — If two runs have different internal states but produce exactly the same observation, in what sense are they distinct for us?

**Democritus** — In their internal bits, obviously.

**Protagoras** — I do not care about bits that never show up in the interface.

**Diogenes** — Until one of them stores your password in plain text.

**Heraclitus** — So not every change is observable. I will close the issue as `wontfix`.

**Plato** — Perhaps the equality of the results is the ideal form common to both runs.

**Aristotle** — It is called equivalence relative to the test protocol. We need not open another department of metaphysics.

**Parmenides** — I agree with the equivalence. I dispute the existence of two runs.

**Epicurus** — It is six in the evening. True pleasure — ataraxia — consists in not maintaining pipelines that need supervision on Sundays.

*Zeno refreshed the page: 93.75%. Epicurus went home. The pipeline kept converging; the invoice, diverging.*

---

## Canto IV — The Cave of the Degrees of Freedom

*Aristotle set before the others a black box with two internal states, x and y. The instrument returned only x. He announced that he had reconstructed the system.*

**Socrates** — Did you reconstruct x, or the box?

**Aristotle** — I know the instrument’s every response perfectly.

**Diogenes** — Then look at this. One box contains (1, 0); the other, (1, 999). Your instrument answers “one” for both.

**Plato** — As in the cave: identical shadows, distinct objects.

**Protagoras** — To me, they are the same box.

**Democritus** — To me, they are different boxes. The second has other bits.

**Socrates** — And if the question is the value of x?

**Protagoras** — One.

**Socrates** — And if the question is the value of y?

**Protagoras** — I do not know.

*Socrates noted down the first correct answer of the meeting.*

**Aristotle** — The experiment, then, is sufficient for one property and insufficient for the other. One need not know the whole box to answer the first question.

**Pythagoras** — I can add a second reading: x + y. Then we recover y by exact subtraction. Subtraction I can still do.

**Zeno** — But how many probes are needed?

**Diogenes** — Two readings in this protocol; if all we want is y and we can measure it directly, one will do. Do not invent infinitely many steps to justify your pipeline.

**Heraclitus** — And if y changes between readings?

**Aristotle** — Then the preparation must guarantee that the readings are comparable, or else we must incorporate the dynamics.

**Plato** — The cave is getting rather complicated.

**Socrates** — It was not the cave that got complicated. It was our question.

*Diogenes opened a one-line pull request against the `README`: “Complete coverage of what we chose to observe is not complete coverage of what exists.” In review, Socrates asked for a definition of “exists.”*

---

## Canto V — The Equilibrium of What No One Sees

*To restore his prestige, Aristotle brought in two Langevin systems. He guaranteed that both were in equilibrium, since they exhibited the same response and the same observed fluctuations.*

**Diogenes** — The same response at all times?

**Aristotle** — Yes.

**Diogenes** — The same covariance?

**Aristotle** — Yes.

**Diogenes** — Then, under the right conditions, I can keep exactly those observations and build a system that dissipates arbitrarily more energy.

*Epicurus, who had come back only to fetch his charger, stopped at the door.*

**Epicurus** — Arbitrarily more? Who pays the electricity bill?

**Parmenides** — If the observations do not change, there has been no change.

**Heraclitus** — That is mistaking the river for a photograph of the river.

**Socrates** — Can there be nonequilibrium without your experimental definition recognizing it?

**Aristotle** — Yes, but that depends on the geometry. If the rank r reaches n − m, then within that class the dissipation compatible with the equilibrium data is zero. Otherwise, there may be no finite upper bound.

**Pythagoras** — One deficient rank, and the conclusion jumps from zero to infinity?

**Aristotle** — Exactly. It is not a matter of trading 10⁻¹⁶ for a more generous tolerance.

**Protagoras** — I was just about to suggest that.

**Plato** — The shadow does not determine the fire.

**Democritus** — Then let us open the box and look at the hidden degrees of freedom.

**Diogenes** — Or let us change the confinement and record the transient two-time covariances. We need not open the box if the right experiment can resolve the ambiguity.

**Socrates** — And what is the difference between proving that the system is in equilibrium and proving that your observation does not contradict it?

*Aristotle removed the word “certified” from the dashboard and wrote “not contradicted” in its place. Epicurus requested the cancellation of the cloud subscription.*

---

## Canto VI — Alexander and the Dimension of the Server

*Alexander the Great visited the Academy offering unlimited AWS credits. Pythagoras, who was still trying to convert √2 into a fraction, ran to welcome him.*

**Alexander** — Ask of me whatever you wish.

**Diogenes** — Stand out of my monitor.

**Pythagoras** — With enough capacity, we shall resolve every obstruction.

**Socrates** — Irrationality included?

**Pythagoras** — Well… we shall have more capacity.

**Plato** — There may be a geometry that requires a particular dimension in order to be realized. That is not the same difficulty as the fraction.

**Aristotle** — Exactly. Two measurements can have the same Fisher metric at the center and require different dimensions to preserve the metric globally. The constraint changes the nature of the problem.

**Democritus** — Then I shall add bits.

**Diogenes** — And what if a saturated realization exists only in dimensions that are multiples of three? Your server of four is no use merely because it is bigger than the one of three.

**Protagoras** — But I can accept an approximation.

**Pythagoras** — And in that case we shall have a new problem, with a different condition. Not an exact solution of the previous one.

**Zeno** — And what if a solution exists, but deciding whether it exists is strongly NP-complete?

**Aristotle** — That does not show that every instance is impossible. It means there is another obstruction, this time one of complexity.

**Socrates** — So existing, representing, identifying, and finding are different things.

**Alexander** — At Gordium, I solved a problem like that with a sword.

**Socrates** — Did you untie the knot, or swap the problem?

**Alexander** — But I offered unlimited credits.

**Epicurus** — The credits are unlimited. The time I am willing to spend configuring IAM is not.

*Alexander left convinced that conquering Persia had been simpler than managing access permissions to the Academy.*

---

## Canto VII — The Theory That Did Not Pass Review

*After seven hours of discussion, Plato submitted the manuscript “A Theory of Everything We Cannot Do.” The PDF had twenty-three pages and one undefined-reference warning.*

**Plato** — I propose that every obstruction derives from a single ideal form.

**Aristotle** — Prove it.

**Plato** — The idea is elegant.

**Diogenes** — I brought a counterexample.

*And he set a plucked chicken on the table. Plato recognized the chicken.*

**Socrates** — Before we unify the obstructions, do we even know what they all have in common?

**Pythagoras** — Mine is arithmetical. It is not solved by increasing the denominator to the very end.

**Zeno** — Mine concerns the end. I need to know whether the procedure terminates, not merely whether it has a limit.

**Heraclitus** — Mine concerns that which changes while the observation does not.

**Parmenides** — I still do not authorize changes to the manuscript.

**Protagoras** — Mine depends on the tolerance.

**Democritus** — Mine concerns the resources of representation.

**Epicurus** — Mine concerns the fact that you are all still working at eleven at night — and that somebody walked off with my charger.

**Aristotle** — We can classify these difficulties without presuming them equivalent. Afterwards, look for theorems that actually relate them.

**Socrates** — And does a well-posed question guarantee that an answer exists?

**Diogenes** — No. But it guarantees that Plato will write a book.

**Plato** — I have already started the second.

**Socrates** — I will approve the pull request when we know what we are claiming, what the hypotheses are, and what would constitute a counterexample.

**Diogenes** — I have already merged it into `main`.

*Socrates requested a review. Parmenides disputed the existence of the merge. Heraclitus reported that the repository was already a different one. The PDF still had a warning.*

---

## Canto VIII — Minutes of the Extraordinary Meeting

*Record drawn up by Aristotle, over the objections of everyone present. The resolutions below were approved by majority, except the existence of the majority, contested by Socrates.*

**Resolution I** — A passing test proves no more than its contract allows one to conclude.

**Resolution II** — An excellent approximation shall not be promoted to exact equality by popular acclaim.

**Resolution III** — The absence of observed differences does not prove the absence of differences in the system.

**Resolution IV** — Formulating a question does not oblige nature to supply an answer of the type demanded.

**Resolution V** — A theory may leave questions open. It may not delete its counterexamples in order to close the manuscript.

**Resolution VI** — It is forbidden to turn a side discovery into the central objective without recording it in the minutes.

**Epicurus** — I further move that no scientific meeting run past dinnertime.

**Zeno** — Approved, provided we can ever reach that hour.

**Parmenides** — I object to updating the minutes.

**Heraclitus** — They are already out of date.

**Protagoras** — Depends on the version.

**Democritus** — Depends on the bits.

**Pythagoras** — Depends on the arithmetic.

**Plato** — Depends on the ideal form of the minutes.

**Diogenes** — I saved them as plain text. Good night.

*The next morning, the philosophers found a new inscription at the entrance to the Academy. It was unsigned; as usual, it was attributed to Socrates, who never wrote a line.*

> **Let no one enter here who is not willing to discover that they were wrong.**

*Below it, in charcoal, in another hand: “And bring your own charger.”*

---

## Closing Note

This dialogue is apocryphal in the most honest sense of the word: none of the philosophers gathered here said what is attributed to him, and several of them could never have attended the same meeting. The calendar, as noted, was not consulted.

Tradition lent the props: the inscription over the door of the Academy, which turned away anyone ignorant of geometry; Diogenes’ barrel and what he asked of Alexander; the plucked chicken; the drowning of Hippasus; the Gordian knot; Heraclitus’ river; the race that Zeno never lets anyone finish. Much of that tradition is apocryphal too — which only recommends the method.

The difficulties, however, are no anecdote. A passing test guarantees only what its contract allows one to conclude. The square root of two fits in no fraction, however large the denominator. Converging is not terminating. Identical shadows do not guarantee identical objects. And existing, representing, identifying, and finding remain different verbs.

Counterexamples are welcome: open an issue. Socrates will request more information.

---

*Markdown edition: its appearance depends on where it is published. Protagoras considers this a feature.*
