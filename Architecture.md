![schema](https://github.com/webcrumbs-community/webcrumbs/blob/main/src/img/schema.png)

### Frontend Application
* [x] Micro-Frontend Applications
* [ ] Single Page Application
* [ ] Isomorphic Applications
* [ ] Static-Page Applications
* [ ] Jamstack

### Define Micro-Frontends
* [x] Horizontal split
* [ ] Vertical split

> _"With the horizontal split, multiple micro-frontends will be on the same view. Multiple teams will be responsible for parts of the view and will need to coordinate their efforts. This approach provides great flexibility considering we can even reuse some micro-frontends in different views, although it also requires more discipline and governance for not ending up with hundreds of micro-frontends in the same project."_ (Building Micro-Frontends, p. 24).



We'll be using **Run-Time Integration**--instead of Built-Time Integration. Upsides: independent deploy, without the need of redeploying the container. Downsides: tooling and setup is more complicated (enters Webcrumbs). **Webpack Module Federation**.
