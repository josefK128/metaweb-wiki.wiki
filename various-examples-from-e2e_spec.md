First, this end-to-end e2e_spec test was not selected to be artistically exemplary - it is a long series of tests that evolved over the course of development and just remained by tradition. However it is a good set of tests and shows the system as well as exercises some important system principles which I will try to explain both by eye and by software result.

These end-to-end tests are driven by a sequence of actions logging a corresponding sequence of absolute URLs, delta-URLs, and shots. Then using the e2e_specg.js utility the log0 file is transformed into an e2e_spec file, specified by name in config.e2e_spec in index.html for the performance, which exactly tests the logged performance in the live production system itself, the most stringent and appropriate testing possible. Any production, scene, vignette or action can be logged and an e2e-test derived from the log0 of the performance. This easy generation and running of end-to-end tests based on recorded behavior assures precise media coverage of the subject narrative, and promotes a rich array of performance tests all precisely focused and all executed in the actual live visible media performance environment.

In the initial distribution these tests are run from the Mockserver executing the e2e_spec named in the config object in the index.html for the initial production run. There is an option to run tests from a server, most likely the same server logging urls and shots, and mundane log-messages. A simple express socket.io.js server 'índex.js' is provided but a more complex and robust broadcast server is in design.

The initial state-URL of the application is given by the config object property initial_url (in index.html).
It is the initial absolute-URL on which the first test delta-URL is based. Subsequent tests have delta-URL based the previous test's absolute-URL.
```
config.initial_url: '/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-fixed:'
```


RECALL: absolute-URL gives the state of the application in terms of six ordered pairs of template:model tuples, where no model name is strictly required (if not named it is the model {}). Delta-URL names only those pairs that have changed in the overall change of application state. For example, in the first test only the shot has changed "//////shot-anim:scope0", where 'shot-anim' is the template name, and the model has either a name referring to a pre-loaded model given in config.models (for example 'shot-anim:s0') or a dynamic JSON object which is then written to the current shot 'scope' (data) and given an abstract model name such as 'scope0' to let the 'onEntry'
metastate method in app.js know not to fetch a model by name since it is already written to the shot scope. These abstract names are all of the form 'scopeK', where K is an incrementing natural number starting at 0. This is to ensure unique state-URL names. 

NOTE: The dynamic JSON object in test1 is given as the fourth term - 
``` 
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"y":-0.7854,"immediateRender":false}}]}}}}, 
```

NOTE: Any of the URL-components - scene, i3d, i2d, base, and ui could also permit the sending of dynamic JSON objects attached to the URL-component's scope at action execution, instead of simple names of models to be looked up by the Models-service using the injected config.models declared in index.html. Presently only the shot URL-component inplements dynamic JSON objects since shots are the most diverse and transitory state-change so are the most appropriate URL-component to use dynamically. However, in future any of the other URL components may be made dynamic to permit unlimited variation in scenes and scene-layers. However, since dynamically added scope objects are not persistent they cannot be re-used and cannot be re-accessed by the back and forward history of the browser. Only the fixed 'universe' of models defined and pre-loaded by config.models can be re-used by fetch-by-name and re-accessed by the browser history.  

RECALL: config.initial_url
```
config.initial_url: '/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-fixed:'
```
The URL consists only of templates in the six URL-components:<br/>
'metaweb' is the scenename - at present no scene has a model, only a template name. The scene model is reserved for future use to define data and references for music synthesis and recordings, and possibly text-to-speech dialogue and stage direction actions.<br/>
'i3d-empty' is an empty template since in this one case a procedural scene consisting of camerasphere, and a few objects, is constructed and rendered as is allowed by Camera3d.place() which initializes the 3d stage layer (z-index 1) (as Camera2d.place() does for 2d).<br/>
'i2d-reflect' is an svg-template which creates a declarative i2d svg scene with reflective graphics and vertical text in the i2d layer z-index 10) <br/>
'empty' is an empty html-css-video layer (z-index 0)<br/>
'ui-msgbg' is the standard UI template used throughout the application as the html-ui layer (z-index 100)<br/>
'shot-fixed' is the shot template corresponding to no change in shot, with the default being Camera2d looking at the svg origin (0,0) with standard axes, and Camera3d looking at the center of the camerasphere which is the world origin (0,0,0) with the camera located on the surface of the 50-unit radius camerasphere at (0,0,50). NOTE: all coordinates svg and webgl are right-handed and scaled to the current device viewport 100vwx100vh (100%x100%). NOTE also that the 2d grid shows svg coordinates for which positive-y is 'down' (opposite to webgl).



The end-to-end-test is a sequence of quadruples:
* (1) action object, 
* with expected values:
* (2) absolute state-URL, 
* (3) delta-state-URL, and
* (4) shot template:model sent or generated by the action


Here is the e2e_spec for the e2e-test example of 89 tests. Each test contains a quadruple in its own code block, 
and some tests have commentary just below the code block to illustrate system design and behavior or some other significant feature or concept.<br/><br/>


test1
```
{"t":"camera3d","f":"panflyTo","a":{"r":-0.7854,"d":3}},
"/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-anim:scope0",
"//////shot-anim:scope0",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"y":-0.7854,"immediateRender":false}}]}}}},
```
Recall that all actions consist of a target object 't', a function 'f' on that target, and an arguments object 'a'. In test1 the Camera3d is instructed to pan ccw to argument angle r = -0.7854 radians (PI/4.0). All animations can either be 'fly' which means animation over the given duration argument 'd'= 3 seconds, or 'cut' which implies the duration is 0 seconds - camera cut to the given angle. In addition an animation can be 'To' as in this case which means the (angle) value given is the absolute end value in the 'tween', or 'By' which implies that the tween is relative, i.e. from the present value to the present value plus the given argument. All animations except css3D animations are achieved by declaratively preparing a shot for the Greensock animation system (GSAP). That shot for test1 is the fourth element in the quadruple. The declarative nature of the shot as applied to the GSAP TimelineMax system would require a large text to explain exhaustively. However, in this case, delta is the attribute in the scope where animations are referenced for the GSAP TimelineMax system. The properties setting the timeline itself are given by the 'p' attribute of the 'timeline', and the objects for which tweens are applied are defined in the 'actors' object, with each actor given an array of tweens (in this case one) and the specific named parameters to guide the tween. Later we will see that actoins can de designated to be executed on various GSAP events such as 'timeline-start' or 'timeline-finish', etc. <br/><br/>
It is very significant to note that the action on Camera3d when executed generates a dynamic JSON shot - the fourth quadruple element. However, the state-URL components (absolute and delta) are composed of a template 'shot-anim' to indicate it uses a dynamic JSON model, and the JSON shot model which is simply referred to as 'scopeK' - in this test1 case, 'scope0'. This is to indicate that the name is not a pre-loaded model in config.models which should be fetched by the Models service, but instead, the full JSON shot-object is written to shot-scope when the action is executed by narrative.exec(). The name 'scopeK' is recognized by the metastate change function of app.js 'app.onEntry' (case shot) so that it will not fetch a model from the Models service. As time proceeds an index is incremented by narrative so each dynamic model will have a unique name 'scopeK' where K is the incremented index. This incremented index is needed to provide a unique state name for the shot. Recall that any change in any URL-component of the state-URL will cause a state change in the application, and therefore must have a unique absolute and delta URL.<br/><br/>
Finally note that Camera3d pan and tilt move the three.js Camera, and NOT the camerasphere on which the Camera3d is mounted (along with the key, fill and back lights). Therefore pan and tilt will reveal different views of a visible camerasphere. Note also, that the camerasphere can be hidden at any time by un-checking the 'csphere' UI radio button, or by sending an action to do the same thing (which also un-checks the radio button). Note also that all lights can be similarly turned on-off, as well as all UI components - more below <br/><br/>

