interactive camera shots/operations

* NOTE: alt indicates 'fly' continuous animation; no-alt implies 'cut'
* NOTE: shift indicates shot 'to' the given value; no-shift implies shot 'by' given value
* NOTE: keyboard-driven shots have default values and durations and simple animation ease-in-out, etc.
* NOTE: action-based camera functions take custom and arbitrarily complex animation values (see animation theory)
* NOTE: index.html config options object can be set to allow 'overdubbing' of interactive camera shots onto
        incoming actions stream (config.record_stream: true; config.record_shots: true) This assumes also that
        config.e2e_test: false since interactive camera shots disrupt and invalidate e2e tests.
* NOTE: future camera will also have hand-tracking orchestration and guidance. In addition, a system of automated 
        virtual cinematography based on dialogue, stage directions and interactivity is also planned for this 
        system based on an early paper available on the i3Dmedia.org site - 'virtual cinematography'.    

| shot/operation              | 2D                      | 3D                                            |                   
| --------------------------- | ----------------------- | --------------------------------------------  |
| zoom-in                     | z/Z                     | a/A                                           |  
| zoom-out                    | x/X                     | s/S                                           |
| roll-ccw                    | c/C                     | b/B                                           |
| roll-cw                     | v/V                     | n/N                                           |
| pan                         | NA                      | arrow left/right                              |
| tilt                        | NA                      | arrow up/down                                 |
| lookAt - on                 | NA                      | l - camrea lookAt csphere center (once)       |
| lookAt - on                 | NA                      | sh- L camera lookAt world center (once)       |
| lookAt - on                 | NA                      | alt- l billboards lookAt camera (continuous)  |
| lookAt - off                | NA                      | alt-sh- L billboards cease lookAt             |
| center                      | default transform t,r   | m - default transform t,r                     |
| home                        | default transform t,r,s | sh M - default transform t,r,s                |
| dollyX+                     | Q - positive X          | 1 - positive X                                |
| dollyX-                     | W - negative X          | 2 - negative X                                |
| dollyY+                     | Y - positive Y          | 6 - positive Y                                |
| dollyY-                     | U - negative Y          | 7 - negative Y                                |
| dollyZ+                     | NA                      | O - positive Z                                |
| dollyZ-                     | NA                      | P - negative Z                                |
| yaw-examine-ccw             | NA                      | G                                             |
| yaw-examine-cw              | NA                      | H                                             |
| pitch-examine-ccw           | NA                      | J                                             |
| pitch-examine-cw            | NA                      | K                                             |
| random bezier animation 2D  | 9 - svg plane animation | O no-alt => x,y plane animation                     |
| random bezier animation 3D  | NA                      | O alt => x,y,z volume animation                      |

