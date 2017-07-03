# Introduction to the concept

## Basic idea 

Package should mimic `quantreg` and `lme4` model in terms of main functions as well as additional functions, that is

```{r rq-example, eval = FALSE}
quantreg::rq <- function (formula, 
                          tau = 0.5, 
                          data, 
                          subset, 
                          weights, 
                          na.action, 
                          method = "br", 
                          model = TRUE, 
                          contrasts = NULL, ...) 
{
  ...
}
```


and 

```{r lmer-example,eval = FALSE}
 lme4::lmer <- function (formula, data = NULL, REML = TRUE, control = lmerControl(), 
    start = NULL, verbose = 0L, subset, weights, na.action, offset, 
    contrasts = NULL, devFunOnly = FALSE, ...) 
{
  ..
}
```


## Notes on M-quantile package

Two basic functions

+ `glmqm` -- for the generalized linear m-quantile model
+ `glmqmm` -- for the generalized linear mixed m-quantile model
+ `gwrglmqm` -- for the geographically weighted generalized linear m-quantile model
+ `spglmqm` -- for the spatial generalized linear m-quantile model
+ `npglmqm` -- for the nonparametric generalized linear m-quantile model

Supporting functions to estimate parameters of the models

+ `lmqm.fit` --  linear model fit + `MASS::rlm` - optional - for `gaussian` method
+ `glmqm.fit` -- based on `robustbase::glmrob` for `gaussian, poisson` and `binomial`
+ `splmqm.fit` -- spatial linear model fit  + `MASS::rlm`
+ `gwrglmqm.fit` -- geographically weighted model fit  + `gwrr::gwr.est`
+ `nplmqm.fit` -- nonparametric linear m-quantile model + `np::npreg()`

additional function

+ algoritm for poisson and binomial is implemented in `robustbase::glmrob` with `Mqle` method 


# GLM function

```{r}
glmqr <- function(formula, ## formula y ~ x1 + .... xk
                  tau = 0.5, ## quantiles  -- vector between 0 and 1
                  data,
                  subset, ## subset of dataset
                  weights = NULL, ## case.weights
                  weights.x = NULL, ## var.weights (weight on x)
                  weights.var = NULL, ## additional weights -> initial down-weighting for each case.
                  na.action, ## what to do with 
                  family, ## family (gaussian, binomial, poission, gwr, np)
                  contrasts = NULL, ## list of contrasts
                  start.fit, ## of class "rlm"" or "glmrob" 
                  offset, 
                  control = glmqm.control(),                                        , 
                  rlm.control = rlm.control(),
                  glmrob.control = glmrob.control())
                  ...) 
{
  ...
}
```

arguments passed to `rlm.control` and `glm.control`


Note: 

+ for `rlm.control` -- wt.method should be based on 
+ for sparse consider -- `MatrixModels::lm.fit.sparse`

## Object classess -> next step

+ for `glmqr -- `glmrob" and "glm" class
+ for `glmmqr` -- `glmmqr`


## performance

+ consider `speedglm` for initial estimates for `glm` estimates -> better than `glm.fit`
+ rewrite estimates for `glms` and other to RcppArmadillo
