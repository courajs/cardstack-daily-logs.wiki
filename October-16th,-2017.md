Ok, got the the `/codegen` endpoint actually serving stuff. Now to hook it up with broccoli.

I'm questioning how codegen interacts with build & deploy though. Do we not actually include generated code in the bundle we deploy? Instead we always load it on the fly? Seems wasteful if it's never invalidated, but necessary if it's often invalidated. Will we restrict code generation to only work on schema models or something? Questions for Ed.

