The stage on which all meta-web media plays is a DOM volume, a vector space which is completely responsive to whatever viewport hosts the media. The viewport plane is 100 viewport width units by 100 viewport height units. These dimensions are invariant despite whatever the viewport shape. This corresponds to 100% css x-measure by 100%  y-measure, and is abstracted in the svg box dimensions of 100x100. The result is that whatever the shape or size of the viewport, the content stage is 100 units by 100 units in the vector space - which corresponds to both viewport units and css percent. The third dimension of the stage is the css z-index. All 'base' html-background-css-video is at z-index 0. All webGL exists at z-index 1. All svg vector graphics exist at level 10. Finally, the heads-up UI exists at level 100. These layers use transparent background to allow choreographed layer-synchronized animation and semi-transparent image blending.

Crucial to the representation of state-URL in specified layers of template:model pairs at the z-index layers is that each layer can be independently modified or replaced with no effect on the other layers, and no need to refresh those layers. The key idea is that if an action or UI choice changes one of the template:model layers of the state-URL none of the others is affected at all. Scene modification are made at layer granularity and any number of layers may be modified or animated at any change, which shows as a URL change. (more at state-URL: {template:model})  

The entire span of control of a production is in the configuration settings of the index.html file, so individual performances or versions of performances, can be given unique index names and initiated by corresponding URL.

Configuration, composition of scenes, specification of model-assets and UI controls are all contained in the 'config' object specified in the named index.html file for the performance. A unique name for the performance and/or version refers to the specific configuration specified which essentially refers to a particular 'config' object. Simply put, each performance variation has a unique config object in a unique corresponding index.html name. The rest of the development environment can be an invariant superset selected by the config object parameters and models structure.


| config object             | property                | value                                         |                                                   
| ------------------------- | ----------------------- | --------------------------------------------  |
| controls (UI)             | ui                      | t/f (show/hide)                               | 
|                           | scene                   | t/f (show scenename/hide)                     |                                                   
|                           | HOME                    | t/f (re-normalize camera - all parameters)    | 
|                           | CNTR                    | t/f (re-normalize camera - all but zoom)      | 
|                           | hide2Daxes              | t/f (show svg axes - y positive down)/hide    | 
|                           | hide2D                  | t/f (show svg/hide svg)                       | 
|                           | hidebase                | t/f (show html-css-video/hide)                | 
|                           | hidefps                 | t/f (show frames-per-second graphic/hide)     | 
|                           | hide3D                  | t/f (show webGL/hide)                         | 
|                           | key                     | t/f (show key-light/hide)                     | 
|                           | fill                    | t/f (show fill-light/hide)                    | 
|                           | key                     | t/f (show back-light/hide)                    | 
|                           | csph                    | t/f (show camera-sphere/hide)                 | 
| scenes (dev-test)         | metaweb (opening scene) | opening                                       | 
|                           | escher                  | i3d                                           | 
|                           | circle                  | i2d change                                    | 
|                           | ellipse                 | i3d addition                                  | 
|                           | a                       | initial scene for i3d graft - sky cube        | 
|                           | a0                      | scale down sky cube                           | 
|                           | a1                      | i3d graft two sky-cubes                       | 
|                           | a2                      | i3d graft of two blue spheres                 | 
|                           | b                       | initial scene for i3d graft - sky cube        | 
|                           | b0                      | two sky cubes                                 | 
|                           | b1                      | i3d graft two sky-cubes                       | 
|                           | b2                      | shot-fixed => no change of shot               | 
|                           | stocks                  | model with lights - bright bg, html-data-grid |
|                           | payments                | model with lights - dark background for study |   
|                           | footprint               | billboards - lookAt camera and not            |
| models                    | scene                   | (not used - reserved)                         |
|                           | i3d                     | i3d-models                                    |
|                           | i2d                     | i2d-models                                    |
|                           | base                    | base-models                                   |
|                           | ui                      | ui-models                                     |
|                           | shot                    | shot-models                                   |
| configuration             | keyframes               | declarative css3D keyframes                   |
|                           | opening_scene           | name ('metaweb')                              |
|                           | canvas3D                | id of webGL canvas                            |
|                           | Scene                   | reference to procedural webGL scene           |
|                           | initial_url             | absolute url of opening                       |
|                           | templates_url           | relative url of all templates                 |
|                           | svg_defs_url            | relative url of all svg defs-use              |
|                           | webgl_defs_url          | relative url of all webgl models              |
|                           | mockserver_connect      | t/f - take actions input from mockserver      |
|                           | server_connect          | t/f - take actions input from server          |
|                           | server_host             | default - 'localhost'                         |
|                           | http_port               | 8000                                          |
|                           | channels_port           | named channels port - ws key - not http       |
|                           | channels_in             | named channels-in (checked)                   |
|                           | channels_out            | named channels-out (checked)                  |
|                           | record_stream           | record at server the actions sequence         |
|                           | record_shots - overdub  | record interactive camera shots into stream   |
|                           | log                     | record log- can be converted to e2e-test      |
|                           | unit_test               | run unit test before performance (quick)      |
|                           | e2e_test                | run end-to-end test - DO NOT use i-cameras    |
|                           | unit_spec               | inject function which runs all unit tests     |
|                           | e2e_spec                | function action sequence of intended e2e-test |