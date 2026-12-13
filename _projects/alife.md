---
title: "Evolving Artificial Life"
description: "Creating a world where simulated creatures must mutate and learn in order to survive as a species"
featured: false
order: 4
links:
  - url: https://github.com/logancostello/EvolutionSimulation
tags: [algorithms]
image: /assets/images/alife.png
---

I was curious about life, evolution, and natural selection, so I decided to create a simulation of it. In this simulation, there is food and creatures. The creatures must eat enough food in order restore their energy long enough to allow them to reproduce. Their brains are neural networks (sort of), and upon reproduction their children's brains are slightly mututed. 

Initially their brains are randomly configured, but as the fit survive and the unfit die, the population of creatures as a whole gets better and better at finding and eating food. Some creatures even learn to eat the energy dense dead bodies of other creatures rather than eat plants. During one occassion, I even witnessed omnivores that would go for the nearest food source, which is incredibly impressive given that the inputs to the brain is the distance and direction to the nearest food of each type, meaning their brains evolved a switch-like mechanism that allowed them to move toward the closest food without getting distracted by the other food. 

It's been a while since I worked on this project, but there are infinite possibilties for how the project could be expanded. Life is incredibly complex, and so are computer simulations with thousands of entities, meaning there are a lot of simulation and performance features to be added.  
