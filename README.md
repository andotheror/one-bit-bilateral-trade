# One Bit, Two Bits, or Full Feedback: Sharp Regret for Lipschitz Bilateral Trade

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/one-bit-bilateral-trade.html) | [DOI](https://doi.org/10.5281/zenodo.25741278) | [alphaXiv](https://www.alphaxiv.org/abs/2701.feedback-lipschitz-bilateral-trade-regret)

In online bilateral trade a learner proposes one common price and observes only whether the buyer and seller both accepted. For unit Lipschitz valuations on the unit interval we prove that minimax regret in gain from trade is $\Theta(\sqrt{\log(eT)})$, while observing the valuations after each round gives $\Theta(1)$. The one-bit lower bound holds even when the trading interval has constant width across contexts. Observing each party's acceptance separately gives the intermediate minimax order $\Theta(1+\log(1+\log T))$ over the full class. The upper bound uses successful prices as noisy interpolation data. Two local tests control their errors without revealing either endpoint. A heavy-tailed price distribution then charges missed gain to the interpolation energy spent on successful trades. A deterministic one-bit learner incurs order $\sqrt T$ regret on the line. We give a sharp confidence tradeoff connecting this rate to randomized regret. In every fixed dimension $d>1$ we obtain the sharp $T^{1-1/d}$ order without logarithmic losses.

Research question: What is the regret cost of posting a single price and observing only whether trade occurred? Separate buyer and seller acceptance signals give an intermediate rate between one-bit and full feedback.

Keywords: bilateral trade, gain from trade, one-bit feedback, Lipschitz contextual learning, minimax regret, posted prices
