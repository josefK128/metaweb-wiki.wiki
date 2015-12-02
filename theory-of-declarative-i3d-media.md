Anyone who has coded webGL or even three.js has experienced the long swaths of procedural code required to set up even a simple scene. The obvious preferred alternative known since the time of VRML has been to code declarative structures closely isomorphic to the 3D scenegraph, which is then parsed and converted to rendered i3D.

Fortunately declarative web components, in this time period, Angular.js directives, provide a way to define svg templates and corresponding JSON models, to permit a compact and elegant recursive system of declaritive i3D. 

There are two approaches - one just to identify the various i3d objects by type and declare their properties per instance. The other to define a tree of various instances which is parsed and compiled to the scene recursively in a manner referred to as 'metaforms'. Metaforms defines the procedural construction of the final form over time, and hence is a time-space recursive description of the growth of the i3d form over time.

There is a corresponding theory of rule-based generative construction of metaforms but that is orthogonal to the use of metaforms. A very early paper describing metaforms is available on i3Dmedia.org, but although the theory is similar later implementations in ruby and julia supercede the original java implementation. 

The first instance of declarative i3D is shown in the following xml svg template 'i3d-scene.svg'. Xml permits the use of custom elements which in this case correspond to lists of one or more i3d forms of varying named template types. these lists declaratively populate a scene by the association of a JSON model for each named instance of the template type. The association of named models with templates is set in the config object contained in index.html for the production. The config.models hierarchy is injected into the Models service whose role is to fetch particular named models for given i3d templates for use in the 'onEntry' method of app.js, which executes the changes corresponding to the delta-URL components driving state and media change for the production, either via UI or via actions sequence broadcast by the studio server (or Mockserver as the case may be). Models are angular 'compiled' into the DOM which activates corresponding directives which create three.js scene objects and set values from the JSON model. 

An example of an i3d template is 'i3d-scene.svg' shown below:

```
<!-- i3d-scene.svg -->
<script type="text/ng-template" id="i3d-scene.svg">

        <!-- singular - camerasphere -->
        <i3d-form i3d-template="camerasphere.i3d" ></i3d-form>

        <!-- metaforms -->
        <i3d-form i3d-template="metaforms.i3d" ></i3d-form>

        <!-- lists -->
        <i3d-form i3d-template="spheres.i3d" ></i3d-form>
        <i3d-form i3d-template="cubes.i3d" ></i3d-form> 
        <i3d-form i3d-template="tetrahedra.i3d" ></i3d-form> 
        <i3d-form i3d-template="grounds.i3d" ></i3d-form> 
        <i3d-form i3d-template="billboards.i3d" ></i3d-form> 
        <i3d-form i3d-template="ambientlights.i3d" ></i3d-form> 
        <i3d-form i3d-template="directionallights.i3d" ></i3d-form> 
        <i3d-form i3d-template="pointlights.i3d" ></i3d-form> 
        <i3d-form i3d-template="spotlights.i3d" ></i3d-form> 
        <i3d-form i3d-template="axes.i3d" ></i3d-form> 
</script>
```

One i3D type is metaforms which is parsed recursively and built by declarative angularjs svg-templates (and underlying procedural angularjs directives) to construct any i3d scenebranch of any complexity. Some simple examples will be examined in detail in the detailed e2e-test description to follow in another section. 

There is a lot to explain regarding the recursive metaforms constructions done using the svg-templates and JSON models, and the angularjs directives and their pre-link and post-link compilation of template and model in the DOM, and correspondingly in the three.js procedural scene-tree code. For now I will refer to source code until I can get time to write the deep and detailed explanation of the full declarative methodology.

The recursive rendering of a model tree starts with the two i3d-svg templates 'metaforms.i3d' for the initial parsing pass of the model, and children.i3d' for deeper depth-first parsing and rendering of model children and children of children, etc.