test2
```
{"t":"camera3d","f":"lookAt"},
"/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-fixed:scope1",
"//////shot-fixed:scope1",
{"delta-t":"camera3d","f":"lookAt","a":{}},
```
Camera3d.lookAt with no arguments points the camera lens at the center of the camerasphere. If supplied with an actor string id it points to the actor geometry, and if supplied with a coordinate 3-array it points to the that world coordinate. <br/><br/>

test3
```
{"t":"camera3d","f":"panflyTo","a":{"r":-0.7854,"d":3}},
"/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-anim:scope2",
"//////shot-anim:scope2",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"y":-0.7854,"immediateRender":false}}]}}}},
```
This test repeats test1 but tests for unique absolute-URL and delta-URL.<br/>
NOTE: the dynamic shot template:model has incremented index in the model ('shot-anim:scope2' in test3 as opposed to 'shot-anim:scope0' in test1) to ensure differentiation from any other state which only modifies shot (delta-URL = "//////shot-anim:scopeK") <br/><br/>

test4
```
{"t":"camera3d","f":"home","a":{"d":3}},
"/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-anim:scope3",
"//////shot-anim:scope3",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:position":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:scale":[{"dur":3,"p":{"x":1,"y":1,"z":1,"immediateRender":false}}],"i3d:csphere:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"scale":1,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```
Camera3d.home normalizes all camera3d-camerasphere and camera2d plane and zoom-plane properties to default values. The return to defaults is achieved by a set of animations with duration 3 seconds - the actors in the animations are 'i3d:camera:rotation' (pan, tilt, [roll]), 'i3d:csphere:position' (dolly) , 'i3d:csphere:scale' (zoom), 'i3d:csphere:rotation' (pitch, yaw, roll), 'i2d:plane' (2d dolly), 'i2d:zoom_plane' (2d roll and zoom). Each actor has an array of tween objects - in all cases one - which gives duration 'd' and properties 'p' to be tweened to the given values - exp. for i3d:csphere:rotation 'x':0, 'y':0, 'z':0 forces tweens 'To' (absolute final value) pitch = 0, yaw=0, and roll=0 respectively. <br/><br/>
NOTE: The GSAP property 'immediateRender' MUST be set to false to prevent immediate execution of the animation. All system animations are generated and set in the action execution, but the animation itself runs later in the event handler for $stateChangeSuccess - the event that signals that all URL-components have been updated and-or replaced and are visible and ready for animation. <br/><br/>  

test5
```
{"t":"camera3d","f":"panflyTo","a":{"r":0,"d":3}},
"/metaweb:/i3d-empty:/i2d-reflect:/empty:/ui-msgbg:/shot-anim:scope4",
"//////shot-anim:scope4",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"y":0,"immediateRender":false}}]}}}},
```


test6
```
{"t":"narrative","f":"change_scene","a":"a"},
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-fixed:",
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube//shot-fixed:",
{},
```
narrative.change_scene is the same function run by the heads-up UI scene radio button event-handlers and takes the name of a scene which is specified in config.scenes in index.html. For example config.scenes.a is given by the following which corresponds exactly to the absolute-URL expected in test6: 
```
config.scenes = {
      // ...
      a: { scene: "a:",                          // scenename
                 i3d: "i3d-simple:simple_green", // i3d
                 i2d: "i2d-scene:disks0",        // i2d
                 base: "base-skycube:test_cube", // base - css3d (overrides GSAP)
                 ui: "ui-msgbg:",                // ui - standard
                 shot: "shot-fixed:"},           // shot - default
      // ...
}
```
narrative.change_scene calculates the absolute-URL and delta-URL and stores them  in a 'stateObj'. In addition, each state-change has a frame associated with it which is used to manage the back browser button event. Then the delta-URL is sent to narrative.change_state which stores the stateObj along with some additional information in the browser history indexed by the absolute-URL, and changes the address bar URL via a call to the angular service $location.url. The url change triggers a call to the one 'metastate declared by the angular-ui $stateProvider configured in app.js. The new url is parsed according to the pattern defined in the stateConfig object:<br/>
' url: '^/{scene}/{i3d}/{i2d}/{base}/{ui}/{shot}', <br/><br/>

