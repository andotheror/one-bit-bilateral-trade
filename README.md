# One Bit, Two Bits, or Full Feedback: Sharp Regret for Lipschitz Bilateral Trade

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/one-bit-bilateral-trade.html) | [DOI](https://doi.org/10.5281/zenodo.25741278)

How much does a trading platform lose by observing only whether a common price led to a trade?

For buyer and seller valuations that are unit Lipschitz functions of a one-dimensional context, minimax expected regret in gain from trade grows as √log(eT) over T rounds with one feedback bit. Observing each party’s decision reduces the growth to order log log T, while observing both valuations keeps regret bounded. The one-bit lower bound holds even for trading intervals of constant width. The randomized learner uses successful prices as noisy interpolation data. A sharp confidence tradeoff connects the expected regret guarantee with the order √T deterministic one-bit rate.

Keywords: bilateral trade, gain from trade, one-bit feedback, Lipschitz contextual learning, minimax regret, posted prices
