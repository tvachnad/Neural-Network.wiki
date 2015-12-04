Whole Brain Neural Network Model
==============

Realistic macro-connectivity
------
Macro-level whole brain network dynamics between regions can be modeled by a network of smaller regions, themselves compose of many fewer neurons. For example, a human brain with 86 billion neurons, clustered into 100 regions would have roughly 860 million neurons per region. Our model with 86,000 neurons in the whole brain would match the inter-region connectivity proportionally, but each single region would have only 860 neurons. We can thus design our neural network to model such a system of networked activity dependent regions.To match the model to functional connectivity data derived from human rsfMRI data, the initial connectivity and weight distribution of the inter-region connectivity starting neural network mimics that derived from the clustered grand average rsfMRI functional connectivity between brain regions, as measured across all subjects in the ketogenic and glucogenic groups. In human brain, such regions are naturally networked and known to function in complex hierarchical clusters. The starting weight parameters between regions in the neural network will thus match an estimate of macro-level structural connectivity between regions the human brain, and thus also for the weight distributions for various other graph statistics. Initialization of the network with these macro-scale parameters is accomplished by generating clusters of neurons dispersed stochastically around the xyz coordinates for the centers for each of the real human brain regions. Within each region, neurons are connected stochastically with known constraints, such as weights and connections varying proportional to Euclidian distance between neurons. Importantly, between regions, connectivity will be stochastically initialized based on the known inter-region connectivity between human brain regions (via DTI or rsfMRI). Thus, we generate a spiking network, with a shape and proportional connectivity similar to the human brain, but merely scaled down in neuron number.


**An interactive 3D visualization of a neural network**

Neurons:
- Neurons can either be excitory or inhibitory.
- Every 5th neuron that is initialized is inhibitory making it 20% of the whole network. Inhibitory neurons are shown as red dots while excitory neurons are shown as blue dots.

Axons:
- 66% of the connections between neurons are one directional while the remaining 33% are bi-directional, which are randomly chosen.
- connection weights are assigned depending on the connection length, the longer the connections are the smaller the weights. For the purpose of randomness a number between 0 and 20% of the weight is either added or subtracted from the weight. 
``` 
var rand = (Math.random()*41+80)/100;
connectedAxon.weight = rand * (1/connectedAxon.cpLength);
``` 

Signals:
- when a neuron receives a signal it's potential energy(this.acc) increases by an amount of the connection weight multiplied by the signal weight, which can be adjusted from the settings.
excitor build function:

``` 
this.acc = this.acc + (this.prevReleaseAxon.weight * network_settings.signal_weight);
```
inhibitor build function:

``` 
this.acc = this.acc - (this.prevReleaseAxon.weight * network_settings.signal_weight);
```
- Once the accumulated potential energy of the the neuron passes the minimum threshold, which can be adjusted from the settings, the neuron firing function is activated. The higher the potential energy is, the higher the chance for the neuron to fire.
firing function:

``` 
var rand = Math.random();
			if(rand < this.acc){
				this.fired = true;
				this.acc = this.acc - 0.125; // resets energy of neuron
				// decrease energy level of astrocyte responsible for 
				// giving the neuron the energy it needed to fire
				this.releaseDelay = THREE.Math.randInt(100, 1000);
				return true;
			}
			else{
				return false; // didn't fire
			}
``` 

##Modifications during simulation

###Network Settings

- Max Signals - the maximum number of signals allowed to exist at once.
- Max Axon Distance - the farthest allowed connection a neuron can have.
- Max Neuron Connections - the maximum number of connections a neuron can have.
- Signal Min Speed/Max Speed - the speed of the signal.
- reload - in order for "Max Axon Distance" and "Max Neuron Connections" to take effect the network has to be re-rendered. All the other attributes take effect in real time.

###Astrocyte Settings

All attributes take effect in real time
- replenish energy amount - the amount of energy regenerated per turn. 
- energy regeneration time in ms - the time needed to regenerate that amount of energy.
- Threshold for energy regeneration - threshold at which energy regeneration starts. // no longer needed because there is constant energy regeneration.
Energy regeneration function settings:
(the amount of energy replenished changes over time depending on the settings below, "replenish energy amount" is changed accordingly)
- Minimum Threshold - the amount replenished never goes below this threshold.
- Maximum Threshold - the amount replenished never goes above this threshold.
- frequency for change in energy in ms - frequency that the changes occur.
- Amplitude - the amount that "replenish energy amount" will be changed by.

###Activation Function Settings

When neuron is ready to fire it fires with a probability equal to its energy level at that time.
- Firing Threshold - when the energy level of the neuron reaches this threshold the neuron fires.
- Signal Weight - the amount of energy that is added to a neuron when it recieves a signal.
- Decay Time in ms - the amount of time it takes neurons to decay.


###Visual Settings

Changing any of the following attributes will have no affect on network functionality:
- Signal Size
- Neuron Size
- Neuron Opacity
- Axon Opacity Mult
- Signal Color
- Excitor Color
- Inhibitor Color
- Axon Color
- Background

 # Network Modifications

**Activation Function**
- modify activation function in neurons.


**Astrocyte Energy Regeneration**

- accumulation rate //test
  - Option to regenerate as wave function over time.
- if it’s too high, they would never run out
- if it’s too low, the signals would still die out
- modify astrocyte initialized energy (currently set at max).
  - random between min and max provided values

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