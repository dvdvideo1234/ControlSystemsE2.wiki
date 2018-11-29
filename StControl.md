### What is this thing designed for?
The `StControl` class consists of fast performing controller object-oriented
instance that is designed to be `@persist`and initialized in expression
`first() || dupefinished()`. That way you create the controller instance once
and you can use it as many times as you need, without creating a new one.

### What console variables can be used to setup it
```
wire_expression2_stcontrol_max > Contains the maximum inctances that can exist on the server ( def. 20 )
```

### How to create an instance then?
You can create a controller object by calling one of the dedicated factories `newStControl` below 
either with an argument of sampling time to make the sampling time static or without
a parameter to make it take the value dynamically as some other thing may slow down the E2.
Then you must activate the instance `setIsActive(1)` to enable it to calculate the control signal,
apply the current state values `setState` and retrieve the control signal afterwards by calling
`getControl%`.

### Do you have an example by any chance?
The internal type of the class is `xsc` and internal expression type `stcontrol`, so to create 
an instance you can take a [look at the example](https://github.com/dvdvideo1234/ControlSystemsE2/blob/master/data/Expression2/e2_code_test_stcontrol.txt).

### Can you show me the methods of the class?
The description of the API is provided in the table below.

|............Instance.creator............|.Out.|.Description.|
|----------------------------------------|-----|-------------|
|allStControl(xxx)|n|Returns the used state control count|
|maxStControl(xxx)|n|Returns the upper state control count|
|newStControl(xxx)|xsc|Returns state control object with dynamic sampling time|
|newStControl(n)|xsc|Returns state control object with static sampling time|
|noStControl(xxx)|xsc|Returns invalid state control object|

|..............Class.methods.............|.Out.|.Description.|
|----------------------------------------|-----|-------------|
|xsc:copy(xxx)|xsc|Returns state control object copy instance|
|xsc:dumpConsole(s)|xsc|Dumps state control internal parameters into the console|
|xsc:getBias(xxx)|n|Returns state control control bias|
|xsc:getControl(xxx)|n|Returns state control automated control signal signal|
|xsc:getControlTerm(xxx)|r|Returns state control automated control term signal|
|xsc:getControlTerm(xxx)|v|Returns state control automated control term signal|
|xsc:getControlTermD(xxx)|n|Returns state control derivative automated control term signal|
|xsc:getControlTermI(xxx)|n|Returns state control integral automated control term signal|
|xsc:getControlTermP(xxx)|n|Returns state control proportional automated control term signal|
|xsc:getErrorDelta(xxx)|n|Returns state control process error delta|
|xsc:getErrorNow(xxx)|n|Returns state control process current error|
|xsc:getErrorOld(xxx)|n|Returns state control process passed error|
|xsc:getGain(xxx)|r|Returns state control proportional term gain, integral term gain and derivative term gain|
|xsc:getGain(xxx)|v|Returns state control proportional term gain, integral term gain and derivative term gain|
|xsc:getGainD(xxx)|n|Returns state control derivative term gain|
|xsc:getGainI(xxx)|n|Returns state control integral term gain|
|xsc:getGainID(xxx)|r|Returns state control integral term gain and derivative term gain|
|xsc:getGainID(xxx)|v|Returns state control integral term gain and derivative term gain|
|xsc:getGainP(xxx)|n|Returns state control proportional term gain|
|xsc:getGainPD(xxx)|r|Returns state control proportional term gain and derivative term gain|
|xsc:getGainPD(xxx)|xv2|Returns state control proportional term gain and derivative term gain|
|xsc:getGainPI(xxx)|r|Returns state control proportional term gain and integral term gain|
|xsc:getGainPI(xxx)|xv2|Returns state control proportional term gain and integral term gain|
|xsc:getManual(xxx)|n|Returns state control manual control signal value|
|xsc:getPower(xxx)|r|Returns state control proportional term power, integral term power and derivative term power|
|xsc:getPower(xxx)|v|Returns state control proportional term power, integral term power and derivative term power|
|xsc:getPowerD(xxx)|n|Returns state control derivative term power|
|xsc:getPowerI(xxx)|n|Returns state control integral term power|
|xsc:getPowerID(xxx)|r|Returns state control integral term power and derivative term power|
|xsc:getPowerID(xxx)|xv2|Returns state control integral term power and derivative term power|
|xsc:getPowerP(xxx)|n|Returns state control proportional term power|
|xsc:getPowerPD(xxx)|r|Returns state control proportional term power and derivative term power|
|xsc:getPowerPD(xxx)|xv2|Returns state control proportional term power and derivative term power|
|xsc:getPowerPI(xxx)|r|Returns state control proportional term power and integral term power|
|xsc:getPowerPI(xxx)|xv2|Returns state control proportional term power and integral term power|
|xsc:getTimeBench(xxx)|n|Returns state control process benchmark time|
|xsc:getTimeDelta(xxx)|n|Returns state control dymamic process time delta|
|xsc:getTimeNow(xxx)|n|Returns state control process current time|
|xsc:getTimeOld(xxx)|n|Returns state control process passed time|
|xsc:getTimeRatio(xxx)|n|Returns state control process time ratio|
|xsc:getTimeSample(xxx)|n|Returns state control static process time delta|
|xsc:getType(xxx)|s|Returns state control control type|
|xsc:getWindup(xxx)|r|Returns state control windup lower bound and windup upper bound|
|xsc:getWindup(xxx)|xv2|Returns state control windup lower bound and windup upper bound|
|xsc:getWindupD(xxx)|n|Returns state control windup lower bound|
|xsc:getWindupU(xxx)|n|Returns state control windup upper bound|
|xsc:isActive(xxx)|n|Checks state control activated working flag|
|xsc:isCombined(xxx)|n|Checks state control combined flag spreading proportional term gain across others|
|xsc:isIntegrating(xxx)|n|Checks integral enabled flag|
|xsc:isInverted(xxx)|n|Checks state control inverted feedback flag of the reference and setpoint|
|xsc:isManual(xxx)|n|Checks state control manual control flag|
|xsc:remGain(xxx)|xsc|Removes state control proportional term gain, integral term gain and derivative term gain|
|xsc:remGainD(xxx)|xsc|Removes state control derivative term gain|
|xsc:remGainI(xxx)|xsc|Removes state control integral term gain|
|xsc:remGainID(xxx)|xsc|Removes state control integral term gain and derivative term gain|
|xsc:remGainP(xxx)|xsc|Removes state control proportional term gain|
|xsc:remGainPD(xxx)|xsc|Removes state control proportional term gain and derivative term gain|
|xsc:remGainPI(xxx)|xsc|Removes state control proportional term gain and integral term gain|
|xsc:remTimeSample(xxx)|xsc|Removes state control static process time delta|
|xsc:remWindup(xxx)|xsc|Removes state control windup lower bound and windup upper bound|
|xsc:remWindupD(xxx)|xsc|Removes state control windup lower bound|
|xsc:remWindupU(xxx)|xsc|Removes state control windup upper bound|
|xsc:remove(xxx)|n|Removes the state control from the list|
|xsc:resState(xxx)|xsc|Resets state control automated internal parameters|
|xsc:setBias(n)|xsc|Updates state control control bias|
|xsc:setGain(n,n,n)|xsc|Updates state control proportional term gain, integral term gain and derivative term gain|
|xsc:setGain(r)|xsc|Updates state control proportional term gain, integral term gain and derivative term gain|
|xsc:setGain(v)|xsc|Updates state control proportional term gain, integral term gain and derivative term gain|
|xsc:setGainD(n)|xsc|Updates state control derivative term gain|
|xsc:setGainI(n)|xsc|Updates state control integral term gain|
|xsc:setGainID(n,n)|xsc|Updates state control integral term gain and derivative term gain|
|xsc:setGainID(r)|xsc|Updates state control integral term gain and derivative term gain|
|xsc:setGainID(xv2)|xsc|Updates state control derivative term gain and derivative term gain|
|xsc:setGainP(n)|xsc|Updates state control proportional term gain|
|xsc:setGainPD(n,n)|xsc|Updates state control proportional term gain and derivative term gain|
|xsc:setGainPD(r)|xsc|Updates state control proportional term gain and derivative term gain|
|xsc:setGainPD(xv2)|xsc|Updates state control proportional term gain and derivative term gain|
|xsc:setGainPI(n,n)|xsc|Updates state control proportional term gain and integral term gain|
|xsc:setGainPI(r)|xsc|Updates state control proportional term gain and integral term gain|
|xsc:setGainPI(xv2)|xsc|Updates state control proportional term gain and integral term gain|
|xsc:setIsActive(n)|xsc|Updates state control activated working flag|
|xsc:setIsCombined(n)|xsc|Updates combined flag spreading proportional term gain across others|
|xsc:setIsIntegrating(n)|xsc|Updates integral enabled flag|
|xsc:setIsInverted(n)|xsc|Updates state control inverted feedback flag of the reference and setpoint|
|xsc:setIsManual(n)|xsc|Updates state control manual control signal value|
|xsc:setManual(n)|xsc|Updates state control manual control value|
|xsc:setPower(n,n,n)|xsc|Updates state control proportional term power, integral term power and derivative term power|
|xsc:setPower(r)|xsc|Updates state control proportional term power, integral term power and derivative term power|
|xsc:setPower(v)|xsc|Updates state control proportional term power, integral term power and derivative term power|
|xsc:setPowerD(n)|xsc|Updates state control derivative term power|
|xsc:setPowerI(n)|xsc|Updates state control integral term power|
|xsc:setPowerID(n,n)|xsc|Updates state control integral term power and derivative term power|
|xsc:setPowerID(r)|xsc|Updates state control integral term power and derivative term power|
|xsc:setPowerID(xv2)|xsc|Updates state control derivative term power and derivative term power|
|xsc:setPowerP(n)|xsc|Updates state control proportional term power|
|xsc:setPowerPD(n,n)|xsc|Updates state control proportional term power and derivative term power|
|xsc:setPowerPD(r)|xsc|Updates state control proportional term power and derivative term power|
|xsc:setPowerPD(xv2)|xsc|Updates state control proportional term power and derivative term power|
|xsc:setPowerPI(n,n)|xsc|Updates state control proportional term power and integral term power|
|xsc:setPowerPI(r)|xsc|Updates state control proportional term power and integral term power|
|xsc:setPowerPI(xv2)|xsc|Updates state control proportional term power and integral term power|
|xsc:setState(n,n)|xsc|Works state control automated internal parameters|
|xsc:setTimeSample(n)|xsc|Updates state control static process time delta|
|xsc:setWindup(n,n)|xsc|Updates state control windup lower bound and windup upper bound|
|xsc:setWindup(r)|xsc|Updates state control windup lower bound and windup upper bound|
|xsc:setWindup(xv2)|xsc|Updates state control windup lower bound and windup upper bound|
|xsc:setWindupD(n)|xsc|Updates state control windup lower bound|
|xsc:setWindupU(n)|xsc|Updates state control windup upper bound|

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
[ref-xfs]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xfs.png
[ref-xsc]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xsc.png
[ref-xxx]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xxx.png