The state of the application is exactly represented in the URL, and every change in the application is reflected in a new URL. The URL is html5 format and its local address is made up of six tuples of template:model pairs expressing the state of the view - the abstract form of the absolute application URL is the following:
scene-template:scene-model/i3d-template:i3d-model/i2d-template:i2d-model/base-template:base-model/ui-template:base-model/shot-template:shot-model.

A second form of URL also exists which shows only those layers of the performance that have changes, the 'delta-URL' which shows in the address bar.

As an example, the opening url is given in the config object in index.html: 
config.initial_url: 
```
'/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-fixed:'
```
 

Then the first e2e action is:
```
{"t":"camera3d","f":"panflyTo","a":{"r":-0.7854,"d":3}}
```
This action is executed by the mw-narrative-component as:
```
camera3d.panflyTo({"r":-0.7854,"d":3}).
```

The corresponding absolute URL is:
```
"/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-anim:scope0"
```

The delta-URL shows that only the shot has changed:
```
"//////shot-anim:scope0"
```

Finally the dynamic JSON-shot model is: 
```
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d: camera : rotation":[{"dur":3,"p":{"y":-0.7854,"immediateRender":false}}]}}}},
```


Currently the scene-template is simply the name of a scene - and all scenes are specified in the config object of index.html. The scene is defined by the i3d, i2d, base and ui template:model pairs. Currently the scene model is
reserved for a future use for audio, dialogue and stage directions, and so on. Templates can have multiple models associated with them. The association of models to templates is specified in the 'models' property of the config object of index.html. This object is made available to the Models service which fetches models by name in the 'onEntry' method of the app.js metastate orchestration which then compiles (in the Angular $compile sense) the model into the template and then runs any associated animations. The non-scene URL components consist of svg templates for i3d and i2d, and html templates for base and UI, and a name for shots. All models are JSON data objects which are compiled (in the Angular $compile sense) into the DOM to their respective templates to give values and media embodiments and animations (run in narrative $rootScope.$on('$stateChangeSuccess'). The shot models are the most complex since these are dynamic - able to be be sent from the studio server, and not declared in the config-model. The shots are able to declare a 'branches' property to dynamically 'graft' webGL content to a scene, and a 'timeline' property to add dynamic animations via declarative GSAP (Greensock javascript animation for i2d and i3d) which can also animate previously grafted 2D and 3D graphics to permit dynamic growing objects in studio or user-interactive animated scenes. 

Shot is a special case - it is no different in terms of software but it is the only current dynamic aspect of view change. Any URL could theoretically be dynamically modified (and may in future versions) but currently only the shot
allows dynamic modification by introducing externally (studio) broadcast model changes. Shot templates are simple.
'shot-fixed' refers to no change of the shot, and 'shot-anim' refers to change. Shot models look like the following JSON:
```
shot-name: {
   delta: {
    timeline: {p:{repeat:0},
               actors:{
                   'i3d:cube0_2:scale': [{dur:10, p:{x:1.0, y:1.0, z:1.0}}],
                   'i3d:cube0_3:scale': [{dur:10, p:{x:1.0, y:1.0, z:1.0}}]
               }
              },
    branches: {
      cube0_2: {children: {
                s0_2_0: {form: {type: "'sphere.i3d'",
                                   r:5.0,
                                   color:"blue", transparent:true, opacity:0.8},
                            transform: {e:[0,-0.785,0], t: [-10,-10,0],s:[0.01,0.01,0.01]},
                            children: {}
                },
                s0_2_1: {form: {type: "'sphere.i3d'",
                                   r:5.0,
                                   color:"blue", transparent:true, opacity:0.8},
                            transform: {e:[0,0.785,0], t:[10,10,0],s:[0.01,0.01,0.01]},
                            children: {}
                }
               }//children
      }//cube0_2 - parent
    }//branches
  }//delta
}
```
More will be specified in the e2e-test examples, but now it can be seen that a shot can specify parent objects to add dynamically specified geometric children, and animations for any objects (existing or dynamically added). Animations are tweens contained in a GSAP timeline (animations of objects in the pre-loaded config-object 'universe' should be playable backwards given reverse paging through the browser history - dynamic animations cannot be replayed.

Note also that interactive camera shots can be performed at any time, and if config.record_shots and config.record_stream are both set true, those shots are 'overdubbed' into the actions stream played and recorded at the studio server.
          