Please excuse the state of this guide. Being the sole maintainer and contributor of this project (among other projects and commitments), means I'm unable to do full justice to the user guide. Feel free to contribute or to [mailto:joel@fruitionnz.com email me] questions about sections that are unclear or are of particular interest.

## Concepts

### The Instance execution loop
A dispersal model can have a number of "instances". Each instance is a unique combination of parameters (if you've set up a range of parameters to simulate, i.e. for sensitivity analysis) and a management strategy.

Each instance runs a number of "replicates". When a replicate is run, it goes through each timestep, and then splits the execution of that timestep into lifestages. When a lifestage is run, the various events associated with it are processed in sequential order.

After all lifestages are executed (i.e. just before transitioning to the next timestep), and if there is an associated [[Management Strategy]] for the instance, then the appropriate treatments are applied to each lifestage distribution map.

