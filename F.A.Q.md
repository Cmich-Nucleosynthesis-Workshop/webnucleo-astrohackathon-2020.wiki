### Frequently Asked Questions
* How to change the initial Ye in a calculation?

  Ye = sum on k of Z_k * Y_k = sum on k of Z_k * X_k / A_k, where Z_k is the proton number of species k, A_k is the mass number, Y_k is the abundance (per nucleon), and X_k is the mass fraction.  You could have Ye = 0.4 by --init_mass_frac "{h1; 0.4}" "{n; 0.6}".