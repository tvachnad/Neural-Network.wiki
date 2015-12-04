Here we will describe the plans for this project along with current status and next steps.

Task list
-----
Key:   ☑ Task we did | ☐ To-do | ☒ Task we decided not to do

☑ human inter-region connectivity

☑ Move [readme](https://github.com/tvachnad/Neural-Network/blob/master/README.md) to wiki, include only link to wiki alone in original. 

☑ Move [todo](https://github.com/tvachnad/Neural-Network/blob/master/TODO.md) to wiki, delete original

☑ Move [Instruction document](https://docs.google.com/document/d/1KPssdV8hm9OyyBiSqndyIYOdPvFuAqYa62UUiR05qcQ/edit?usp=sharing) to wiki

☐ Move [Scale document](https://docs.google.com/document/d/1KrAcBsrdQghJ2enxkeDJY6uyN9U7WB6Sg_iWKUgKYEg/edit?usp=sharing) to wiki -- maybe? 

☐ clean up, update, and improve content on wiki

☐ axons of in/ex neurons also colored red/blue as their cell bodies are

☐ snap to position buttons for brain (e.g., top view, side view left, side view right, etc.)

☐ Improve refractory periods
1) Include the ability to set the "refractory period" duration in the "Activation function settings" The current one is a "hard refractory period".
2) Also add a more realistic neuronal refractory period which works in parallel with the hard limit (current). For example, which degrease the membrane potential quite low after firing, which has a similar impact to hard refractory periods. This would come into play after the hard refractory period.

Maybe someday
-----
☐ Make display only a plugin for BRIAN: 
* This link describes the tools we will likely use to talk between external stuff like inputs, sensors, outputs to javascript, and BRIAN: https://brian2.readthedocs.org/en/latest/advanced/interface.html?highlight=interface
* Interfaces: the CherryPy package can be used to write HTML interfaces to Brian simulations (running locally or on a web server). There are also a number of third-party packages available for graphic interfaces: http://www.cherrypy.org/

**STDP**

- implement Spike-timing dependent plasticity, and a learning task. -reinforcement-stdp?
- update connection weights, based on firing patterns.