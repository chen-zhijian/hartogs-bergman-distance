# Bergman distance at a rapidly thinning Hartogs end

**Zhijian Chen** · Version 1

[Read the paper](papers/paper_v1.pdf) · [LaTeX source](papers/src/main.tex) · [Personal website](https://chen-zhijian.github.io/)

Consider a Hartogs domain over the unit disc with ball fibers in $\mathbb C^m$. At base radius $r$ let the fiber radius be $\exp(-L(r)^\alpha)$, where $L(r)=\log(e/(1-r^2))$ and $\alpha>1$. The Bergman distance from the origin to $(r,0)$ is asymptotic to
$$
\frac{\sqrt{2m\alpha}}{\alpha+1}\,L(r)^{(\alpha+1)/2}.
$$

The leading constant comes from weighted Bergman kernel and first-derivative estimates uniform in the fiber degree. The paper also gives an integral asymptotic for a class of radial weights. On the zero section the Kobayashi and Carathéodory distances coincide with the Poincaré distance on the disc.

## Build the paper

Run the following command from the repository root with Python 3 and pdfLaTeX installed.

```sh
python verification/scripts/build.py
```

The script runs three LaTeX passes, checks the final log for unresolved references, and writes the compiled PDF to `build/main.pdf`. The [licensing notice](LICENSE-NOTICE.md) records the manuscript’s licensing status.
