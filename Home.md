This is [Intevation](https://www.intevation.de/index.en.html)'s repo of
https://github.com/certtools/intelmq
to help the development of [IntelMQ](https://intelmq.org/)
and prepare (public) releases for our customers.

Our aim is to bring all changes upstream if possible.

It is **strongly preferred** to create issues upstream.
Only create issues here if they are very specific to Intevation branches.


## Documentation of branches and branch tactics

```master``` should be in sync with upstream certtools/master, whoever sees a difference fast-forwards.
Base your development branches on ```master```.

```release``` should be releasable. So merge in all dev branches that have been tested in ```integrated``` before and are ready for release. Any changes from ```master``` that are potentially unstable should be disabled or left out.

```integrated``` should integrate all developments (all development branches) on a regular basis (daily if there is progress) and also current from ```master```.

Call your development branch ```dev-XYZ```. 
Fork it from ```master``` (strongly encouraged) or if necessary from another dev-branch, 
merge to ```integrated``` often (each time you have a development step done
that will not crash others parts). It is in the responsibility of the dev-branch owner to keep 
```integrated``` in good state. When the development was tested: issue a pull request to ```release``` **and** (if appropriate) to certtools/master.

### Debian packaging branches

If the changes are relevant to upstream, commit them to ```ubuntu```.
Pull Requests can be based on this branch.

If the changes are not (yet) relevant to upstream or must not go upstream,
commit them to ```deb-packaging```.
Regularly merge```ubuntu``` into ```deb-packaging```.