```
<!-- metaforms.i3d - roots of metaforms for use in index.html-->
<!-- NOTE: each metaform instance uses ng-include 'children.i3d'
           This is to recursively render children -->
<script type="text/ng-template" id="metaforms.i3d">
  <i3d:metaform ng-repeat="(id, node) in i3d.actors.metaforms" 
     id={{id}}
     <g ng-switch on="node.form.type">
       <g ng-switch-when="'tetrahedron.i3d'">
         <ng-include src="'tetrahedron.i3d'" i3d-replace>
         <ng-include src="'children.i3d'" i3d-replace></g>
       <g ng-switch-when="'cube.i3d'">
         <ng-include src="'cube.i3d'" i3d-replace>
         <ng-include src="'children.i3d'" i3d-replace></g>
       <g ng-switch-when="'sphere.i3d'">
         <ng-include src="'sphere.i3d'" i3d-replace>
         <ng-include src="'children.i3d'" i3d-replace></g>
       <g ng-switch-when="'billboard.i3d'">
         <ng-include src="'billboard.i3d'" i3d-replace>
         <ng-include src="'children.i3d'" i3d-replace></g>
       <g ng-switch-when="'ground.i3d'">
         <ng-include src="'ground.i3d'" i3d-replace>
         <ng-include src="'children.i3d'" i3d-replace></g>
       <g ng-switch-when="'axesnode.i3d'">
         <ng-include src="'axesnode.i3d'" i3d-replace>
         <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'pointlight.i3d'">
          <ng-include src="'pointlight.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'spotlight.i3d'">
          <ng-include src="'spotlight.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
       <g ng-switch-default></g>
     </g>
  </i3d:metaform> 
</script>


<!-- children.i3d - for ng-include recursion by metaforms.i3d/meteform.id -->
<!-- NOTE: each children instance uses ng-include 'children.i3d'
           This is to recursively render children -->
<!-- NOTE: children template does NOT itself create a directive and scope
     Only the node-form creates a directive so the metaform tree is as lean
     as possible -->
<script type="text/ng-template" id="children.i3d">
  <g ng-if="node.children" >
    <g ng-repeat="(id,node) in node.children"> 
      id="{{id}}" 
      <g ng-switch on="node.form.type">
        <g ng-switch-when="'tetrahedron.i3d'">
          <ng-include src="'tetrahedron.i3d'"  i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'cube.i3d'">
          <ng-include src="'cube.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'sphere.i3d'">
          <ng-include src="'sphere.i3d'"  i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'billboard.i3d'">
          <ng-include src="'billboard.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'ground.i3d'">
          <ng-include src="'ground.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'axesnode.i3d'">
          <ng-include src="'axesnode.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'pointlight.i3d'">
          <ng-include src="'pointlight.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-when="'spotlight.i3d'">
          <ng-include src="'spotlight.i3d'" i3d-replace>
          <ng-include src="'children.i3d'" i3d-replace></g>
        <g ng-switch-default></g>
      </g>
    </g>
  </g>
</script> 
```

An example of a JSON model associated with the metaforms.i3d svg angular template, part of i3d-scene.svg', and which drives the recursion, is the following 'mf0.js'. It is found in the models directory associated with the template 'i3d-scene' and consists of a tree of actors and their child actors: 

``` 
// mf0.js
var mf0 = {
          actors: {         
            camerasphere: { // name camerasphere 'csphere'!
              csphere: {form: {r:50.0,visible:true,wireframe:true,transparent:true, 
                          opacity:1.0, color:"red" },
                        transform:{t:[0.0,0.0,0.0]},
                        children:{}}
            },
            metaforms: {
              tree0: {form: { type:"'sphere.i3d'",
                          textureurl:"glad_png",
                          r:4.0, wsegments:20.0, hsegments:20.0, color:"white" },
                        transform: {t:[10,10,0]},
                        children: {
                          sphere0: {form: {type:"'sphere.i3d'", 
                            textureurl:"glad_png",
                            r:4.0, wsegments:20.0, hsegments:20.0, color:"white" },
                            transform: {t:[10,10,0]}},
                          sphere1: {form: {type:"'sphere.i3d'", 
                            r:4.0, wsegments:20.0, hsegments:20.0, 
                            opacity:0.5, color:"red", transparent:true },
                            transform: {t:[10,-10,0]}},
                          sphere2: {form: {type:"'sphere.i3d'",
                            r:16.0, wsegments:20.0, hsegments:20.0, 
                            opacity:0.5, color:"red", transparent:true },
                            transform: {t:[-10,10,0]}}
                        }
                      },//tree1

              tree1: {form: {
                        type: "'cube.i3d'",
                        textureurl:"sky_jpg",
                        w:20.0, h:20.0, d:20.0,
                        opacity:1.0, color:"blue"},
                      transform: {t: [-30,0,0]},
                      children:{
                            bb_0: {form: {type: "'billboard.i3d'",
                                     textureurl: "sky_jpg",
                                     w:10, h:10, aspect:true},
                                   children: {
                                     bb_0_0: {form: {type: "'billboard.i3d'",
                                       textureurl: "glad_png",
                                       w:10, h:10, aspect:true},
                                       transform: {t: [20,10,0]}
                                     },
                                     bb_0_1: {form: {type: "'billboard.i3d'",
                                       textureurl: "glad_png",
                                       w:10, h:10, aspect:true},
                                       transform: {t: [10,-10,0]}
                                     },
                                     bb_0_2: {form: {type: "'billboard.i3d'",
                                       textureurl: "glad_png",
                                       w:10, h:10, aspect:true},
                                       transform: {t: [10,20,0]}
                                     }
                                  }}
                      }
              }//tree0
            }//metaforms
          }//actors
};//mf0
```

