Below is a summary of each of the libraries present in `cxr`.

# cxr.math

## Recursive signatures

`math` includes `SNR.py`, the Signature Left Near-Ring. SNR as a project truly began in 2017 with the publication of the first paper on the **Signature function**, which reframes the underrated _INVERT transform_ in terms of arithmetical operations which can be studied more closely than the original transform. It also currently supports `base36`, with plans to extend coverage to `htd` as well. I highly recommend viewing [the original paper](https://complexor.files.wordpress.com/2022/08/recursive-signatures-and-the-signature-left-near-ring.pdf) as well as [the repo's readme](https://github.com/cxr00/cxr/blob/master/cxr/math/readme/snr.md) to get a clear idea of the motivation and application of this object. It establishes both additive and multiplicative groups which consort to bypass sequence convolution and antidiagonal summation by viewing such objects in terms of their **signature**. For example, multiplying the Fibonacci sequence with itself (with a signature of `1, 1`) produces a sequence with a signature `2, 1, -2, -1`, which is calculated via the signature addition `a + b - abx`.

SNR contains two extensions of note beyond the original paper, being the `Prism` class and the `signature_dot_product` function. While I recommend reading the [second paper](https://complexor.files.wordpress.com/2022/08/the-signature-function-and-higher-dimensional-objects.pdf), in summary one can construct _canonical_ one-beginning multidimensional objects which can be subjected to the **prismatic convolution** operation to yield signature-preserving properties. By extending application of this operation further in a way which parallels the construction of signature convolution, we arrive in an alternate dimension of arithmetic with a reliable shorthand for prismatic convolution in the form of the **signature dot product**, as seen below:

![The Signature Dot Product](https://github.com/cxr00/cxr/blob/dfb7d45d19937ed5c4a0496f51f754670123af52/cxr/math/readme/signature%20dot%20product.png)

## Arbitrary-base arithmetic

`math` implements arbitrary-base arithmetic in `base64.py` from base 2 to 64 by utilizing the ten number symbols and twenty-six letters of the alphabet. The primary class, _Tridozenal_, is colloquially imported as _Td_. This is extended by the _Htd_ class (an abbreviation of **Hypertridozenal**) in `htd.py`, which utilizes the notion of _hyper_ and _implicit_ bases to extend arbitrary-base arithmetic far beyond 36. It can easily extend beyond the theoretical base ~144k that using unicode symbols would offer, while providing feasible human readability. See the [readme for Htd](https://github.com/cxr00/cxr/blob/master/cxr/math/readme/htd.md) to learn more, or the associated [paper on the subject](https://complexor.files.wordpress.com/2022/08/hypernumbers-hidden-in-plain-sight-1.pdf) for a deep dive into everything this concept is capable of.

# cxr.state

## StateManagers and References

The driver of state-based functionality resides in `cxr.state.state` in the form of `StateManager` objects. `StateManagers` abstract away the process of defining and adhering to event-driven states. They utilize `qoid.py` for basic serialization, with help from the `StateData` class which enables distinction between serializable and nonserializable attributes. Components within the `thinktank` module demonstrate effective use of its features for definition and serialization, such as the [neuron module](https://github.com/cxr00/cxr/blob/master/thinktank/components/neuron.py).

The `StateManagerReference` class controls access to a singular DAG (directed acyclic graph) which represents the file system that organizes `StateManagers` for access and serialization. But rather than repeating what's been said elsewhere, I'll simply advise you to view the [\_\_main\_\_ module](https://github.com/cxr00/cxr/blob/master/thinktank/__main__.py) in `thinktank` as well as the [readme for state.py](https://github.com/cxr00/cxr/blob/master/cxr/state/readme/state.md).

## Qoid

Qoid is a simple markup language used for serialization of `StateManager` objects. If you plan on implementing functions which directly modify serialized `StateManagers`, then please review [the readme for qoid.py](https://github.com/cxr00/cxr/blob/master/cxr/state/readme/qoid.md). Note that while Qoid includes support for entire folders via the `Register` class, it is _not utilized_ by `StateManagerReference`.

## DAG

`dag.py` merely contains an implementation of a **directed acyclic graph**. All you really need to know is that its behavior is identical to that of a file folder, and it is implemented in `cxr.state.state` by the `CXRNode` class, which is only interacted with through `StateManagerReference`. But if you are really curious, check out [the associated readme](https://github.com/cxr00/cxr/blob/master/cxr/state/readme/dag.md).

# cxr.sociomathematics

The motivation and function of sociomathematics (and its current offering `clq.py`) is too difficult to summarise - just look at [sociomathematics.md](https://github.com/cxr00/cxr/blob/master/cxr/sociomathematics/sociomathematics.md) followed by [clq.md](https://github.com/cxr00/cxr/blob/master/cxr/sociomathematics/readme/clq.md) if you want to dive into the topic of socioarithmetic.

## cla

If you get a grasp of socioarithmetic, you can use `cxr.sociomathematics.cla.py` for **Command-line arithmetic**. Simply type an arithmetical statement such as `012d + -21p / 0d` and it will be evaluated. Note that this module performs operations consecutively (ie with left associativity) since there is no distributivity and it's easier to script without parenthetical support.