Original code was published by [nbsdx](https://github.com/nbsdx) [here](https://github.com/nbsdx/SimpleJSON).
Code was some-what out-dated and it was updated by [Daniel Giritzer](https://github.com/nwrkbiz) [here](https://github.com/nwrkbiz/Cpp-SupportLibrary/blob/master/JSON.h)

Where nbsdx's work in my opinion provided one of the best (simple) json libraries for C++, Daniel's work improved it
by adding documentation and use cases along with other modernisation.

Previous version of this project is archived to branch v1 of this same repository [here](../tree/v1) - Some time ago I decided to not maintain that version anymore and eventually this newer version ended up with same decision.

Before I archived this repository, I renamed it from json_cpp back to SimpleJSON as I started a [new project](https://github.com/oskarirauta/json_cpp) for handling json in C++, which I wanted to carry this name, but since it isn't fork of anything, I wanted to separate it from this repository for accuracy. New version works very much the same way as SimpleJSON, but is built without using templates and has it's own advantages and dis-advantages. Neither of these libraries are perfect/full, for such experience I would recommend quite extensive [json library for modern C++](https://github.com/nlohmann/json) - Yet, in my opinion, all these libraries are great and while modern C++ library covers pretty much all use cases, sometimes lighter version is enough and simpler.