First, an i3d camerasphere typically with radius 50 centered at the origin and camera attached at (0,0,50) looking at the origin. 

The particular i3d-scene template is embodied by the following JSON model 'mf0', which provides properties for two actors, first, an i3d camerasphere typically with radius 50 centered at the origin and camera attached at (0,0,50) looking at the origin, and second, two metaforms actors - 'tree0' and tree1'. These two trees are declared by template 'metaforms.i3d', and each is executed recursively by parsing the associated JSON model under the 'tree0' and 'tree1' instances of metaforms.

The first tree 'tree0' is a texture-mapped sphere corresponding to an angularjs directive 'sphere.i3d' and having three child spheres at various relative transforms.

The second tree 'tree1' is a texture-mapped cube corresponding to an angularjs directive 'cube.i3d' and having a secondary child texture-mapped billboard corresponding to angularjs directive 'billboard.i3d' at a relative transform {t:[10,10,0]} where t is the 'translation' property of the transform ('t' translation, 'e' euler-rotation, 'q' quaternion-rotation, 's' scale - each an array), and three tertiary texture-mapped billboards at various relative transforms to the secondary child.

Note that the angular directives link operation is split into pre-link and post-link phases. This division of operations is done since pre-link recursive functions are done 'root-to-leaf' - needed for metaforms, whereas the post-link functions are done 'leaf-to-root'.

Note also that textures are named by their http locations such as './images/gladiolus.png', or named as pre-loaded resources by underscored names such as 'gladiolus_png' - which are cached in webgl-defs.html for fast access for metaforms building.

The actual creation of three.js objects is done in angularjs directives for each particular three.js form. Here is the source for angularjs directive 'i3d-sphere-directive.js' corresponding to all spheres, whose instances are recursively located and created by parsing the JSON tree model, and whose particular transform and appearance values are given in the sphere node instances in the model:

