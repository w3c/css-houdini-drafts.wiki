#Meeting Minutes:
* [Part I](https://lists.w3.org/Archives/Public/public-houdini/2016Oct/0000.html): Layout API, Worklets
* [Part II](https://lists.w3.org/Archives/Public/public-houdini/2016Oct/0001.html): Typed OM, Stringification behavior, CR for Paint, Appropriate string representation to use in specified style
* [Part III](https://lists.w3.org/Archives/Public/public-houdini/2016Oct/0002.html): Next F2F, AnimationWorklet, Serialization of TypedOM, Properties and Values

#Agenda Topics:

Typed OM
* how dead should the style maps be?
* Should StyleValues be immutable?
 
Properties & values
* revisit the grammar issue. Objects or strings or both?
* introduce custom resources (https://github.com/w3c/css-houdini-drafts/issues/215)
* no-escape parsing mode idea.
* should property deregistration be possible? We don’t allow custom element deregistration.

Layout API
* Update on changes (see current draft) + scope for v1.

Worklet
* Preventing side effects (https://github.com/w3c/css-houdini-drafts/issues/308)

AnimationWorklet ("composited scrolling effects")
* https://github.com/majido/animation-worklet-proposal/blob/gh-pages/README.md


#Overflow Topics:
* ResizeObserver: https://github.com/WICG/ResizeObserver/blob/master/explainer.md
* IntersectionObserver v2
* Async Append: https://github.com/drufball/async-append/blob/master/EXPLAINER.md
* Parser API