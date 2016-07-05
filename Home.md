Documentation of branches and branch tactics:

```master``` should be in sync with upstream certtools/master, whoever sees a difference fast-forwards.
Based your development branches of ```master```.

```release``` should be releasable. So merging in all dev branches that have been tested in ```integrated``` before and are ready for release. And changes from ```master``` disabled or left out that are potentially unstable.

```integrated``` should integrate all developments (all development branches) on a regular basis (daily if there is progress) and also current with ```master```.

Call your development branch ```dev-XYZ```. 
Fork it from ```master```, merge to ```integrated``` often (each time you have a development step done
that will not crash others parts). When tested issue pull request to ```release``` **and** to certtools/master
if appropriate.






