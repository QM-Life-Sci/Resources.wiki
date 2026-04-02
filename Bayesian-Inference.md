# Bayesian Inference Textbooks

* _Statistical Rethinking: A Bayesian Course with Examples in R and Stan_ (McElreath, 2015; Chapman and Hall/CRC, Boca Raton, FL)
* _Doing Bayesian Data Analysis: a Tutorial with R, JAGS, and Stan_ (Kruschke, 2015; Academic Press, Boston, MA.)
* _Bayesian Data Analysis_ (Gelman, et al., 2014; Chapman & Hall/CRC, Boca Raton, FL)


# MCMC Sampling

Although there are plenty of other uses for MCMC, when we talk about MCMC sampling, usually it is in the context of Bayesian inference. There are actually a [bunch of different algorithms](https://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo#Random_walk) that have been developed. However, currently three are most common: the Metropolis-Hastings algorithm (a general form of which we showed you in lecture), Hamiltonian Monte Carlo (which is technically not MCMC), and Gibbs sampling.

These three methods differ in the way they carry out inference at each step.

Simultaneous inference of all parameters

* Metropolis-Hastings Algorithm
* Hamiltonian Monte Carlo (what stan uses by default). Very efficient, but when one parameter gets stuck, all are impacted.

One parameter at a time

* Gibbs Sampling (BUGS, JAGS): Inefficient, high autocorrelation within chains

## Bad MCMC Sampling

Below is a sampling run using stan. The top 6 chains don't look too bad -- generally noisy samples, overlapping with not much apparent structure. There is a little disturbance at ~3000. But if you look at the bottom 2 variables, they look far from just being random noise. 

![Poor HMC Sampling Traceplots](https://github.com/QM-Life-Sci/Resources/blob/main/Poor_sampling.png)

In particular, the chains seems to get stuck at about iteration 3000. This gets propagated to the other chains (since all parameters are estimated for each iterations). The posterior distributions of the top parameters are all normally distributed. But the bottom two have a lumpy posterior that results from poor sampling. Although these don't have to be normally distributed (they are standard deviations and thus must be positive), they should have a smooth appearance.

The stan sampler has good internal diagnostics. So the run above was met with the following messages:

![Poor HMC Sampling Messages](https://github.com/QM-Life-Sci/Resources/blob/main/Poor_sampling_messages.png)

## What to do? Adjust Data or Priors

* Mean-center or standardize data
* Adjust the model specification
* Normal(10, 1) = 10 + Normal(0, 1)
* Think about different/narrower priors (what is reasonable?)

## Better MCMC Sampling

After adjusting the priors to constrain the search space, sampling now looks much better. All of the traceplots look good, and the posterior distributions are smooth.

![Good HMC Sampling Traceplots](https://github.com/QM-Life-Sci/Resources/blob/main/Good_sampling.png)

Here is another page with a bad sampling example: https://jpreszler.rbind.io/post/2019-09-28-bad-traceplots/ and approaches to dealing with it. This is fit with the python interface to stan, but the ideas are the same.

Finally, here is a model where the chains settle on completely different posteriors: https://www.martinmodrak.cz/2018/05/14/identifying-non-identifiability/