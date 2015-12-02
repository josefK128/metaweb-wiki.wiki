Actions are a declarative Command design pattern means to free procedural calls from dependencies in either time (performance score) or space (studio server broadcast).

The structure is simple - a plain data javascript object with target 't' the object which holds the function to be called, the function 'f' which is to be executed, and 'a' the arguments supplied to the function call. Generally, arguments are given in an array and applied in sequence. However a single argument is interpreted as a single value,
and more than five array values are interpreted as an actual single array argument.

The action argument can be as complex as needed - often a camera shot JSON argument. Here is an example:
```
var s0 = {
  delta: {
    branches: {},
    timeline: {p:{repeat:-1, yoyo:true},
               actors:{
                   'base:cube':[{dur:60, p:{rotationY:'360', delay:0}}, 
                                {dur:30, p:{rotationZ:'-360', delay:30}}],
                   'i2d:zoom_plane':[{dur:30, p:{scale:0.5, svgOrigin:'0% 0%'}},
                                     {dur:30, p:{rotation:90, svgOrigin:'0% 0%', 
                                       delay:30}}],
                   'i2d:c':[{dur:30, p:{bezier:{autoRotate:true, curviness:2, values:[{x:0, y:0}, {x:10, y:-10}, {x:10, y:0}, {x:10,y:10}, {x:0,y:10}, {x:0,y:0}]}}}] 
               }
              }
  }//delta
};//s0
```

Branches is a list of zero or more root i3d objects for graft of additional i3d objects.

Timeline is a declarative preparation of a Greensock (GSAP) animation. The 'p' object contains all GSAP timeline properties. The actors list is all html, i2D or i3D objects being animated. Each actor is associated with an array of 'tweened' properties with duration 'dur', and the end animated values and associated properties. Additional eevnt-handler
actions can also be attached at, for example, animation start, animation end, etc. All animation commence during the event-handler for $stateChangeSuccess, so all objects are guaranteed to be present and rendering with well-defined initial values for tweens, and very complex behaviours can be scripted declaratively (and thus be re-used). The GSAP library allows any mutable javascript property to be tweened or modified, and the entire timeline can be time warped or even played backwards such as in the case of a 'back' browser history selection.

The first e2e action is: 
```
{"t":"camera3d","f":"panflyTo","a":{"r":-0.7854,"d":3}} 
```
This action is executed by the mw-narrative-component as camera3d.panflyTo({"r":-0.7854,"d":3}).

Productions are composed by creating arrays of actions, currently executed in the Mockserver by a generated sequence of timings. In future the Mockserver and studio server will use action sequences with timestamps to guide timing of actions. 
