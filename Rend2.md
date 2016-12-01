Renderer is split into two parts - the front end and the back end.                               
                                                                                                 
## Front end                                                                                     
The front end provides an interface to the renderer and allows the game to submit entities to be drawn. The entities are added to a list and will be consumed at a later point in time by the back end.                                                                                             
                                                                                                 
Unlike modern renderers, the scene is not persisted between frames. The scene must be built up every frame by the game. This negatively impacts performance some-what as the renderer can no longer make use of temporal coherence between frames - a property of a game where by the majority of entities will not move, or will not move every much between frames, allowing for some optimizations.                                                                                               
                                                                                                 
From the game:                                                
                                   
| Function       | Description |
| --- | --- |
| `R_ClearScene` | Removes all objects from the current scene |
| `R_AddAdditiveLightToScene` <br> `R_AddLightToScene` | Adds a light to the scene |             
| `R_AddPolyToScene` | Add polygons to scene (usually used to add particles for particle effects) |
| `R_AddDecalToScene` | Adds a decal to the scene |
| `R_RenderScene` | Renders the scene. Drawable surfaces are queued to be drawn. This is where the majority of the work is done for pushing work to the backend via the command queue. |

Along-side scene rendering, the front end also allows the game to render textured rectangles easily for UI elements and text:

| Function | Description |
| --- | --- |
| `R_DrawStretchPic` | Draw textured rectangle |
| `R_DrawRotatePic` | Draw rotated textured rectangle, with centre of rotation at the corner |
| `R_DrawRotatePic2` | Draw rotated textured rectangle, with centre of rotation at the origin |   
| `R_Font_DrawString` | Draw text with specific font |

Each of these calls will add a single command into the 'command queue' which is consumed by the backend.

### Rough stack trace for `R_RenderScene`
```
RE_BeginScene
    Setup tr.refdef
    R_AddDecals
if shadows for point lights
    R_RenderDlightCubemaps
        for each cube face
            R_RenderView
if player shadows
    R_RenderPshadowMaps
        for each shadowing entity
            R_AddEntitySurface
        R_SortAndSubmitDrawSurfs
if sun shadows
    R_RenderSunShadowMaps  // first shadow cascade
        R_RotateForViewer
        R_SetupProjectionOrtho
        R_AddWorldSurfaces
        R_AddPolygonSurfaces
        R_AddEntitySurfaces
        R_SortAndSubmitDrawSurfs
    R_RenderSunShadowMaps  // second shadow cascade
    R_RenderSunShadowMaps  // third shadow cascade
R_RenderView
    R_RotateForViewer  // sets up model/view matrices
    R_SetupProjection  // sets up projection matrix
        R_SetupFrustum  // computes the camera frustum
    R_GenerateDrawSurfs
        R_AddWorldSurfaces  // add all visible map surfaces
        R_AddPolygonSurfaces  // adds all particle effects
        R_SetFarClip
        R_SetupProjectionZ  // calculate far Z based on currently added objects
        R_AddEntitySurfaces
            for each entity
                R_AddEntitySurface
    R_SortAndSubmitDrawSurfs
        R_RadixSort // sort surfaces
        for each mirror
            R_MirrorViewBySurface
                R_RenderView
        R_AddDrawSurfCmd  // submits a single 'draw' command into the command queue
    R_DebugGraphics
R_AddPostProcessCmd
RE_EndScene
```

## Back end
The backend executes commands only from the command queue. This command queue is filled by the front end, and can be any one of the following commands:
                 
| Render command name | Description |
| --- | --- |
| `RC_END_OF_LIST` | Marks the end of the command queue |
| `RC_SET_COLOR` | Sets the active color |
| `RC_STRETCH_PIC` | Draws a textured quad |
| `RC_ROTATE_PIC` | Draws a rotated textured quad, with its center of rotation at the corner |
| `RC_ROTATE_PIC2` | Draws a rotated textured quad, with its center of rotation at the origin |
| `RC_DRAW_SURFS` | Draws surfaces |
| `RC_DRAW_BUFFER` | Sets the active draw buffer |
| `RC_SWAP_BUFFERS` | Presents the back buffer to the screen |
| `RC_SCREENSHOT` | Takes a screenshot |
| `RC_VIDEOFRAME` | Records a video frame |
| `RC_COLORMASK` | Sets the active color mask |
| `RC_CLEARDEPTH` | Clears the depth buffer |
| `RC_CAPSHADOWMAP` | Captures the depth buffer for shadow mapping |
| `RC_POSTPROCESS` | Perform post processing |
| `RC_BEGIN_TIMED_BLOCK` | Begin timed block |
| `RC_END_TIMED_BLOCK` | End timed block |

The backend is kicked off (starts processing the command queue) in two circumstances:

1. The game engine wishes to render the next frame. `RE_BeginFrame` is called, which will call `R_IsuePendingRenderCommands`.
2. The renderer needs to flush the command queue. This can happen just before a GPU resource is changed or uploaded (e.g. a texture, or memory buffer), so that the synchronization is made explicit (not 100% true, but we'll stick with this), or if the command queue is full. `R_IssuePendingRenderCommands` is called directly.