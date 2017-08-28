#### via vpnkit
1. The input of vpnkit from VMs by default is through a unix domain socket, which could be configured through cli. Either, we collect all the frames from all the network devices on the bridge and pump them into a well-known socket and attach vpnkit on that address, or, we implement a module which could be applied to a functor and replace the socket implementation, the signature of the moudle should be [Sig.VMNET](https://github.com/moby/vpnkit/blob/master/src/hostnet/sig.ml#L198-L221), and the functor is [Slirp.Make](https://github.com/moby/vpnkit/blob/master/src/hostnet/slirp.ml#L98).
2. Dns should not be a problem, adding a dns upstream server pointting to the local `127.0.0.11:56` should be fine.
3. There is still one thing I'm not clear about vpnkit. As the doc/codes show, for each remote address the VMs want to communicate with, there is a Mirage network stack in charge, the traffic is proxied through these stacks. But in the end these stacks are built upon the same network layer device, and this device is also the result of wrapping around the unix domain socket mentioned in the first point. So how do these traffic get on the wire of the host? In databox case, we have multiple stacks, but each of them relies on a different network layer device, I sense that there is some work needs to be done to fill this configuration gap too.

#### via from-scratch
Current state: I've been trying to figure out the docker networking and how to get DNS, ICMP, and TCP through, and also been successfully made these things work seperately *(TCP on just last Wednesday)*. The test tools I used are `ping` and `wget`. Combined these two, I think we could have a light-weight bridge. The control we could enforce by this, firstly, we could constrain the domain names that a container is allowed to resolve, secondly, we constrain the IP addresses that a container could set up TCP connection with.


#### estimated work
- for vpnkit, need an implementation about first point, probably also on third point, and design an API to allow CM/arbiter to configure control policies
- for from-scratch, need a combination of the supported protocols, add support for general UDP traffic, also same as in vpnkit, design CM/arbiter-facing APIs
- for both approaches, I'm thinking about four weeks of work, for vpnkit, the main difficulty lies in understanding the existing code base more thoroughly and filling the gaps, if from scratch, the main difficulty is about testing to make sure the component really works