The change of metastate url corresponds to one of sixty-three possible changes of state corresponding to the subset of URL-components which have changed (i.e. are in the delta-URL). NOTE:The sixty fourth state is no-change, which fails to trigger a state change. The state change calls the 'onEntry' method of stateConfig. The non-empty URL-components of delta-URL are trapped by a switch-case network. Each non-empty URL-component has a template:model tuple. The template is fetched fro the pre-loaded $templateCache, and the model, if non-empty, is fetched by name in a call to the Models service into which the config.models object has been injected. <br/>
Here is an example: <br/>
``` 
              case 'i3d':

                // fetch the template_view from the cache
                template_view = metastate.cache.get(`${template}.svg`);

                // make model available on narrative component scope 
                scope.i3d = metastate.Models.get('i3d', template, model) || {};

                // change i3d template_view and webgl scene
                // * NOTE: optionally can pass in procedurally created scene
                Camera3d.changeTemplateScene(template);

                // replace content of '#i3d' template-view container with the
                // template_view fetched from the cache
                $("#i3d").html(template_view);

                // compile the template_view and all contained directives
                // using the model (which is attached at scope.i3d)
                metastate.compile($("#i3d").contents())(scope);
                break;
```
The template and model, placed on the URL-componet's scope, are 'compiled'<br/> 
metastate.compile($("#i3d").contents())(scope);<br/>
into the DOM at the specified ui-view layer for i3d $("#i3d").html(template_view). <br/>
The compilation also then triggers the running of the i3d-<form>-directive which uses the pre-link phase to create the three.js procedural code and attach the new three.js actor in the scene, and register the actor by id with Camera3d.actors, a service method to fetch actor references by id. Note that it is necessary to do the webgl creation in the pre-link because the pre-link runs root to leaf in any composite collection of nodes (in a metaform tree actor for example) so nodes will be added in correct tree direction (simple link runs leaf to root so cannot correctly add children to parents, etc.). <br/><br/>

It is probably necessary to read source code to fully understand the functioning of the metastate change, but hopefully the cursory explanation above will provide valuable insights able to guide perusal - also the code is commented and those comments available either in source or in 'docco' documents either available or easily  re-created in a cloned repo by running 'gulp docco' (see the gulp_task_list.txt and/or the gulpfile.js)<br/><br/>