```
// * i3d-sphere-directive.js
// * creates three.js component registered with Camera3d and added to scene<br>
//   pass in params as attrs
//
// * @dependencies: Camera3d, Transform3d<br>
//   @param {services/camera3d-service.js} Camera3d<br>
//   @param {services/transform3d-service.js} Transform3d<br>
//   @param {services/log-service.js} Log<br>
//   @param {utils/colourToHex.js} colourToHex<br>
//   @ngInject
//
// * NOTE: ngInject is used by ngAnnotate to generate a 
//   minification-safe injection annotation such as:
//   ```function($scope) => ['$scope', function($scope){}]```
//
// * NOTE:uses shaders ShaderMaterial to texture three.js PlaneBufferedGeometry
// * NOTE: Camera3d.addActorToScene(pid, id, node) adds the node as a child to 
//   Camera3d.actor[pid] if pid is defined,
//   and as a child of webgl scene otherwise (i.e. if root)
// * NOTE: all work constructing the node (THREE.js Object3d) is done in pre-link
//   function since pre-links are run after controller constructor and in
//   root-to-leaf order so that correct relative transforms are computed in webgl
//   RECALL: link-fs (===post-link-fs) are run in leaf-to-root order!! 
// * NOTE: controller must use services for $scope $element and $attrs whereas
//   pre-link (and post-link) receive these three args (in order) as well as
//   a fourth arg instance of the controller
// * NOTE: $destroy occurs when the angular jQuery wrapper is destroyed.
//   Thus the wrapper is removed from the DOM but not the 'raw' DOM element
//   nor, more importantly, the webgl node in the underlying webgl scenegraph


angular.module('app').directive("i3dSphere", function(Camera3d, 
  Transform3d, Log, colourToHex){
  "use strict";

  
  // return DDO<br>
  // scope:true => unique micro-scope for each i3d-node - see pid NOTE
  return {
    restrict: 'E',
    scope: 'true', 
    replace: 'false',
    templateNamespace: 'svg',
    compile: function(elem, attrs){
  


      // vars used by pre-link-f and (trivially) by post-link-f
      // * NOTE attrs  are all strings! - for safety must convert values<br>
      //   strings do NOT work as boolean values in Material for exp.<br>
      //   objects form and transform must converted by ```JSON.parse```
      var form,
      radius,
      wsegments,
      hsegments,
      textureurl,
      color,
      opacity,
      transparent, 
      wireframe,
      emissive_color,
      phong,
      specular_color,
      shininess,
      sphereGeometry,
      shaderMaterial,
      sphereMaterial,
      basic_material = () => {

        // basic material<br>
        // three.js blending<br>
        // * NOTE! - brightening of opaque image intersections 
        //   sometimes occurs (?!)<br>
        //   This should NOT occur with the following:<br>
        //   sphereMaterial.blendDst = THREE.OneMinusSrcAlphaFactor;
        // * NOTE! brightening does occur with:<br>
        //   sphereMaterial.blendDst = THREE.DstAlphaFactor;
        if(phong){
          sphereMaterial = new THREE.MeshPhongMaterial({color: color, 
            wireframe:wireframe, emissive:emissive_color,
            specular:specular_color, shininess:shininess, shading: true,
            fog: true});
          //sphereMaterial.depthTest = false;
          //sphereMaterial.blending = THREE.CustomBlending;
          //sphereMaterial.blendSrc = THREE.SrcAlphaFactor;
          //sphereMaterial.blendDst = THREE.OneMinusSrcAlphaFactor;
          //sphereMaterial.blendEquation = THREE.AddEquation; // default
        }else{
          sphereMaterial = new THREE.MeshBasicMaterial({color: color, 
             wireframe:wireframe});
        }
        sphereMaterial.transparent = transparent;
        sphereMaterial.opacity = opacity;
      },

      texture_material = (texture) => {  
        // filters
        texture.magFilter = THREE.LinearFilter;
        texture.minFilter = THREE.LinearMipMapLinearFilter;
    
        // assuming you want the texture to repeat in both directions:<br>
        // how many times to repeat in each direction - default is (1,1),
        texture.wrapS = THREE.RepeatWrapping; 
        texture.wrapT = THREE.RepeatWrapping;
          
        // shaderMaterial<br>
        // = new THREE.MeshLambertMaterial({ map : texture });<br>
        // color is defined by one float (!?) => f f f ? so 1.0 => white ?
        shaderMaterial = new THREE.ShaderMaterial({ 
          uniforms: {
            color: {type: 'f', value: 1.0},
            map: {type: 't', value: texture}
          },
          vertexShader: document.getElementById("vsh.glsl").text,
          fragmentShader: document.getElementById("fsh.glsl").text,
          transparent: true
        });


        // three.js blending<br>
        // * NOTE! - brightening of opaque image intersections 
        //   sometimes occurs (?!)<br>
        //   This should NOT occur with the following:<br>
        //   sphereMaterial.blendDst = THREE.OneMinusSrcAlphaFactor;
        // * NOTE! brightening does occur with:<br>
        //   sphereMaterial.blendDst = THREE.DstAlphaFactor;
        //shaderMaterial.depthTest = false;
        //shaderMaterial.blending = THREE.CustomBlending;
        shaderMaterial.blendSrc = THREE.SrcAlphaFactor; // default
        //shaderMaterial.blendDst = THREE.DstAlphaFactor;
        shaderMaterial.blendDst = THREE.OneMinusSrcAlphaFactor; // default
        shaderMaterial.blendEquation = THREE.AddEquation; // default

        // material
        sphereMaterial = shaderMaterial;
      }, //texture_material

      realize = (id, pid, transform) => {
        // create a webgl sphere-node
        var node = new THREE.Mesh(sphereGeometry, sphereMaterial);
        node.material.side = THREE.DoubleSide;
      
        // add the Object3d to the scene and store in Camera3d actors by id
        Camera3d.addActorToScene(id, node, pid);
  
        // transform sphere - relative to parent in THREE.js scene !!!
        Transform3d.apply(transform, node);
      },


      //pre-link runs root-to-leaf
      prelink = (scope, elem, attrs) => {

        // NOTE! attrs are all strings! - convert via JSON.parse!<br>   
        // pid is 'parent-id'
        var id = attrs.id,
            p = scope.p || {},
            pid = p.pid,
            texture,
            transform;


        // clear and set $scope.p.pid = id for subsequent children<br>
        // $scope.p is a different object for each level 
        scope.p = {};
        scope.p.pid = id;
  
  
        // evaluations/defaults
        form = JSON.parse(attrs.form) || {};
        radius = form.r || 5.0;
        wsegments = form.wsegments || 8.0;
        hsegments = form.hsegments || 9.0;
        color = form.color || 'green';
        wireframe = form.wireframe || false;
        textureurl = form.textureurl; // no textureurl => color, no texture
        transparent = form.transparent || true;
        opacity = form.opacity || 1.0;
        phong = form.phong || false;
        specular_color = form.specular_color || color; // differs from 3.js!
        shininess = form.shininess || 30.0; 
        emissive_color = form.emissive_color || 0x000000; 
        transform = JSON.parse(attrs.transform || '{}');
  

        // convert color name to hex for use in three.js material
        if(!/^(#|0x)/.test(color)){
          color = colourToHex(color);
        }
  
        // geometry
        sphereGeometry = new THREE.SphereGeometry(radius,wsegments,hsegments);
  
  
        // material<br>
        // texture map => ShaderMaterial<br>
        /*
        .loadTexture (url, mapping, onLoad, onError)
          url -- the url of the texture
          mapping -- Can be an instance of THREE.UVMapping, 
            THREE.CubeReflectionMapping, 
            THREE.SphericalReflectionMapping, or 
            THREE.SphericalRefractionMapping. 
            Describes how the image is applied to the object.
            Use undefined instead of null as a default value. 
            See mapping property of texture for more details. 
          onLoad -- callback function
          onError -- callback function
        */
        if(textureurl){

          //match =>  textureurl is a cached THREE.js texture with same name<br>
          //no-match => textureul is a relative url for http load
          if(/(_png|_jpg|_gif|_bmp)/.test(textureurl)){
            // if texture is found use it - else use color<br>
            // * NOTE: when using preloaded cached textures no http load
            //   is attempted - this is CRITICAL to maintaining root-to-leaf
            //   adding of actors to the webgl tree (following pre-link order)
            //   so relative transforms are correctly applied in the hierarchy
            // * NOTE: use window[textureurl] which converts string to var name
            //   of a THREE.js texture
            if(textureurl){
              texture_material(window[textureurl]);
            }else{
              basic_material();
            }
            // realize in webgl
            realize(id, pid, transform);
          }else{
            texture = THREE.ImageUtils.loadTexture(textureurl, 
              THREE.UVMapping, function(){       
                 texture_material(texture);
                 // realize in webgl
                 realize(id, pid, transform);
            }, 
            null,  // onProgress()
            function(){  // onError() - use basic_material - color
              basic_material();
              // realize in webgl
              realize(id, pid, transform);
            });//loadTexture
          }
        }else{
          // no textureurl - BasicMeshMaterial<br>
          basic_material();
          realize(id, pid, transform);
        }//if-textureurl


        // cleanup
        elem.on("$destroy", function() {
          //Camera3d.removeActorFromScene(id);
          //scope = null;
        });

      },//pre-link runs root-to-leaf
      //post-link runs leaf-to-root
      postlink =  (scope, elem, attrs) => {
      };//post-link
      // vars
      
      // compile returns link={pre,post}
      return {
        pre: prelink,
        post: postlink
      };
    }//compile
  };//return DDO
});
```
  
Possibly the explanation of some of the end-to-end tests will provide points of traction for further source code studies - of course source code is the best and absolute definitive explanation of any theory, and only the brave and motivated will invest the time and have the intuitions to reap the real understanding - maybe enough to extend the theory and even the code itself.  Of course I believe that the boundaries of svg-xml-templates JSON models and angular directives for media have been pushed to the limits with demonstrable results which also fit the state-URL model written about earlier and hence provide a good road ahead for declarative applications in web media such as broadcast i3D and VR channels.

Once fundamental understanding and guiding intuition is gained the sky is the limit - declarative media can be made to make beautiful and significant art with the least code surface per content intensity - and therefore with the least syntactic effort and least encumbered artistic inspiration. I wrote this system first for the rare technically fluent artists, but also for artists less technically conversant, but able to craft spatial descriptions of graphics forms and temporal descriptions of animations and camera shots. Nothing worthwhile is easy.
