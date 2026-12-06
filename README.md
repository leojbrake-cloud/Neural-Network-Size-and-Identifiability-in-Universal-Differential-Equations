# Dissertation-Neural-Network-Size-and-Identifiability-in-Universal-Differential-Equations

In scientific modelling, data-driven methods are becoming more prominent due to
neural networks’ ability to accurately interpret vast quantities of data whilst nav
igating noise, an issue problematic for traditional mechanistic methods. However,
within this context, little exploration into the effects of network architecture has
been conducted. In fact, many studies are conducted without adequate considera
tion of the effects of network architecture on their findings. In this study, we assess
the impact of network size, a key architectural component, on identifiability in the
context of universal differential equations (UDEs). We proceed by assessing the like
lihood of convergence to the underlying model. We found that increased network
size increased the probability of convergence regardless of training data quality. In
our first model, networks with as few as 6 hidden neurons can achieve near-certain
convergence. Next, we construct 95% confidence intervals of the underlying model
as predicted by the UDEs. We establish Hofer and Held’s interval score applied to
these intervals as a metric for practical functional identifiability. It enables 
quantifying the variance and validity of the UDEs’ predictions. Finally, we examined the
density profiles of an observed parameter as a proxy for parametric identifiability.
Across both identifiability assessments, we found that as network size increased,
identifiability improved until a data-quality-dependent limit, beyond which it began
to decline. This study hopes to establish a foundation for practical guidance on
network size selection to support future research in scientific modeling.
