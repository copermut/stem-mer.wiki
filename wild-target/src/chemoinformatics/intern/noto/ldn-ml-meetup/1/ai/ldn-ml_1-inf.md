-solutionism
-probabilistic programming language expresses probabilistic models essentially as comp progs that generate data, as simulators

-as p***u*a*o*.

...

-infer what hidden states should be
-all used to writing computer programs where you run it forward and generate some computer algorithms
-if you want to do Bayes Rule on comp progs, say,
-...have simulator - now this is actual data I observe, the real data

-so how should I set params of simul so params consistent with ... calls to RNGs that consistent with output data

ummmmm come on now

"Where'd you find this...?"

-"doing Bayes' rule on a computer program is the above"

Agree to disagree.

-Church: a truly universal probabilistic programming engine.

-Church: sort of based on Scheme-like Lisp-like ventures

TURING! .jl!

-HMM just modify a couple lines code and hit infer

-lovely tutorial by Frank Wood at NIPS 2015

Look for Turing on GitHub you'll find our language

-a Bayesian NN in Turing

-Bayesian opt of black-box functions that are expensive to evaluate

-don't think of as opt algos but as sequential decision problem under model uncertainty of the function
-where do we eval next?



-which hyperparams do you use ?



3

-if you're trying to do drug design

-*choose not use
-probabilistic modelling framework for systems that learn and train from data
-research theme of automating ML
-a lot of talk based around paper

13

-review paper in Nature covers
-"if you don't find the paper online then email"

1

-#Q&A

-§how does auto statistician choose priors?
-§§we choose them

infix

-...how do we choose them...? a lot of people obsess over prior
-all aspects of model
-prior no more mysterious than model structure

coughoccamcough

-priors have to capture reasonable ranges of the data even though we don't know in advance what the data's going to look like
-try to use a lot of domain-specific intuition to come up with good informative prior
-have to choose rather vague:i.e.flexible:priors, system will fail because "no free lunch"

...hmmmmmmm

-"data will say"
-'actually'

-§why another probabilistic programming language?
-§§"everyone seems to have their own language"
-3 languages in our group
-field hasn't matured in standardising tools

-languages based on Scheme and Lisp-type syntax have not really massively taken over it's not like everyone's using although developed

-Julia easy to understand up and coming language
-actually quite fast
-team basically 2 people
-open to any of these languages being wildly successful

-§all e.g.' seen use sparse priors [`TODO:typo?sic`]
-§§have to give Radford Neil credit

-Bayesian NNs like the rest of NNs kind of disappeared for a while
-...reemerged with Bayesian NNs trailing behind
-...fruitful
