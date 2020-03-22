Just alone having components rotate is not enough. Sometimes more control over the speed of rotation is necessary. This is especially important for machines that require a minimum level of speed to operate (e.g. the Mechanical Mixer). To make this possible, some kinetic blocks have the ability to speed up or slow down connected components:

**Cogwheels**

Cogwheels are not only useful for relaying rotation, but also serve as a simple way to control the speed. By attaching a large cogwheel diagonally to a regular sized one, as seen below, one can double/half the speed of the other.

![](https://camo.githubusercontent.com/2877982a7f0cb83759929e6f90df2c4694daf0c8/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3632323836373832303137303138323637362f3639303138383439373931303632383338322f416e6e6f746174696f6e5f323032302d30332d31395f313432303232722e706e67)
      
Powering the large cogwheel results in the smaller one turning at double the speed
Powering the small cogwheel results in the larger one turning at half the speed

**Analog Belt Pulley**

The Analog Belt Pulley, when used in combination with encased belts, gives finer control over speed than cogwheels. It can increase input speed for attached belts, or decrease output speed of shafts connected to belts.

While acting as an input, the Analog Belt Pulley will increase the speed of attached belts based on the analog redstone signal it receives. A full power of 15 will double all belts' speed while values below will interpolate the factor from 2x to 1x.

![](https://camo.githubusercontent.com/1d3fcaed33ed1ce43ea56946b88253e8093e2979/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3632323836373832303137303138323637362f3639303230383438343337373233313430302f416e6e6f746174696f6e5f323032302d30332d31395f313534303331722e706e67)

While acting as an output, the Analog Belt Pulley will decrease the speed of connected shaft. A full power of 15 will half the speed and values below will interpolate the factor from 0.5x to 1x.

![](https://camo.githubusercontent.com/effebac4cfddd69bb25b42a11d444624799b8fef/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3632323836373832303137303138323637362f3639303230373539343536383038393630322f416e6e6f746174696f6e5f323032302d30332d31395f313531383239722e706e67)

When unpowered, the belt pulley will not affect the speed at all and behaves like an encased belt.

**Rotation Speed Controller**

While having a more expensive recipe, the RSC also has the finest control over speed change. When a large cogwheel is attached to the controllers top, it will try its best to keep it spinning at the speed configured in the scroll field. When holding down shift while scrolling, the speed will increase/decrease by 1.

![](https://camo.githubusercontent.com/05c16f1c23c0af86ac7a0d9187a6d04c44190e5f/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3632323836373832303137303138323637362f3639303139353533373235323937343637322f416e6e6f746174696f6e5f323032302d30332d31395f313434333335722e706e67)

**Overpowering**

Connecting faster components to other slower components directly will cause the faster network to overpower the rest, aligning the speed of the component network (that is, if the direction lines up).
