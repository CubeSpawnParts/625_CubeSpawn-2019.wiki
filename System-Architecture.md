This Diagram has accumulated a few errors, given that the idea has evolved since it was drawn, but its still broadly correct.

In essence each prototype machine has an embedded Raspberry PI which runs the control logic to operate the currently connected Hardware Module, the embedded Smoothieboard then translates motion commands into motor pulses, relay and SSR events, and all the hardware level activity within the machines Mechanical Module, feeding back resultant information.

That information is extracted onboard the Raspberry PI (RPI) and then summarized into several data fields by an MTConnect "Adapter" and fed to a cyclically updated MTConnect "Agent" this publishes system "State" information to the machines external facing HTML interface.

[This article explains Agents and Adapters](https://www.mmsonline.com/articles/understanding-mtconnect-agents-and-adapters)

An external program then inspects this data to build an interface with symbols for the detected models of the Modules and allows either a high level symbolic representation or a more detailed machine by machine "drill-down" interface to be loaded. Allowing interaction with individual machines, or more high level monitoring of groups of machines, scheduling is emergent based on a queued jobs requirements and the state of a needed resource, this results in a self leveling, emergent queue manager.