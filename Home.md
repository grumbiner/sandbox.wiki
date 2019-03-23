Welcome to the sandbox wiki!

Eniac Challenge:

The Eniac weather prediction model was the first successful numerical weather prediction model -- [Charney, Fjørtoft, von Neumann, 1950](https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.2153-3490.1950.tb00336.x) for the original publication.  It was not the first numerical weather prediction model, that distinction goes to L. F. Richardson ([published 1922](https://archive.org/details/weatherpredictio00richrich/page/n8), conducted between ambulance runs during World War I). But Richardson had attempted to solve the primitive equations and fell prey to data quality issues (alternately, his lack of data assimilation).

In this challenge, you're invited to produce a better forecast model. Given the many additional orders of magnitude of computer power you have available over what the Eniac group did, you're not free to use all that power.  In the [local repository](https://github.com/grumbiner/sandbox/tree/master/eniac.proj), you have access to source codes (in Fortran and C so far) that duplicate as nearly as possible the original forecast model.

The challenge is: produce a better model that takes no more computation than the original ENIAC model.

This needs some fleshing out -- initial conditions from current models, verification over multiple forecasts, verification of additional fields (so as to include generalization to LFM, NGM, MRF, 6 Layer PE, Barotropic, ... UFS, ...)



