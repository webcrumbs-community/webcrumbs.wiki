## Schema

![schema](https://github.com/webcrumbs-community/webcrumbs/blob/main/src/img/schema.png)

# Architecture choices and trade-offs
## Frontend Application
* [x] Micro-Frontend Applications
* [ ] Single Page Application
* [x] Isomorphic Applications
* [ ] Static-Page Applications
* [ ] Jamstack

## Business Logic Design
* [x] Domain-Driven Design
* [ ] Layered Architecture
* [ ] Features Design

## Business Organization
* [ ] Conway's Law (imitate reality)
* [x] Conway's maneuver (design as it should be)

## Micro-Frontends Definition
* [x] Horizontal split
* [ ] Vertical split

> _"With the horizontal split, multiple micro-frontends will be on the same view. Multiple teams will be responsible for parts of the view and will need to coordinate their efforts. This approach provides great flexibility considering we can even reuse some micro-frontends in different views, although it also requires more discipline and governance for not ending up with hundreds of micro-frontends in the same project."_ (Building Micro-Frontends, p. 24).

## Micro-Frontends Composition
* [x] Client-Side Composition
* [ ] Edge-Side Composition
* [ ] Server-Side Composition

### Form
* [ ] Iframes
* [x] Transclusion

## Micro-Frontends Routing
* [x] Origin
* [x] CDN
* [ ] Client-side

## Micro-Frontends Communication with Container
* [ ] Eventbus
* [ ] Custom event
* [ ] Web Storage
* [ ] Cookie
* [ ] URL

# Notes

* [ ] Siteless UIs?

## Plugins Scopes
* Frontend Components
* Dashboard Components
* Config Components

## Observability

> _"If there isn't much observability inside our system, let's invest time to create it. Doing so will pay off the moment we start identifying our micro-frontends. Without dashboards and metrics, we are blind to how our users operate inside our applications."_ (Building Micro-Frontends, p. 24).

***

We'll be using **Run-Time Integration**--instead of Built-## Time Integration. Upsides: independent deploy, without the need of redeploying the container. Downsides: tooling and setup is more complicated (enters Webcrumbs). **Webpack Module Federation**.
