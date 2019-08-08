### What is this thing designed for?
The `FTracer` class consists of fast performing traces object-oriented
instance that is designed to be `@persist`and initialized in expression
`first() || dupefinished()`. That way you create the tracer instance once
and you can use it as many times as you need, without creating a new one.

### What console variables can be used to setup it
```
wire_expression2_ftracer_skip > Contains trace generator blacklisted methods ( ex. GetSkin/GetModel/IsVehicle )
wire_expression2_ftracer_only > Contains trace generator whitelisted methods ( ex. GetSkin/GetModel/IsVehicle )
wire_expression2_ftracer_max > Contains the maximum inctances that can exist on the server ( def. 30 )
```

### How to create an instance then?
You can create a local trace sensor object by attaching it to a base entity. When sampled
locally, it will use this attachment entity to orient its direction and length in pure Lua.
You can also call the class constructor without an entity to make it world-space based.
Remember that negating the trace sensor length will result in negating the trace direction.
That is used because the trace sensor length must always be positive so the direction is reversed instead.

### Do you have an example by any chance?
The internal type of the class is `xft` and internal expression type `ftracer`, so to create 
a tracer sensor instance you can take a [look at the example](https://github.com/dvdvideo1234/ControlSystemsE2/blob/master/data/Expression2/e2_code_test_ftracer.txt).

### Can you show me the methods of the class?
The description of the API is provided in the table below.

|ˑˑˑˑˑˑˑInstance.creatorˑˑˑˑˑˑˑ|ˑOutˑ|ˑDescriptionˑ|
|------------------------------|-----|-------------|
|maxFTracers(![image][ref-xxx])|![image][ref-n]|Returns the upper flash tracer count|
|newFTracer(![image][ref-xxx])|![image][ref-xft]|Returns flash tracer relative to the world by zero origin position, zero direction vector, zero length distance|
|newFTracer(![image][ref-n])|![image][ref-xft]|Returns flash tracer relative to the world by length distance, direction vector, zero length distance|
|newFTracer(![image][ref-v])|![image][ref-xft]|Returns flash tracer relative to the world by origin position, zero direction vector, zero length distance|
|newFTracer(![image][ref-v],![image][ref-n])|![image][ref-xft]|Returns flash tracer relative to the world by origin position, direction vector from up, length distance|
|newFTracer(![image][ref-v],![image][ref-v])|![image][ref-xft]|Returns flash tracer relative to the world by origin position, direction vector, length distance from direction vector|
|newFTracer(![image][ref-v],![image][ref-v],![image][ref-n])|![image][ref-xft]|Returns flash tracer relative to the world by origin position, direction vector, length distance|
|noFTracer(![image][ref-xxx])|![image][ref-xft]|Returns invalid flash tracer object|
|![image][ref-e]:setFTracer(![image][ref-xxx])|![image][ref-xft]|Returns flash tracer local to the entity by zero origin position, zero direction vector, zero length distance|
|![image][ref-e]:setFTracer(![image][ref-n])|![image][ref-xft]|Returns flash tracer relative to the entity by length distance, direction vector, zero length distance|
|![image][ref-e]:setFTracer(![image][ref-v])|![image][ref-xft]|Returns flash tracer local to the entity by origin position, zero direction vector, zero length distance|
|![image][ref-e]:setFTracer(![image][ref-v],![image][ref-n])|![image][ref-xft]|Returns flash tracer relative to the entity by origin position, direction vector from up, length distance|
|![image][ref-e]:setFTracer(![image][ref-v],![image][ref-v])|![image][ref-xft]|Returns flash tracer local to the entity by origin position, direction vector, length distance from direction vector|
|![image][ref-e]:setFTracer(![image][ref-v],![image][ref-v],![image][ref-n])|![image][ref-xft]|Returns flash tracer local to the entity by origin position, direction vector, length distance|
|sumFTracers(![image][ref-xxx])|![image][ref-n]|Returns the used flash tracer count|

|ˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑClass.methodsˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑˑ|ˑOutˑ|ˑDescriptionˑ|
|--------------------------------------------------|-----|-------------|
|![image][ref-xft]:addEntityHitOnly(![image][ref-e])|![image][ref-xft]|Adds the entity to the flash tracer internal only hit list|
|![image][ref-xft]:addEntityHitSkip(![image][ref-e])|![image][ref-xft]|Adds the entity to the flash tracer internal ignore hit list|
|![image][ref-xft]:addHitOnly(![image][ref-s],![image][ref-n])|![image][ref-xft]|Adds the option to the flash tracer internal hit only list|
|![image][ref-xft]:addHitOnly(![image][ref-s],![image][ref-s])|![image][ref-xft]|Adds the option to the flash tracer internal hit only list|
|![image][ref-xft]:addHitSkip(![image][ref-s],![image][ref-n])|![image][ref-xft]|Adds the option to the flash tracer internal ignore hit list|
|![image][ref-xft]:addHitSkip(![image][ref-s],![image][ref-s])|![image][ref-xft]|Adds the option to the flash tracer internal ignore hit list|
|![image][ref-xft]:dumpItem(![image][ref-n])|![image][ref-xft]|Dumps the flash tracer to the chat area by number identifier|
|![image][ref-xft]:dumpItem(![image][ref-s])|![image][ref-xft]|Dumps the flash tracer to the chat area by string identifier|
|![image][ref-xft]:dumpItem(![image][ref-s],![image][ref-n])|![image][ref-xft]|Dumps the flash tracer by number identifier in the specified area by first argument|
|![image][ref-xft]:dumpItem(![image][ref-s],![image][ref-s])|![image][ref-xft]|Dumps the flash tracer by string identifier in the specified area by first argument|
|![image][ref-xft]:getAttachEntity(![image][ref-xxx])|![image][ref-e]|Returns the attachment entity of the ..xtp..|
|![image][ref-xft]:getCollisionGroup(![image][ref-xxx])|![image][ref-n]|Returns flash tracer trace collision group enums [`COLLISION_GROUP`](https://wiki.garrysmod.com/page/Enums/COLLISION_GROUP)|
|![image][ref-xft]:getCopy(![image][ref-xxx])|![image][ref-xft]|Returns flash tracer copy instance of the current object|
|![image][ref-xft]:getDirection(![image][ref-xxx])|![image][ref-v]|Returns flash tracer direction vector|
|![image][ref-xft]:getDirectionLocal(![image][ref-xxx])|![image][ref-v]|Returns flash tracer world direction vector converted to attachment entity local axis|
|![image][ref-xft]:getDirectionLocal(![image][ref-a])|![image][ref-v]|Returns flash tracer world direction vector converted to angle local axis|
|![image][ref-xft]:getDirectionLocal(![image][ref-e])|![image][ref-v]|Returns flash tracer world direction vector converted to entity local axis|
|![image][ref-xft]:getDirectionWorld(![image][ref-xxx])|![image][ref-v]|Returns flash tracer local direction vector converted to attachment entity world axis|
|![image][ref-xft]:getDirectionWorld(![image][ref-a])|![image][ref-v]|Returns flash tracer local direction vector converted to angle world axis|
|![image][ref-xft]:getDirectionWorld(![image][ref-e])|![image][ref-v]|Returns flash tracer local direction vector converted to entity world axis|
|![image][ref-xft]:getEntity(![image][ref-xxx])|![image][ref-e]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) `Entity` entity|
|![image][ref-xft]:getFraction(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) `Fraction` in the interval `[0-1]` number|
|![image][ref-xft]:getFractionLeftSolid(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``FractionLeftSolid`` in the interval `[0-1]` number|
|![image][ref-xft]:getFractionLeftSolidLength(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``FractionLeftSolid`` multiplied by its length distance number|
|![image][ref-xft]:getFractionLength(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) `Fraction` multiplied by its length distance number|
|![image][ref-xft]:getHitBox(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitBox`` number|
|![image][ref-xft]:getHitGroup(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitGroup`` group `ID` number|
|![image][ref-xft]:getHitNormal(![image][ref-xxx])|![image][ref-v]|Returns flash tracer the [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) surface ``HitNormal`` vector|
|![image][ref-xft]:getHitPos(![image][ref-xxx])|![image][ref-v]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitPos`` location vector|
|![image][ref-xft]:getHitTexture(![image][ref-xxx])|![image][ref-s]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitTexture`` string|
|![image][ref-xft]:getLength(![image][ref-xxx])|![image][ref-n]|Returns flash tracer length distance|
|![image][ref-xft]:getMask(![image][ref-xxx])|![image][ref-n]|Returns flash tracer trace hit mask enums [`MASK`](https://wiki.garrysmod.com/page/Enums/MASK)|
|![image][ref-xft]:getMatType(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``MatType`` material type number|
|![image][ref-xft]:getNormal(![image][ref-xxx])|![image][ref-v]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) `Normal` aim vector|
|![image][ref-xft]:getOrigin(![image][ref-xxx])|![image][ref-v]|Returns flash tracer origin position|
|![image][ref-xft]:getOriginLocal(![image][ref-xxx])|![image][ref-v]|Returns flash tracer world origin position converted to attachment entity local axis|
|![image][ref-xft]:getOriginLocal(![image][ref-e])|![image][ref-v]|Returns flash tracer world origin position converted to entity local axis|
|![image][ref-xft]:getOriginLocal(![image][ref-v],![image][ref-a])|![image][ref-v]|Returns flash tracer world origin position converted to position/angle local axis|
|![image][ref-xft]:getOriginWorld(![image][ref-xxx])|![image][ref-v]|Returns flash tracer local origin position converted to attachment entity world axis|
|![image][ref-xft]:getOriginWorld(![image][ref-e])|![image][ref-v]|Returns flash tracer local origin position converted to entity world axis|
|![image][ref-xft]:getOriginWorld(![image][ref-v],![image][ref-a])|![image][ref-v]|Returns flash tracer local origin position converted to position/angle world axis|
|![image][ref-xft]:getPhysicsBone(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``PhysicsBone`` `ID` number|
|![image][ref-xft]:getStart(![image][ref-xxx])|![image][ref-v]|Returns flash tracer trace start poisition sent to [`trace-line`](https://wiki.garrysmod.com/page/util/TraceLine)|
|![image][ref-xft]:getStartPos(![image][ref-xxx])|![image][ref-v]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``StartPos`` vector|
|![image][ref-xft]:getStop(![image][ref-xxx])|![image][ref-v]|Returns flash tracer trace stop poisition sent to [`trace-line`](https://wiki.garrysmod.com/page/util/TraceLine)|
|![image][ref-xft]:getSurfaceProps(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``SurfaceProps`` `ID` type number|
|![image][ref-xft]:getSurfacePropsName(![image][ref-xxx])|![image][ref-s]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``SurfaceProps`` `ID` type name string|
|![image][ref-xft]:isAllSolid(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``AllSolid`` flag|
|![image][ref-xft]:isHit(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) `Hit` flag|
|![image][ref-xft]:isHitNoDraw(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitNoDraw`` flag|
|![image][ref-xft]:isHitNonWorld(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitNonWorld`` flag|
|![image][ref-xft]:isHitSky(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitSky`` flag|
|![image][ref-xft]:isHitWorld(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``HitWorld`` flag|
|![image][ref-xft]:isIgnoreWorld(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer trace ``IgnoreWorld`` flag|
|![image][ref-xft]:isStartSolid(![image][ref-xxx])|![image][ref-n]|Returns the flash tracer [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) ``StartSolid`` flag|
|![image][ref-xft]:remAttachEntity(![image][ref-xxx])|![image][ref-xft]|Removes the attachment entity of the ..xtp..|
|![image][ref-xft]:remEntityHitOnly(![image][ref-e])|![image][ref-xft]|Removes the entity from the flash tracer internal only hit list|
|![image][ref-xft]:remEntityHitSkip(![image][ref-e])|![image][ref-xft]|Removes the entity from the flash tracer internal ignore hit list|
|![image][ref-xft]:remHit(![image][ref-xxx])|![image][ref-xft]|Removes all the options from the flash tracer internal hit preferences|
|![image][ref-xft]:remHit(![image][ref-s])|![image][ref-xft]|Removes the option from the flash tracer internal hit preferences|
|![image][ref-xft]:remHitOnly(![image][ref-s],![image][ref-n])|![image][ref-xft]|Removes the option from the flash tracer internal only hit list|
|![image][ref-xft]:remHitOnly(![image][ref-s],![image][ref-s])|![image][ref-xft]|Removes the option from the flash tracer internal only hit list|
|![image][ref-xft]:remHitSkip(![image][ref-s],![image][ref-n])|![image][ref-xft]|Removes the option from the flash tracer internal ignore hit list|
|![image][ref-xft]:remHitSkip(![image][ref-s],![image][ref-s])|![image][ref-xft]|Removes the option from the flash tracer internal ignore hit list|
|![image][ref-xft]:remSelf(![image][ref-xxx])|![image][ref-n]|Removes the flash tracer from the list|
|![image][ref-xft]:setAttachEntity(![image][ref-e])|![image][ref-xft]|Updates the attachment entity of the ..xtp..|
|![image][ref-xft]:setCollisionGroup(![image][ref-n])|![image][ref-xft]|Updates flash tracer trace collision group enums [`COLLISION_GROUP`](https://wiki.garrysmod.com/page/Enums/COLLISION_GROUP)|
|![image][ref-xft]:setDirection(![image][ref-v])|![image][ref-xft]|Updates the flash tracer direction vector|
|![image][ref-xft]:setIsIgnoreWorld(![image][ref-n])|![image][ref-xft]|Updates the flash tracer trace ``IgnoreWorld`` flag|
|![image][ref-xft]:setLength(![image][ref-n])|![image][ref-xft]|Updates flash tracer length distance|
|![image][ref-xft]:setMask(![image][ref-n])|![image][ref-xft]|Updates flash tracer trace hit mask enums [`MASK`](https://wiki.garrysmod.com/page/Enums/MASK)|
|![image][ref-xft]:setOrigin(![image][ref-v])|![image][ref-xft]|Updates the flash tracer origin position|
|![image][ref-xft]:smpLocal(![image][ref-xxx])|![image][ref-xft]|Samples the flash tracer and updates the [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) according to attachment entity local axis|
|![image][ref-xft]:smpLocal(![image][ref-e])|![image][ref-xft]|Samples the flash tracer and updates the [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) according to argument entity|
|![image][ref-xft]:smpLocal(![image][ref-v],![image][ref-a])|![image][ref-xft]|Samples the flash tracer and updates the [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) according to argument position and angle|
|![image][ref-xft]:smpWorld(![image][ref-xxx])|![image][ref-xft]|Samples the flash tracer and updates the [`trace-result`](https://wiki.garrysmod.com/page/Structures/TraceResult) according to the world axis|

|Icon|Description|
|---|---|
|![image][ref-a]|[`Angle`](https://en.wikipedia.org/wiki/Euler_angles) class|
|![image][ref-b]|[`Bone`](https://github.com/wiremod/wire/wiki/Expression-2#Bone) class|
|![image][ref-c]|[`Complex`](https://en.wikipedia.org/wiki/Complex_number) number|
|![image][ref-e]|[`Entity`](https://en.wikipedia.org/wiki/Entity) class|
|![image][ref-xm2]|[`Matrix`](https://en.wikipedia.org/wiki/Matrix_(mathematics)) 2x2|
|![image][ref-m]|[`Matrix`](https://en.wikipedia.org/wiki/Matrix_(mathematics)) 3x3|
|![image][ref-xm4]|[`Matrix`](https://en.wikipedia.org/wiki/Matrix_(mathematics)) 4x4|
|![image][ref-n]|[`Number`](https://en.wikipedia.org/wiki/Number)|
|![image][ref-q]|[`Quaternion`](https://en.wikipedia.org/wiki/Quaternion)|
|![image][ref-r]|[`Array`](https://en.wikipedia.org/wiki/Array_data_structure)|
|![image][ref-s]|[`String`](https://en.wikipedia.org/wiki/String_(computer_science)) class|
|![image][ref-t]|[`Table`](https://github.com/wiremod/wire/wiki/Expression-2#Table)|
|![image][ref-xv2]|[`Vector`](https://en.wikipedia.org/wiki/Euclidean_vector) 2D class|
|![image][ref-v]|[`Vector`](https://en.wikipedia.org/wiki/Euclidean_vector) 3D class|
|![image][ref-xv4]|[`Vactor`](https://en.wikipedia.org/wiki/4D_vector) 4D class|
|![image][ref-xrd]|[`Ranger data`](https://github.com/wiremod/wire/wiki/Expression-2#BuiltIn_Ranger) class|
|![image][ref-xwl]|[`Wire link`](https://github.com/wiremod/wire/wiki/Expression-2#Wirelink) class|
|![image][ref-xft]|[`Flash tracer`](https://github.com/dvdvideo1234/ControlSystemsE2/wiki/FTracer) class|
|![image][ref-xsc]|[`State controller`](https://github.com/dvdvideo1234/ControlSystemsE2/wiki/StControl) class|
|![image][ref-xxx]|[`Void`](https://en.wikipedia.org/wiki/Void_type) data type|

[ref-a]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-a.png
[ref-b]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-b.png
[ref-c]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-c.png
[ref-e]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-e.png
[ref-xm2]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xm2.png
[ref-m]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-m.png
[ref-xm4]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xm4.png
[ref-n]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png
[ref-q]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-q.png
[ref-r]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-r.png
[ref-s]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-s.png
[ref-t]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-t.png
[ref-xv2]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xv2.png
[ref-v]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-v.png
[ref-xv4]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xv4.png
[ref-xrd]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xrd.png
[ref-xwl]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xwl.png
[ref-xft]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xft.png
[ref-xsc]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xsc.png
[ref-xxx]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xxx.png