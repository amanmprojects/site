---
title: "Symbolic World Models (Continual Learning)"
date: "2026-12-09"
excerpt: "Lightly inspired from https://neocognition.io/blog/continual-learning-is-world-modeling (must read)"
---

We all have heard this term

"Continual learning"

It means a model or system that actually "learns" during test time.

Some people call this "online learning".

Both terms are correct.

You could call dynamic search engines as "continual learning systems".

Online learning is a popular ML technique and is actually a widely deployed strategy (TikTok Recommendation system)

There is one major problem (hyperparameter) in Online learning.

The learning rate (online), say α

It decides how much the model learns at test time, (and subsequently forget it's older information as a result)

And yes, the same thing came to mind

"Why can't it learn new information without forgetting older information"

The direct answer to that question is probably the fact that we as a species have collectively decided that we don't want to do dynamic architecturally changing models.

Hence, there is only so much information you can fit inside of a model.\
— Claude Shannon.

Maybe in the future we have models / system that fundamentally change architecturally, to accomodate more information at test-time.

Guess what?

We already have such systems.

Large language Models.

Their weights are the static part.

The "learned" part.

The "common information" part.

The KV cache is the dynamic part.

I believe In-Context learning (ICL) is true continual learning.

I don't think anyone should (would) disagree with me.

ICL is the truest form of Continual learning (imo).

Yay! We've solved continoul learning about 5 years ago.

I wonder why Aman decided to write an essay on it after 5 years?

Well "Quadratic Attention!" Boo!

Yes, Attention is quadratic.

There are many successfull and unsuccessfull attempts turn attention sub-quadratic, sparse, or even linear.

They have had great success such as DSA (Deepseek Sparse Attention) and KSA (Kimi Sparse Attention).

But none have really succeeded in beating the "quadraticness" of Attention.

This unfortunately presents a very unique problem.

We are fundamentally hardware wise limited by how HBM we can stack onto a chip.

Performance (inference) seems to degrade heavily when a model is hosted across multiple GPUs due to the physical data transfer rate limitation in our connectors.

So there is only so much we can scale before we hit physical limitations\
(Atleast for now)

I am a big believer that Agentic Systems will advance material science so much that we will fundamentally (in the not so distant future) solve this problem of information transfer.

But until then, we attack the problem architecturally.

AGENTS.md and CLAUDE.md are the things that we use today to overcame the problem of continual learning.

Basically we symbolically keep the "learned" part of the system with us, and let the company keep the "static" / "common" part.

We both try to ensure that either of us does not get access to each other's part.

While Attention is still quadratic\
(or obviously we replace it)\
we can build better and better information systems.

Such that the model can learn as fast possible in-context.

This means forming more and more dense representation of information.

Dense maybe not as in using the most information dense language like Chinese, or on the even more extreme end, Neuralese.

Although that is a VERY promising direction.\
(∵ comes at the cost of interpretability)

Dense as in most tailored towards the understanding the model.

But this again poses a unique problem.

There are many different model families, and certainly many different models.

Suppose the team does not want to rely on a single model.

Then how do to make sure that the same information systems you create work efficiently across many models.

I don't know the answer tbh.

I mean there has to be a common bedrock layer that is fundamental similar to every model.

Pretraining is one of the most beautiful concepts discovered by humans.

And it is fundamentally similar in most models.

So, maybe that is the common bedrock layer.

But honestly, models appropriately behave so different that it sometimes becomes unintuitive to imagine that they could really have a dense and efficient common knowledge core.

I mean there can be common information system, but it's optimal density becomes less when two fundamentally differently entropous models try to optimize it.

Yeah, so I guess that is Continual learning for me!

Hope you got to learn something.