Here is a slice of source from the app.js declaration of the metastate stateConfig talked about above:<br/>
```
    // $stateProvider<br>
    // association of templates and models with the six components of application
    // state:<br>
    // * scene
    // * i3d
    // * i2d
    // * base(html/css)
    // * ui(html)
    // * shot(cinematography, animation and generative dynamics)<br>
    //
    // * NOTE: url has form: {scene}/{i3d}/{i2d}/{base}/{ui}/{shot} where each
    //   component is a template-model pair<br><br>
    //
    // * NOTE: initial unnamed state has the following implicit properties:
    // ```.state('', {
    //   url: '^',
    //   template: 'index.html',
    //   abstract: true
    // })```
    //
    // * NOTE: templateUrl takes one preset param stateParams - not injected
    //
    // * NOTE: ```metastate.onEnter``` will only be called during the first and all
    //   subsequent url changes, and not during the initial rendering of index.html<br>
    //   thus a reference to narrative component-controller will be available from 
    //   Mediator for each state-change - critical because all models are placed
    //   on the parent narrative scope.<br>
    var metastate = {
      url: '^/{scene}/{i3d}/{i2d}/{base}/{ui}/{shot}',
      onEnter: () => {
        var delta_params = metastate.stateObj.delta_params,
            scope,
            name,
            tuple,
            template,
            model,
            template_view,
            shot,
            Camera3d,
            narrative,
            node;    // named node(s) in shot model
```
<br/>
Returning now to the visual performance of test6, scene 'a' is the initial state 'scene' which will then be modified by a sequence of shots ('a0', 'a1', 'a2') in tests 7-9. Scene 'a' of test6 has an i3d model 'simple_green.js' which creates a camerasphere wireframe in green, 3d axes placed at the webgl world origin, and one three.js texture-mapped cube 'cube0' with given size and positioned by a transform with translation 't', euler-rotation 'e' and scale 's', which will be the initial parent of a future graft by a subsequent shot. 
Initially it has no children.
Here is 'simple_green.js':
```
var simple_green = {
          actors: {          // directive attributes
            camerasphere: { // name camerasphere 'csphere'!
              csphere: {form: {r:50.0,visible:true,wireframe:true,transparent:true, 
                          opacity:1.0, color:"green" },
                        transform:{t:[0.0,0.0,0.0]},
                        children:{}}
            },

            axes: {
              axes0: {form: {length:3000.0}}
            },
            cubes: {
              cube0: {form: {type: "'cube.i3d'",
                             textureurl:"./images/sky.jpg",
                             w:10.0, h:10.0, d:10.0},
                      transform: { t: [0.0,25.0,0.0],
                                   e: [0.0,0.785,0.0],
                                   s: [0.5,1.0,0.5]},
                      children:{}//children
              }//cube0
            }//cubes
          }//actors
};//simple-green
```
<br/><br/>

test7
```
{"t":"narrative","f":"change_scene","a":"a0"},
"/a0:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-graft:scope6",
"/a0://///shot-graft:scope6",
{"delta":{"timeline":{"p":{"repeat":0},"actors":{"i3d:cube0:scale":[{"dur":10,"p":{"x":0.5,"y":0.5,"z":0.5}}]}},"branches":{"cube0":{"children":{"cube0_2":{"form":{"type":"'cube.i3d'","x":0,"y":0,"z":0,"textureurl":"./images/sky.jpg","w":5,"h":10,"d":10,"color":"blue","transparent":true,"opacity":1},"transform":{"t":[-20,-10,0],"s":[0.01,0.01,0.01]},"children":{}},"cube0_3":{"form":{"type":"'cube.i3d'","x":0,"y":-20,"z":0,"textureurl":"sky_jpg","w":5,"h":10,"d":10,"color":"blue","transparent":true,"opacity":1},"transform":{"t":[20,0,0],"s":[0.01,0.01,0.01]},"children":{}}}}}}},
```
The next test (test7) sends an action which changes scene to 'a0' which differs form the previous scene 'a' by a pre-loaded JSON camera-shot ('growa0json' - see config.scenes 'a0' shot URL-component, and the models for template 'shot-graft') which exists in config.models, but can be seen in the expected shot fourth test member of the quadruple. The shot loaded to the shot scope and re-named 'shot-graft:scope6' adds grafted child cubes 'cube0_2' and 'cube0_3', each scaled to 0, to cube0'. Subsequent shots (and tests) animate the scale of the grafted actors to give an illusion of growing branches on the scene tree. The graft is implemented by declaring 'cube0' as a 'branch' (shot.delta.branches), i.e. parent for grafting. Many actors could be declared as branches if present, and arbitrarily many children added to each. The second property of shot.delta is 'timeline' which as before adds a GSAP animation executed at $stateChangeSuccess. In this case the animation animates the scale of the parent 'cube0' over 10 seconds, reducing its y-height and z-depth by 0.5 <br/><br/>

test8
```
{"t":"narrative","f":"change_scene","a":"a1"},
"/a1:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-graft:scope7",
"/a1://///shot-graft:scope7",
{"delta":{"timeline":{"p":{"repeat":0},"actors":{"i3d:cube0_2:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}],"i3d:cube0_3:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}]}},"branches":{"cube0_2":{"children":{"s0_2_0":{"form":{"type":"'sphere.i3d'","r":5,"color":"blue","transparent":true,"opacity":0.8},"transform":{"e":[0,-0.785,0],"t":[-10,-10,0],"s":[0.01,0.01,0.01]},"children":{}},"s0_2_1":{"form":{"type":"'sphere.i3d'","r":5,"color":"blue","transparent":true,"opacity":0.8},"transform":{"e":[0,0.785,0],"t":[10,10,0],"s":[0.01,0.01,0.01]},"children":{}}}}}}},
```
The next test (test8) sends an action which changes scene to 'a1' which differs form the previous scene 'a0' by a pre-loaded JSON camera-shot ('growa1json' - see config.scenes 'a1' shot URL-component, and the models for template 'shot-graft') which exists in config.models, but can be seen in the expected shot fourth test member of the quadruple. The shot loaded to the shot scope and re-named 'shot-graft:scope7' adds grafted child spheres 's0_2_0' and 's0_2_1', each scaled to 0, to cube0_2'. Subsequent shots (and tests) animate the scale of the grafted actors to give an illusion of growing branches on the scene tree. The graft is implemented by declaring 'cube0_2' as a 'branch' (shot.delta.branches), i.e. parent for grafting. The second property of shot.delta is 'timeline' which as before adds a GSAP animation executed at $stateChangeSuccess. In this case the animation animates the scales of the grafted children of 'cube0', 'cube_0_2' and 'cube_0_3', over 10 seconds, growing their scales from (0,0,0) to (1,1,1) <br/><br/>

test9
```
{"t":"narrative","f":"change_scene","a":"a2"},
"/a2:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-graft:scope8",
"/a2://///shot-graft:scope8",
{"delta":{"timeline":{"p":{"repeat":0},"actors":{"i3d:s0_2_0:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}],"i3d:s0_2_1:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}]}},"branches":{}}},
```
The next test (test9) sends an action which changes scene to 'a2' which differs form the previous scene 'a1' by a pre-loaded JSON camera-shot ('growa2json' - see config.scenes 'a2' shot URL-component, and the models for template 'shot-graft') which exists in config.models, but can be seen in the expected shot fourth test member of the quadruple. The shot loaded to the shot scope and re-named 'shot-graft:scope8' adds a GSAP animation executed at $stateChangeSuccess. In this case the animation animates the scales of the grafted children of 'cube0_2', 's0_0_2' and 's0_0_3', over 10 seconds, growing their scales from (0,0,0) to (1,1,1), as if growing on the scene tree <br/><br/>

test10
```
{"t":"camera3d","f":"dollyflyTo","a":{"x":10,"y":10,"z":-20,"d":4}},
"/a2:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-anim:scope9",
"//////shot-anim:scope9",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:position":[{"dur":4,"p":{"x":10,"y":10,"z":-20,"immediateRender":false}}]}}}},
```
This test animates the camerasphere, still looking at scene 'a2', to dolly from its previous position (0,0,0)
to (10,10,-20) over 4 seconds.

test11
```
{"t":"narrative","f":"change_scene","a":"payments"},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:",
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black://shot-fixed:",
{},
```
Following from the absolute-URL (line 2) this scene is has a phong-material head model and sphere so that its appearance is affected by the key, fill and back lights in lights apparatus attached to the camersphere (along with the webgl-three.js perspective camera with fov=90 degrees and z-distance 50 from the origin - creating the default 100 unit coordinate space for the device viewport.  Further, the i2d is empty, and the base is a black background. It is an ideal media environment to view the effects of each light. It is beyond the scope of this documentation to explain lighting theory, but the standard key-fill-back apparatus implements a classic lighting model with the key (gold) strongest and illuminating the main features, the fill (blue) place approximately across the camera view vector but at different intensity and height, and the back light (white) placed slightly behind to bring out modelling details. The effect of the lighting is to make the 3d objects gain 3D volume and presence.

test12
```
{"t":"camera3d","f":"toggle_csphere","a":{"val":false}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope11",
"//////shot-fixed:scope11",
{"delta-t":"camera3d","f":"toggle_csphere","a":false},
```
Turns off the camerasphere wireframe.

test13
```
{"t":"camera3d","f":"toggle_csphere","a":{"val":true}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope12",
"//////shot-fixed:scope12",
{"delta-t":"camera3d","f":"toggle_csphere","a":true},
```
Turns on the camerasphere wireframe.

test14
```
{"t":"camera3d","f":"toggle_light","a":{"name":"key","val":false}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope13",
"//////shot-fixed:scope13",
{"delta-t":"camera3d","f":"toggle_light","a":{"name":"key","val":false}},
```
Turns off the key light (notice the effect).

test15
```
{"t":"camera3d","f":"toggle_light","a":{"name":"fill","val":false}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope14",
"//////shot-fixed:scope14",
{"delta-t":"camera3d","f":"toggle_light","a":{"name":"fill","val":false}},
```
Turns on the key light (notice the effect).

test16
```
{"t":"camera3d","f":"toggle_light","a":{"name":"back","val":false}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope15",
"//////shot-fixed:scope15",
{"delta-t":"camera3d","f":"toggle_light","a":{"name":"back","val":false}},
```
Turns off the fill light (notice the effect).


test17
```
{"t":"camera3d","f":"toggle_light","a":{"name":"key","val":true}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope16",
"//////shot-fixed:scope16",
{"delta-t":"camera3d","f":"toggle_light","a":{"name":"key","val":true}},
```
Turns on the fill light (notice the effect).

test18
```
{"t":"camera3d","f":"toggle_light","a":{"name":"fill","val":true}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope17",
"//////shot-fixed:scope17",
{"delta-t":"camera3d","f":"toggle_light","a":{"name":"fill","val":true}},
```
Turns off the back light (notice the effect).

test19
```
{"t":"camera3d","f":"toggle_light","a":{"name":"back","val":true}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:scope18",
"//////shot-fixed:scope18",
{"delta-t":"camera3d","f":"toggle_light","a":{"name":"back","val":true}},
```
Turns on the back light (notice the effect).


test20
```
{"t":"narrative","f":"change_scene","a":"a"},
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-fixed:",
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube//shot-fixed:",
{},
```
Change to scene 'a' - same as test6 - the next tests (tests 21-23) are identical in visual effect to tests 7-9 but instead of using pre-loaded JSON shots by name, the shots are provided dynamically - as if sent by a studio broadcast server. They are fully visible in the action argument 'a'. Of course the numeric and visual result is the same but the code path is very different. Dynamic shots are actions on narrative.shot, followed by narrative.change_shot, the effect of wich is to load the dynamic shot into the shot scope and give a simple 'scopeK' name to the loaded shot model. Finally, as before, narrative.change_state is called.

test21
```
{"t":"narrative","f":"shot","a":"shot-graft:{\"delta\":{\"timeline\":{\"p\":{\"repeat\":0},\"actors\":{\"i3d:cube0:scale\":[{\"dur\":10,\"p\":{\"x\":0.5,\"y\":0.5,\"z\":0.5}}]}},\"branches\":{\"cube0\":{\"children\":{\"cube0_2\":{\"form\":{\"type\":\"'cube.i3d'\",\"x\":0,\"y\":0,\"z\":0,\"textureurl\":\"./images/sky.jpg\",\"w\":5,\"h\":10,\"d\":10,\"color\":\"blue\",\"transparent\":true,\"opacity\":1},\"transform\":{\"t\":[-20,-10,0],\"s\":[0.01,0.01,0.01]},\"children\":{}},\"cube0_3\":{\"form\":{\"type\":\"'cube.i3d'\",\"x\":0,\"y\":-20,\"z\":0,\"textureurl\":\"sky_jpg\",\"w\":5,\"h\":10,\"d\":10,\"color\":\"blue\",\"transparent\":true,\"opacity\":1},\"transform\":{\"t\":[20,0,0],\"s\":[0.01,0.01,0.01]},\"children\":{}}}}}}}"},
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-graft:scope20",
"//////shot-graft:scope20",
{"delta":{"timeline":{"p":{"repeat":0},"actors":{"i3d:cube0:scale":[{"dur":10,"p":{"x":0.5,"y":0.5,"z":0.5}}]}},"branches":{"cube0":{"children":{"cube0_2":{"form":{"type":"'cube.i3d'","x":0,"y":0,"z":0,"textureurl":"./images/sky.jpg","w":5,"h":10,"d":10,"color":"blue","transparent":true,"opacity":1},"transform":{"t":[-20,-10,0],"s":[0.01,0.01,0.01]},"children":{}},"cube0_3":{"form":{"type":"'cube.i3d'","x":0,"y":-20,"z":0,"textureurl":"sky_jpg","w":5,"h":10,"d":10,"color":"blue","transparent":true,"opacity":1},"transform":{"t":[20,0,0],"s":[0.01,0.01,0.01]},"children":{}}}}}}},
```


test22
```
{"t":"narrative","f":"shot","a":"shot-graft:{\"delta\":{\"timeline\":{\"p\":{\"repeat\":0},\"actors\":{\"i3d:cube0_2:scale\":[{\"dur\":10,\"p\":{\"x\":1,\"y\":1,\"z\":1}}],\"i3d:cube0_3:scale\":[{\"dur\":10,\"p\":{\"x\":1,\"y\":1,\"z\":1}}]}},\"branches\":{\"cube0_2\":{\"children\":{\"s0_2_0\":{\"form\":{\"type\":\"'sphere.i3d'\",\"r\":5,\"color\":\"blue\",\"transparent\":true,\"opacity\":0.8},\"transform\":{\"e\":[0,-0.785,0],\"t\":[-10,-10,0],\"s\":[0.01,0.01,0.01]},\"children\":{}},\"s0_2_1\":{\"form\":{\"type\":\"'sphere.i3d'\",\"r\":5,\"color\":\"blue\",\"transparent\":true,\"opacity\":0.8},\"transform\":{\"e\":[0,0.785,0],\"t\":[10,10,0],\"s\":[0.01,0.01,0.01]},\"children\":{}}}}}}}"},
"//////shot-graft:scope21",
{"delta":{"timeline":{"p":{"repeat":0},"actors":{"i3d:cube0_2:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}],"i3d:cube0_3:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}]}},"branches":{"cube0_2":{"children":{"s0_2_0":{"form":{"type":"'sphere.i3d'","r":5,"color":"blue","transparent":true,"opacity":0.8},"transform":{"e":[0,-0.785,0],"t":[-10,-10,0],"s":[0.01,0.01,0.01]},"children":{}},"s0_2_1":{"form":{"type":"'sphere.i3d'","r":5,"color":"blue","transparent":true,"opacity":0.8},"transform":{"e":[0,0.785,0],"t":[10,10,0],"s":[0.01,0.01,0.01]},"children":{}}}}}}},
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-graft:scope21",
```


test23
```
{"t":"narrative","f":"shot","a":"shot-graft:{\"delta\":{\"timeline\":{\"p\":{\"repeat\":0},\"actors\":{\"i3d:s0_2_0:scale\":[{\"dur\":10,\"p\":{\"x\":1,\"y\":1,\"z\":1}}],\"i3d:s0_2_1:scale\":[{\"dur\":10,\"p\":{\"x\":1,\"y\":1,\"z\":1}}]}},\"branches\":{}}}"},
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-graft:scope22",
"//////shot-graft:scope22",
{"delta":{"timeline":{"p":{"repeat":0},"actors":{"i3d:s0_2_0:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}],"i3d:s0_2_1:scale":[{"dur":10,"p":{"x":1,"y":1,"z":1}}]}},"branches":{}}},
```


test24
```
{"t":"camera3d","f":"panflyTo","a":{"r":0.7854,"d":4}},
"/a:/i3d-simple:simple_green/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-anim:scope23",
"//////shot-anim:scope23",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"y":0.7854,"immediateRender":false}}]}}}},
```


test25
```
{"t":"narrative","f":"change_scene","a":"footprint"},
"/footprint:/i3d-scene:scene1/i2d-empty:/escher:/ui-msgbg:/shot-fixed:",
"/footprint:/i3d-scene:scene1/i2d-empty:/escher://shot-fixed:",
{},
```
Change scene to 'footprint' - the i3d component contains many 'billboards' - webgl quads with texture-mapped images. The purpose of the next tests is to show the efficiency and flexibility of using images in i3D. see test28 in particular.

test26
```
{"t":"camera3d","f":"panflyTo","a":{"r":0.7854,"d":4}},
"/footprint:/i3d-scene:scene1/i2d-empty:/escher:/ui-msgbg:/shot-anim:scope25",
"//////shot-anim:scope25",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"y":0.7854,"immediateRender":false}}]}}}},
```


test27
```
{"t":"camera3d","f":"tiltflyTo","a":{"r":0.7854,"d":4}},
"/footprint:/i3d-scene:scene1/i2d-empty:/escher:/ui-msgbg:/shot-anim:scope26",
"//////shot-anim:scope26",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"x":0.7854,"immediateRender":false}}]}}}},
```


test28
```
{"t":"camera3d","f":"billboardsFaceCamera"},
"/footprint:/i3d-scene:scene1/i2d-empty:/escher:/ui-msgbg:/shot-fixed:scope27",
"//////shot-fixed:scope27",
{"delta-t":"camera3d","f":"billboardsFaceCamera"},
```
The action 'Camera3d.billboardsFaceCamera' is fairly self-explanatory - wherever the camera moves all the billboards orient themselves so that they are orthogonal to the ray from the camera lens to the center of the image quad.

test29
```
{"t":"camera3d","f":"tiltflyBy","a":{"r":-0.7854,"d":4}},
"//////shot-anim:scope28",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"x":0,"immediateRender":false}}]}}}},
"/footprint:/i3d-scene:scene1/i2d-empty:/escher:/ui-msgbg:/shot-anim:scope28",
```


test30
```
{"t":"camera3d","f":"panflyBy","a":{"r":-0.7854,"d":4}},
"/footprint:/i3d-scene:scene1/i2d-empty:/escher:/ui-msgbg:/shot-anim:scope29",
"//////shot-anim:scope29",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"y":0,"immediateRender":false}}]}}}},
```


test31
```
{"t":"narrative","f":"change_scene","a":"circle"},
"/circle:/i3d-simple:simple_red/i2d-scene:disks0/base-skycube:test_cube/ui-msgbg:/shot-graft:a0",
"/circle:/i3d-simple:simple_red/i2d-scene:disks0/base-skycube:test_cube//shot-graft:a0",
{"delta":{"timeline":[{"id":"cube0_1","dur":10,"p":{"scale":[1,1,1]},"delay":2}],"branches":{"cube0":{"children":{"cube0_2":{"form":{"type":"'cube.i3d'","x":0,"y":0,"z":0,"textureurl":"./images/sky.jpg","w":20,"h":20,"d":20,"color":"blue","transparent":true,"opacity":1},"transform":{"t":[-20,-10,0],"s":[0.25,1,0.25]},"children":{}},"cube0_3":{"form":{"type":"'cube.i3d'","x":0,"y":-20,"z":0,"textureurl":"sky_jpg","w":20,"h":40,"d":20,"color":"blue","transparent":true,"opacity":1},"transform":{"t":[20,0,0],"s":[0.5,1,0.5]},"children":{}}}}}}},
```
Changes scene to 'circle'. The intention of the next few test is to show that individual subsets of the media layers composition can be changed while maintaining a constant 'background' of the other URL-components. maintaining a multiple media layered stage with independently modifiable layers is non-trivial.

test32
```
{"t":"narrative","f":"change_state","a":"/circle:/i3d-simple:simple_red/i2d-scene:mf2d0/base-skycube:test_cube/ui-msgbg:/shot-fixed:"},
"/circle:/i3d-simple:simple_red/i2d-scene:mf2d0/base-skycube:test_cube/ui-msgbg:/shot-fixed:",
"///i2d-scene:mf2d0///shot-fixed:",
{},
```
test32 changes the i2d layer only, from 'i2d-scene:disks0' to 'i2d-scene:mf2d0', and maintains all other layers. 

test33
```
{"t":"narrative","f":"change_scene","a":"stocks"},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:defsuse0/grid:/ui-msgbg:/shot-fixed:",
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:defsuse0/grid://",
{},
```
change scene to 'stocks' - see index.html config.scenes 'stocks'.

test34
```
{"t":"narrative","f":"change_state","a":"///i2d-scene:mf2d0///shot-fixed:"},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-fixed:",
"///i2d-scene:mf2d0///",
{},
```
test34 changes the i2d layer from 'i2d-scene:defsuse0' to 'i2d-scene:mf2d0' and maintains all other layers.

test35
```
{"t":"camera3d","f":"panflyBy","a":{"r":-0.7854,"d":4}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope34",
"//////shot-anim:scope34",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"y":-0.7854,"immediateRender":false}}]}}}},
```
test35 animates a camera pan by -PI/4 over 4 seconds


test36
```
{"t":"camera2d","f":"zoomflyBy","a":{"s":0.9,"d":3}},
"//////shot-anim:scope35",
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope35",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:zoom_plane":[{"dur":3,"p":{"scale":0.9,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```
tests 36-45 are Camera2d tests which use the same terminology as Camera3d tests - <action>-<fly or cut>-<to or by> as Camera3d tests explained in detail. The key to understanding Camera2d is that its actions are achieved by relative movements of 2D-plane svg 'g'-element '#plane' for dollying. and the child 2D-plane svg 'g'-element '#zoom_plane' for zoom and roll. 

test37
```
{"t":"camera2d","f":"zoomflyTo","a":{"s":2,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope36",
"//////shot-anim:scope36",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:zoom_plane":[{"dur":3,"p":{"scale":2,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test38
```
{"t":"camera2d","f":"zoomflyTo","a":{"s":0.5,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope37",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:zoom_plane":[{"dur":3,"p":{"scale":0.5,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
"//////shot-anim:scope37",
```


test39
```
{"t":"camera2d","f":"dollyflyTo","a":{"x":20,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope38",
"//////shot-anim:scope38",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:plane":[{"dur":3,"p":{"x":20,"y":0,"immediateRender":false}}]}}}},
```


test40
```
{"t":"camera2d","f":"center","a":{"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope39",
"//////shot-anim:scope39",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test41
```
{"t":"camera2d","f":"home","a":{"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope40",
"//////shot-anim:scope40",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"scale":1,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test42
```
{"t":"camera2d","f":"rollflyTo","a":{"r":-90,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope41",
"//////shot-anim:scope41",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:zoom_plane":[{"dur":3,"p":{"rotation":-90,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test43
```
{"t":"camera2d","f":"rollflyBy","a":{"r":45,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope42",
"//////shot-anim:scope42",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:zoom_plane":[{"dur":3,"p":{"rotation":-45,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test44
```
{"t":"camera2d","f":"rollflyBy","a":{"r":45,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope43",
"//////shot-anim:scope43",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test45
```
{"t":"camera2d","f":"dollyflyTo","a":{"x":20,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope44",
"//////shot-anim:scope44",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:plane":[{"dur":3,"p":{"x":20,"y":0,"immediateRender":false}}]}}}},
```


test46
```
{"t":"camera2d","f":"dollyflyTo","a":{"y":20,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope45",
"//////shot-anim:scope45",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:plane":[{"dur":3,"p":{"x":20,"y":-20,"immediateRender":false}}]}}}},
```


test47
```
{"t":"camera2d","f":"dollyflyTo","a":{"x":0,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope46",
"//////shot-anim:scope46",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:plane":[{"dur":3,"p":{"x":0,"y":-20,"immediateRender":false}}]}}}},
```


test48
```
{"t":"camera2d","f":"dollyflyTo","a":{"y":-40,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope47",
"//////shot-anim:scope47",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:plane":[{"dur":3,"p":{"x":0,"y":40,"immediateRender":false}}]}}}},
```


test49
```
{"t":"camera2d","f":"dollyflyTo","a":{"x":20,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope48",
"//////shot-anim:scope48",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:plane":[{"dur":3,"p":{"x":20,"y":40,"immediateRender":false}}]}}}},
```


test50
```
{"t":"camera2d","f":"dollyflyTo","a":{"x":0,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope49",
"//////shot-anim:scope49",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0,"tweens":[]},"actors":{"i2d:plane":[{"dur":3,"p":{"x":0,"y":40,"immediateRender":false}}]}}}},
```


test51
```
{"t":"camera3d","f":"tiltflyTo","a":{"r":-0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope50",
"//////shot-anim:scope50",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":-0.7854,"immediateRender":false}}]}}}},
```


test52
```
{"t":"camera3d","f":"panflyTo","a":{"r":-0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope51",
"//////shot-anim:scope51",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"y":-0.7854,"immediateRender":false}}]}}}},
```


test53
```
{"t":"camera3d","f":"lookAt"},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-fixed:scope52",
{"delta-t":"camera3d","f":"lookAt","a":{}},
"//////shot-fixed:scope52",
```


test54
```
{"t":"camera3d","f":"dollyflyTo","a":{"x":20,"y":0,"z":0,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope53",
"//////shot-anim:scope53",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:position":[{"dur":3,"p":{"x":20,"y":0,"z":0,"immediateRender":false}}]}}}},
```


test55
```
{"t":"camera3d","f":"zoomflyTo","a":{"s":0.5,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope54",
"//////shot-anim:scope54",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:scale":[{"dur":3,"p":{"x":0.5,"y":0.5,"z":0.5,"immediateRender":false}}]}}}},
```


test56
```
{"t":"camera3d","f":"zoomflyTo","a":{"s":2,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope55",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:scale":[{"dur":3,"p":{"x":2,"y":2,"z":2,"immediateRender":false}}]}}}},
"//////shot-anim:scope55",
```


test57
```
{"t":"camera3d","f":"dollyflyTo","a":{"x":20,"y":20,"z":-20,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope56",
"//////shot-anim:scope56",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:position":[{"dur":3,"p":{"x":20,"y":20,"z":-20,"immediateRender":false}}]}}}},
```


test58
```
{"t":"camera3d","f":"zoomflyTo","a":{"s":0.5,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope57",
"//////shot-anim:scope57",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:scale":[{"dur":3,"p":{"x":0.5,"y":0.5,"z":0.5,"immediateRender":false}}]}}}},
```


test59
```
{"t":"camera3d","f":"center","a":{"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope58",
"//////shot-anim:scope58",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:position":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test60
```
{"t":"camera3d","f":"home","a":{"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope59",
"//////shot-anim:scope59",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:position":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:scale":[{"dur":3,"p":{"x":1,"y":1,"z":1,"immediateRender":false}}],"i3d:csphere:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"scale":1,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test61
```
{"t":"camera3d","f":"panflyBy","a":{"r":0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope60",
"//////shot-anim:scope60",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"y":0.7854,"immediateRender":false}}]}}}},
```


test62
```
{"t":"camera3d","f":"tiltflyBy","a":{"r":0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope61",
"//////shot-anim:scope61",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0.7854,"immediateRender":false}}]}}}},
```


test63
```
{"t":"camera3d","f":"lookAt"},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-fixed:scope62",
"//////shot-fixed:scope62",
{"delta-t":"camera3d","f":"lookAt","a":{}},
```


test64
```
{"t":"camera3d","f":"rollflyTo","a":{"r":-1.57,"d":4}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope63",
"//////shot-anim:scope63",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"z":-1.57,"immediateRender":false}}]}}}},
```
tests 64-78 exercise the Camera3d GSAP-animated shots rollFlyTo and rollFlyBy, yawFlyTo and yawflyBy, pitchflyTo and pitchflyBy, dollyflyTo and zoomflyTo, as well as home and center, previously explained. 

test65
```
{"t":"camera3d","f":"rollflyBy","a":{"r":0.3927,"d":4}},
"//////shot-anim:scope64",
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope64",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"z":-1.1773,"immediateRender":false}}]}}}},
```


test66
```
{"t":"camera3d","f":"rollflyBy","a":{"r":0.3927,"d":4}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope65",
"//////shot-anim:scope65",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"z":-0.7846,"immediateRender":false}}]}}}},
```


test67
```
{"t":"camera3d","f":"center","a":{"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope66",
"//////shot-anim:scope66",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:position":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test68
```
{"t":"camera3d","f":"yawflyTo","a":{"r":1.57,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope67",
"//////shot-anim:scope67",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:rotation":[{"dur":3,"p":{"y":1.57,"immediateRender":false}}]}}}},
```


test69
```
{"t":"camera3d","f":"yawflyBy","a":{"r":-0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope68",
"//////shot-anim:scope68",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:rotation":[{"dur":3,"p":{"y":0.7846000000000001,"immediateRender":false}}]}}}},
```


test70
```
{"t":"camera3d","f":"yawflyBy","a":{"r":-0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope69",
"//////shot-anim:scope69",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:rotation":[{"dur":3,"p":{"y":-0.0007999999999999119,"immediateRender":false}}]}}}},
```


test71
```
{"t":"camera3d","f":"pitchflyTo","a":{"r":-1.57,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope70",
"//////shot-anim:scope70",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:rotation":[{"dur":3,"p":{"x":-1.57,"immediateRender":false}}]}}}},
```


test72
```
{"t":"camera3d","f":"pitchflyBy","a":{"r":0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope71",
"//////shot-anim:scope71",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:rotation":[{"dur":3,"p":{"x":-0.7846000000000001,"immediateRender":false}}]}}}},
```


test73
```
{"t":"camera3d","f":"pitchflyBy","a":{"r":0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope72",
"//////shot-anim:scope72",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:rotation":[{"dur":3,"p":{"x":0.0007999999999999119,"immediateRender":false}}]}}}},
```


test74
```
{"t":"camera3d","f":"dollyflyTo","a":{"x":20,"y":-20,"z":-30,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope73",
"//////shot-anim:scope73",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:position":[{"dur":3,"p":{"x":20,"y":-20,"z":-30,"immediateRender":false}}]}}}},
```


test75
```
{"t":"camera3d","f":"dollyflyTo","a":{"x":0,"y":0,"z":30,"d":6}},
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:position":[{"dur":6,"p":{"x":20,"y":-20,"z":30,"immediateRender":false}}]}}}},
"//////shot-anim:scope74",
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope74",
```


test76
```
{"t":"camera3d","f":"tiltflyBy","a":{"r":0.7854,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope75",
"//////shot-anim:scope75",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0.7854,"immediateRender":false}}]}}}},
```


test77
```
{"t":"camera3d","f":"zoomflyTo","a":{"s":2,"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope76",
"//////shot-anim:scope76",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:scale":[{"dur":3,"p":{"x":2,"y":2,"z":2,"immediateRender":false}}]}}}},
```


test78
```
{"t":"camera3d","f":"home","a":{"d":3}},
"/stocks:/i3d-jsonmodels:phonghead_kfb/i2d-scene:mf2d0/grid:/ui-msgbg:/shot-anim:scope77",
"//////shot-anim:scope77",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:position":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:scale":[{"dur":3,"p":{"x":1,"y":1,"z":1,"immediateRender":false}}],"i3d:csphere:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"scale":1,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test79
```
{"t":"narrative","f":"change_scene","a":"payments"},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black:/ui-msgbg:/shot-fixed:",
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-empty:/black://shot-fixed:",
{},
```
change scene to 'a'.

test80
```
{"t":"narrative","f":"change_state","a":"///i2d-scene:mf2d0///shot-fixed:"},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/black:/ui-msgbg:/shot-fixed:",
"///i2d-scene:mf2d0///",
{},
```
change only i2d URL-component from 'i2d-empty:' to 'i2d-scene:mf2d0'

test81
```
{"t":"camera3d","f":"panflyBy","a":{"r":-0.7854,"d":4}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/black:/ui-msgbg:/shot-anim:scope80",
"//////shot-anim:scope80",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"y":-0.7854,"immediateRender":false}}]}}}},
```


test82
```
{"t":"camera3d","f":"tiltflyBy","a":{"r":-0.7854,"d":4}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/black:/ui-msgbg:/shot-anim:scope81",
"//////shot-anim:scope81",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"x":-0.7854,"immediateRender":false}}]}}}},
```


test83
```
{"t":"narrative","f":"change_state","a":"////base-skycube:test_bg//"},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/base-skycube:test_bg/ui-msgbg:/shot-fixed:",
"////base-skycube:test_bg//shot-fixed:",
{},
```
change only base URL-component from 'black' to 'base-skycube:test_bg'

test84
```
{"t":"camera3d","f":"panflyTo","a":{"r":0.7854,"d":4}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/base-skycube:test_bg/ui-msgbg:/shot-anim:scope83",
"//////shot-anim:scope83",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":4,"p":{"y":0.7854,"immediateRender":false}}]}}}},
```


test85
```
{"t":"narrative","f":"change_state","a":"////base-skycube:no-anim//{}"},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/base-skycube:no-anim/ui-msgbg:/shot-fixed:",
"////base-skycube:no-anim//shot-fixed:",
{},
```
change only base URL-component from 'base-skycube:test_bg' to 'base-skycube:no-anim'


test86
```
{"t":"camera3d","f":"zoomflyBy","a":{"s":0.3,"d":4}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/base-skycube:no-anim/ui-msgbg:/shot-anim:scope85",
"//////shot-anim:scope85",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:csphere:scale":[{"dur":4,"p":{"x":0.3,"y":0.3,"z":0.3,"immediateRender":false}}]}}}},
```


test87
```
{"t":"camera3d","f":"center","a":{"d":3}},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/base-skycube:no-anim/ui-msgbg:/shot-anim:scope86",
"//////shot-anim:scope86",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:position":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```


test88
```
{"t":"camera3d","f":"home","a":{"d":3}},
"//////shot-anim:scope87",
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/base-skycube:no-anim/ui-msgbg:/shot-anim:scope87",
{"delta":{"timeline":{"p":{"paused":true,"repeat":0},"actors":{"i3d:camera:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:position":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i3d:csphere:scale":[{"dur":3,"p":{"x":1,"y":1,"z":1,"immediateRender":false}}],"i3d:csphere:rotation":[{"dur":3,"p":{"x":0,"y":0,"z":0,"immediateRender":false}}],"i2d:plane":[{"dur":3,"p":{"x":0,"y":0,"immediateRender":false}}],"i2d:zoom_plane":[{"dur":3,"p":{"rotation":0,"scale":1,"svgOrigin":"0% 0%","immediateRender":false}}]}}}},
```



test89
```
{"t":"narrative","f":"change_state","a":"////videocam://shot-fixed:"},
"/payments:/i3d-simple:phong_head_sphere_kfb/i2d-scene:mf2d0/videocam:/ui-msgbg:/shot-fixed:",
"////videocam://shot-fixed:",
{},
```
change base URL-component from 'base-skycube:no-anim' to 'videocam:'. This queries for permission to enable the device camera and sets the stage for further augmented reality composition.<br/>


```
*** e2e urls test: 89 tests  0 failures ***
*** e2e shot test: 89 tests 0 failures ***
```