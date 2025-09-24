# Hierarchical-Normal-Model-Gibbs-Sampling-Bayesian-Inference-
Bayesian hierarchical modeling of group means under a Normal–Normal model with unknown variance. Conjugate priors enable a closed-form Gibbs sampler. Includes posterior inference, shrinkage visualization, and MCMC diagnostics.
# Hierarchical Normal Model & Gibbs Sampling (Bayesian Inference)


> Bayesian hierarchical modeling of group means with a Normal–Normal model and conjugate priors. We implement a **Gibbs sampler** for full posterior inference, show **partial pooling/shrinkage**, and provide **MCMC diagnostics**.

---

## 🔎 Project Summary

- **Goal:** Estimate group-level means with uncertainty, borrowing strength across groups via a hierarchical prior.
- **Model:**
  - Observation level: \( y_{ij} \mid \mu_i, \sigma^2 \sim \mathcal{N}(\mu_i, \sigma^2) \)
  - Group means: \( \mu_i \mid \mu_0, \tau^2 \sim \mathcal{N}(\mu_0, \tau^2) \)
  - Hyperpriors (conjugate):
    - \( \mu_0 \sim \mathcal{N}(m_0, s_0^2) \)
    - \( \sigma^2 \sim \text{InvGamma}(a_\sigma, b_\sigma) \)
    - \( \tau^2 \sim \text{InvGamma}(a_\tau, b_\tau) \)
- **Inference:** Closed-form **Gibbs updates** for \(\{\mu_i\}, \mu_0, \sigma^2, \tau^2\).
- **Outputs:** Posterior summaries, shrinkage plots, posterior predictive checks, trace/R-hat/ESS diagnostics.

---

## 🧠 Why a Hierarchical Model?

- **Partial pooling** stabilizes noisy group means—small samples shrink more toward the global mean.
- **Uncertainty propagation** from group to population level.
- **Better generalization** than no pooling (per-group MLE) or complete pooling (one mean for all).

---

## 🔁 Gibbs Sampler (Closed-form conditionals)

1. **Group means** \(\mu_i \mid \cdot \sim \mathcal{N}(\tilde{m}_i, \tilde{s}_i^2)\)  
   where  
   \(\tilde{s}_i^2=\left(\frac{n_i}{\sigma^2} + \frac{1}{\tau^2}\right)^{-1},\quad
   \tilde{m}_i=\tilde{s}_i^2\left(\frac{n_i \bar{y}_i}{\sigma^2} + \frac{\mu_0}{\tau^2}\right)\)

2. **Global mean** \(\mu_0 \mid \cdot \sim \mathcal{N}(\tilde{m}_0, \tilde{s}_0^2)\)  
   with  
   \(\tilde{s}_0^2=\left(\frac{I}{\tau^2} + \frac{1}{s_0^2}\right)^{-1},\quad
   \tilde{m}_0=\tilde{s}_0^2\left(\frac{\sum_i \mu_i}{\tau^2} + \frac{m_0}{s_0^2}\right)\)

3. **Observation variance** \(\sigma^2 \mid \cdot \sim \text{InvGamma}\Big(a_\sigma+\frac{N}{2},\; b_\sigma+\frac{1}{2}\sum_{i,j}(y_{ij}-\mu_i)^2\Big)\)

4. **Between-group variance** \(\tau^2 \mid \cdot \sim \text{InvGamma}\Big(a_\tau+\frac{I}{2},\; b_\tau+\frac{1}{2}\sum_i(\mu_i-\mu_0)^2\Big)\)

---



## 🗂️ Repository Structure

