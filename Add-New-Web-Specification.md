Akasha allows the incorporation of additional Web specification into the output. Web specification development is relatively formalised as is the layout of the specification documents. WebTack (Akasha's support tooling), scans the specification document and extracts the WebIDL from the specification using a number of heuristics. It will then optionally process the WebIDL to get all the new types defined by the specification and scan the [MDN](https://developer.mozilla.org/en-US/docs/Web) website and attempt to incorporate documentation from that website for all the types declared in the specification.

The tooling that does this is a CLI application that can be run from the command line such as:

    $ java -jar target/akasha_webtack_cli/akasha-webtack-cli-X-all.jar -d data add https://www.w3.org/TR/webgpu/ 

This must be run after the tool is built and `X` is the version of the tooling that has been built. This particular invocation will store the output in the data directory and will scan the [https://www.w3.org/TR/webgpu/](https://www.w3.org/TR/webgpu/) for the WebIDL to incorporate. This command has default values for other parameters or uses heuristics to derive them (i.e. the source name will be `webgpu` in this case but it could be explicitly specified by passing the `--name webgpu` argument.

It is sometimes easier to run this tooling from within the IntelliJ IDE which has predefined "Run Configuration". This can be edited to add the specific specification url via:

![](https://github.com/akasha/akasha/raw/master/docs/img/IntelliJAddSource.png)

When running the CLI tool or the IDE Run configuration you will get output not too dissimilar to:

```
Adding source named 'webgpu' with url https://www.w3.org/TR/webgpu/
Source named 'webgpu' extracted from url https://www.w3.org/TR/webgpu/ exported WebIDL to file /a/directory/akasha/data/idl/webgpu.webidl
Adding doc source named 'GPUPresentationConfiguration'
Adding doc source named 'GPUVertexState'
Adding doc source named 'GPUBindGroupEntry'
...
Adding doc source named 'GPUQueue'
Adding doc source named 'GPUCompilationInfo'
Adding doc source named 'GPUTextureView'
Fetch of documentation of 96 type(s) starting at 1624326095046.
```

The next step is to check that the specification does not conflict with other specifications (which specs occasionally do) and that the specs does not use features unsupported by WebTack (which is rarer but still possible). To do this you run run the "Run - j2cl_complete" from within IntelliJ IDEA IDE or run the buildr command `bundle exec buildr data:run_j2cl_complete_pipeline`. If this command completes without errors then the specification requires no additional work to incorporate.

However, sometimes it is desirable to annotate the WebIDL to improve the usability of the generated artefacts. This is done by adding additional processing stages into `data/pipelines/base.json`. In the case of WebGPU, it seems reasonable to locate all of the generate artefacts in a separate java package. In which case, the addition of a stage like:

```
...
    },
    {
      "name": "AddExtendedAttribute",
      "description": "Package up the WebGPU specific spec into a separate package",
      "sourceSelector": "name=webgpu",
      "config": {
        "namePattern": "^.*$",
        "extendedAttribute": "JavaSubPackage=gpu"
      }
    },
    {
...
```

The WebGPU specification also results in synthetic union types. To ensure that these are placed in the "correct" package you will need to explicitly list the types in the `data/pipelines/types.mapping`. This is a relatively rare occurrence but may be needed from time to time. 

```
...
GPUDeviceLostReasonOrUndefinedUnion=.gpu.GPUDeviceLostReasonOrUndefinedUnion
GPULoadOpOrFloatUnion=.gpu.GPULoadOpOrFloatUnion
GPULoadOpOrGPUColorUnion=.gpu.GPULoadOpOrGPUColorUnion
GPULoadOpOrGPUStencilValueUnion=.gpu.GPULoadOpOrGPUStencilValueUnion
...
```

This particular web specification is experimental and in developer trial mode and thus not enabled by default in the major browsers. As such it is useful to indicate this as part of the generated API. The Jetbrains IDE annotations are already present in the generated code so it is trivial to mark a method or type with having an `"Experimental"` api by adding the annotation `@ApiStatus.Experimental` which makes various inspections available within the IDE. This is done via a transform such as the following which can be added to `data/pipelines/base.json`.

```
...
    {
      "name": "AddExtendedAttribute",
      "description": "Mark the WebGPU types as experimental",
      "sourceSelector": "name=webgpu",
      "config": {
        "namePattern": "^.*$",
        "extendedAttribute": "JavaAnnotation=\"org.jetbrains.annotations.ApiStatus.Experimental\""
      }
    },
    {
      "name": "AddExtendedAttributeToMember",
      "description": "Mark the WebGPU entry point as experimental",
      "sourceSelector": "name=webgpu",
      "config": {
        "expectedAddCount": 1,
        "elementNamePattern": "^NavigatorGPU$",
        "memberNamePattern": "^gpu$",
        "extendedAttribute": "JavaAnnotation=\"org.jetbrains.annotations.ApiStatus.Experimental\""
      }
    },
...
```

In the case of WebGPU, there are a number of developer affordances that can be added that will greatly improve the usability of the API. Akasha has already defined a synthetic enum type named `RenderContextType` that enables auto-completion and documentation when creating contexts using the `HTMLCanvasElement.getContext(...)` method and the `RenderingContext` provided by the `HTML Living Standard` specification does not yet include the WebGPU rendering context.

To fix the first we modify the patch that adds `RenderContextType` in `data/idl/whatwg_html_patch.webidl` as

```
...
enum RenderContextType {
  ...
  /**
   * The context type designates a {@link GPUPresentationContext}, a WebGPU rendering context.
   * This context is only available on browsers that implement WebGPU specification.
   */
  "gpupresent",
  ...
};

[MarkerType]
typedef ( CanvasRenderingContext2D or ImageBitmapRenderingContext or WebGLRenderingContext or WebGL2RenderingContext or GPUPresentationContext ) RenderingContext;
...
```

There is also a need to remove the `RenderingContext` type defined by the specification by adding a transform stage into `data/pipelines/base.json` that looks like:

```
...
    {
      "name": "RemoveElement",
      "description": "Patched in whatwg_html_patch to add the GPU rendering context",
      "sourceSelector": "name=whatwg_html",
      "config": {
        "expectedRemoveCount": 1,
        "namePattern": "^RenderingContext$",
        "type": ["typedef"]
      }
    },
...
```

There are numerous other usability improvements that can be made to the WebGPU api by adding additional typing (i.e. explicitly creating enums or "const enums" for potential values accepted as parameters or returned as values, explicitly marking sub-languages such as WGSL via the `@Language` annotation etc). These modifications  will be left as an exercise for the reader. Unfortunately the transformers in the pipeline stage are not documented and it may be necessary to consult the underlying source for a particular transformer.

Once all the modifications have been made it is useful to compare the new version of the source with the old version of the source. To do this you can run the buildr command `bundle exec buildr source:commit TEST=no GWT=no` and then changing into the directory `target/remote_repository` and inspecting the previous commit. This prior commit will contain all the differences introduced by this change.