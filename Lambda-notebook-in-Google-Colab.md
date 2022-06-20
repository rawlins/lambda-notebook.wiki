# Installation in Google Colab

It's very straightforward to load the lambda notebook in a [google colab](https://colab.research.google.com) notebook, though (as far as I know) you can't change the kernel.

**Caveat**: much of the frontend display code currently doesn't work right due to differences in mathjax parsing.

To get this going do:

```
!pip install lambda-notebook
```

And then:

```
import lamb.lnsetup
lamb.lnsetup.ipython_setup()
```

This loads the same infrastructure as changing the kernel would, and all the lambda notebook magics and infrastructure should be loaded and in the current namespace.