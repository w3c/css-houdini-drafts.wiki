See [CSS meeting page](https://wiki.csswg.org/planning/berlin-2018) for logistics.

# Agenda
## Meeting Minutes
* [Part 1](https://lists.w3.org/Archives/Public/public-houdini/2018Apr/0000.html): Typed OM
* [Part 2](https://lists.w3.org/Archives/Public/public-houdini/2018Apr/0001.html): Custom Layouts
* [Part 3](https://lists.w3.org/Archives/Public/public-houdini/2018Apr/0002.html): Custom Paint, Animation Worklets, Paint API, Typed OM, Worklets 

## Typed OM
* Approve URL handling/design
	1. overall structure - generic featureless CSSURLValue class, several independent classes for things that urls can represent
	2. Loading and absolutization timing
* [Reifying style values](https://drafts.css-houdini.org/css-typed-om/#reify-stylevalue) - everyone happy with the approach?
* [Forwards-compat design choices](https://github.com/w3c/css-houdini-drafts/issues/735) - like this, or some other method? Or live with the eventual constraints it'll place on CSS design?
* [Which string type?](https://github.com/w3c/css-houdini-drafts/issues/687) - DOMString, USVString, or CSSOMString?
* [Which Workers to expose to?](https://github.com/w3c/css-houdini-drafts/issues/632) - currently all, because why not; should we be more selective and only expose when necessary?
## Custom Layout
* DEMO TIME!
* [Policy for selecting LWGS?](https://github.com/w3c/css-houdini-drafts/issues/744)
* [Lifetime for passed in arguments to layout, intrinsicSizes](https://github.com/w3c/css-houdini-drafts/issues/745)
* [Lifetime for the instance of the class](https://github.com/w3c/css-houdini-drafts/issues/746)
* [Review the LayoutOptions.sizing parameter](https://github.com/w3c/css-houdini-drafts/issues/747)
* [Naming!](https://github.com/w3c/css-houdini-drafts/issues/748)
   * Anything name changes while we are at it?
* [CSS Compat with writing modes](https://github.com/w3c/css-houdini-drafts/issues/749)
* [Promise vs. Generator design](https://github.com/w3c/css-houdini-drafts/issues/750)
## Custom Paint
* [ident vs. custom ident](https://github.com/w3c/css-houdini-drafts/issues/729)
* [JS export vs. registerBlah](https://github.com/w3c/css-houdini-drafts/issues/564)
* [Make paint invalidation non-normative or something?](https://github.com/w3c/css-houdini-drafts/issues/447)
* [callback interface vs. not](https://github.com/w3c/css-houdini-drafts/issues/743)
## Animation Worklet
* [Explicit state object replacing old onDestrory callabck](https://github.com/WICG/animation-worklet/issues/87)
* Implementation status update and plans for origin trial
* Request to move the spec from WICG to WG as FPWD
