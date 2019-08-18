Welcome to the Angular CLI wiki!


JIT vs AOT compiler.
source-map-explorer can be used to look into vendor.bundle.js

JIT: both ng build and ng serve use JIT compiler.
Error in runtime.

AOT: ng build --prod use AOT compiler
ng serve --aot true also use AOT compiler in development environment.
No need to download compiler code.
Error in compile-time.

Production:
-- base -href /ePortal/

