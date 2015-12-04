Here we will describe the plans for this project along with current status and next steps.

Task list
-----
Key:   ☑ Task we did | ☐ To-do | ☒ Task we decided not to do

☑ human inter-region connectivity

☑ Move [readme](https://github.com/tvachnad/Neural-Network/blob/master/README.md) to wiki, include only link to wiki alone in original. 

☑ Move [todo](https://github.com/tvachnad/Neural-Network/blob/master/TODO.md) to wiki, delete original

☑ Move [Instruction document](https://docs.google.com/document/d/1KPssdV8hm9OyyBiSqndyIYOdPvFuAqYa62UUiR05qcQ/edit?usp=sharing) to wiki

☐ Move [Scale document](https://docs.google.com/document/d/1KrAcBsrdQghJ2enxkeDJY6uyN9U7WB6Sg_iWKUgKYEg/edit?usp=sharing) to wiki -- maybe? 

☑ axons of in/ex neurons also colored red/blue as their cell bodies are

☐ snap to position buttons for brain (e.g., top view, side view left, side view right, etc.)

☐ Add BOLD neurovascular coupling cloud, generated based on spike-rate.

☐ Add phase of rsfMRI for in/ex ratio

☐ Using total activity of each voxel in fRMI data, adjust probability of firing for each spatially corresponding neuron

☐ Improve refractory periods
1) Include the ability to set the "refractory period" duration in the "Activation function settings" The current one is a "hard refractory period".
2) Also add a more realistic neuronal refractory period which works in parallel with the hard limit (current). For example, which degrease the membrane potential quite low after firing, which has a similar impact to hard refractory periods. This would come into play after the hard refractory period.



☐ Realistic inhibitory/excitatory population statistics

It seems the first four bullets below can be modeled in our network in a straightforward way

1. Excitatory are roughly %80 of neurons, inhibitory %20.

2. Excitatory neurons form a greater percentage long-range connections. Inhibitory neurons make more local connections. We could make the distributions biased in this way.

3. Inhibitory are about 10-15x more connected than excitatory. We could do this as well.

4. Inhibitory neurons, while fewer in number, displayed a much richer diversity of firing types and morphology. To model this, we could increase the range in connectivity types (e.g. 30-100 connections for inhibitory, or 6-15 for excitatory).

5. Excitatory do not ever form connections to excitatory somata (cell bodies), but maybe axons? - this is a limited subset, so maybe we shouldn't bother to model it? Just to elaborate on the 5th bullet, there are roughly these 11 types of neuron to neuron connections which occur in biology:

	a. axo-dendritic (ex->in, in->ex, in->in, ex->ex) * This the normal one we model

	b. axo-somatic (ex->in, in->ex, in->in) - notice the missing combo here. * This is very similar to the normal one we model, though the axon has a greater and more linear impact on firing potential here than with the axo-dendritic.

	c. axo-dendritic (ex->in, in->ex, in->in, ex->ex) * This one would require adding the axon's input after the threshold has kickstarted a firing event.

	d. To give you a picture of what a,b,c look like, here is a diagram:  https://upload.wikimedia.org/wikipedia/commons/a/a9/Complete_neuron_cell_diagram_en.svg 

Algorithmically, I think 1,2,3) can all collapse down to axo-dendritic.

To conclude, in addition to adding our macro-connectivity (csv/text files), we can tune the network using the first four points above, but skip the 5th one.

The blue brain paper http://www.cell.com/cell/abstract/S0092-8674%2815%2901191-5 says

"facilitation from inhibitory neurons is around two times stronger than from excitatory neurons".

observed in the model the emergent pattern that: the anti-correlated inhibitory activity canceled the highly correlated excitatory activity.



# Potential Network Modifications (older needs updating)

**Threshold**

- each neuron has to receive a certain # of signals to fire.
- build-up of signals has to equal firing threshold.
- non-negative value that stores # of signals received = acc.
  - multiplies 0.9 with acc (decays at a constant rate)
    - adds 1/6 if a signal is received (enough to outweigh decay)
      - when it hits the firing threshold it will fire

- refractory period = 5 seconds (default), can be modified.	

```
m ← max(m + signals(now) - 0.1, 0) // decay cannot make value less than 0
if m >= 3 && enough time has passed // refractory period
	then
		m ← 0
		signal
```

- should result in less signals
- calculate average signals received per neuron
  - threshold & refractory period can be modified in real time.

**Weights**

- Human Like Connectivity
  - neuron randomly chooses their number of connections from a power-law distribution.
    - few neurons have many connections, most neurons have few connections.
    - what happens to max distance allowed for connection?
  - graphical interface allowing to specify the distribution.
  - make connectivity look like human brain connectivity matrices.
  - primary sensory inputs, motor (decision) outputs.
  - one directional connection.   

- randomly assign weights to connections.
  - modify above to
    - mi ← max(mi + SUM0,connections.length(wi*signalsi(now)) - 0.1, 0)
	
- initialization
  - eventually: interaction of weight and distance between neurons
  - eventually: bell curve probability of weights 
- 0-5-10 probability increases - higher at 5 then 0 and 10

**Inhibitors**

- 20% of neurons are inhibitors
- inhibitors can have a larger weight value than excitatory
  - 0-p of positive and 0-n of negative and possibly modify these values
- neuron has boolean: inhibitor true/false
  -eventually: colorful difference between inhibitory and excitatory signals


Maybe someday
-----

☐ STDP
- implement Spike-timing dependent plasticity, and a learning task. -reinforcement-stdp?
- update connection weights, based on firing patterns.

☒ Make display only a plugin for BRIAN: 
* This link describes the tools we will likely use to talk between external stuff like inputs, sensors, outputs to javascript, and BRIAN: https://brian2.readthedocs.org/en/latest/advanced/interface.html?highlight=interface
* Interfaces: the CherryPy package can be used to write HTML interfaces to Brian simulations (running locally or on a web server). There are also a number of third-party packages available for graphic interfaces: http://www.cherrypy.org/

