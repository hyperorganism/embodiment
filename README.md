# Embodiment

How do body mechanics and interactions with the environment produce behavior or reduce the work required of a controller? Covers passive movement, self-modeling and adaptation to bodily damage.

## Body dynamics and regulation

- **Ultrastability and the Homeostat** - When essential variables leave acceptable bounds, a second feedback process changes the system's parameters. Ashby's four-unit machine demonstrates adaptation through finding a stable configuration. [Ashby 1960](<https://www.ashby.info/Ashby%20-%20Design%20for%20a%20Brain%20-%20The%20Origin%20of%20Adaptive%20Behavior.pdf> "Design for a Brain; Chapman & Hall (second edition)").
- **Braitenberg vehicles** - Thought experiments construct increasingly elaborate behavior from simple mechanisms. They connect synthetic machines with psychological interpretations of behavior; the book's vehicles are hypothetical constructions. [Braitenberg 1984](<https://mitpress.mit.edu/9780262521123/vehicles/> "Vehicles: Experiments in Synthetic Psychology; MIT Press").
- **Passive dynamic walking** - Leg geometry and mechanics support a stable walking cycle down a shallow slope without active control. Physical prototypes exploit gravity as the energy source and body dynamics as part of the control solution. [McGeer 1990](<https://doi.org/10.1177/027836499000900206> "Passive Dynamic Walking; Int. J. Robot. Res.").
    - **Powered walking on level ground** - Three robots used powered versions of passive walkers. The Cornell biped used 11 W at 0.4 m/s. Its total energy divided by weight times distance was about 0.2, close to the human estimate. [Collins et al. 2005](<https://groups.csail.mit.edu/robotics-center/public_papers/Collins05.pdf> "Efficient Bipedal Robots Based on Passive-Dynamic Walkers; Science").
- **Soft robotic maze escape** - An asymmetric elastomer ribbon turns and snaps away from obstacles, escaping tested mazes where symmetric designs become trapped. Body mechanics replace onboard control; the maze experiments use a 120°C heated surface. [Zhao et al. 2023](<https://pmc.ncbi.nlm.nih.gov/articles/PMC10491293/> "Physically intelligent autonomous soft robotic maze escaper; Science Advances").

## Body design and adaptation

- **Mechanical copying** - Shaking loose pieces on a track did not make them link. Adding a hooked AB or BA pair made adjacent pieces link in the same order as the seed. The pieces could slide but could not pass one another, so the starting order limited the number of copies. [Penrose and Penrose 1957](<https://fab.cba.mit.edu/classes/865.24/topics/self_replication/Penroses.pdf> "A Self-reproducing Analogue; Nature").
- **Evolving virtual creatures** - Genetic search jointly evolves articulated bodies and neural controllers in simulated physics. Swimming, walking, jumping and following emerge under researcher-specified fitness functions. [Sims 1994](<https://www.karlsims.com/papers/siggraph94.pdf> "Evolving Virtual Creatures; SIGGRAPH"); [video](<https://www.karlsims.com/evolved-virtual-creatures.html>).
    - **Competition between virtual creatures** - Simulated creatures scored higher by ending closer to a cube and keeping a rival farther away. Some blocked access or batted the cube aside. The two lineages traded the lead in some runs. In others one stayed ahead. [Sims 1994](<https://www.karlsims.com/papers/alife94.pdf> "Evolving 3D Morphology and Behavior by Competition; Artificial Life IV").
- **Evolved physical robots** - Bodies and controllers evolve for locomotion in simulation. Three printed robots reproduce the resulting movements after motors are inserted by hand. Slipping causes travel distances to differ from simulation. [Lipson and Pollack 2000](<https://doi.org/10.1038/35023115> "Automatic design and manufacture of robotic lifeforms; Nature").
- **Self-reproducing modular robots** - Four motorized cubes assemble a functional copy in 2.5 minutes. Module controllers execute preset motion schedules. People replenish cubes at two feeding sites, and the baseplate supplies power. [Zykov et al. 2005](<https://doi.org/10.1038/435163a> "Self-reproducing machines; Nature").
- **Robot self-modeling** - A four-legged robot tests actions that discriminate candidate models of its body, then uses a model to generate gaits. After a leg segment is removed, revised models support compensatory walking. [Bongard et al. 2006](<https://doi.org/10.1126/science.1133687> "Resilient Machines Through Continuous Self-Modeling; Science").
- **Vision from a tail graft** - After native eye removal, 6/31 tadpoles whose grafts innervated trunk and spine learned to avoid red light on both days, versus 0/36 blind controls and 0/32 with grafts innervating the stomach. Another learned without detectable graft innervation. [Blackiston and Levin 2013](<https://pmc.ncbi.nlm.nih.gov/articles/PMC3587383/> "Ectopic eyes outside the head in Xenopus tadpoles provide sensory data for light-mediated learning; J. Exp. Biol.").
    - **Graft innervation** - Zolmitriptan, a serotonin agonist, promoted nerve growth. Treated tadpoles with innervated grafts learned significantly more often than blind controls. Untreated recipients showed no significant gain. No direct test compared learning rates in the graft groups. [Blackiston et al. 2017](<https://www.nature.com/articles/s41536-017-0012-5> "Serotonergic stimulation induces nerve growth and promotes visual learning via posterior eye grafts in a vertebrate model of induced sensory plasticity; npj Regenerative Medicine").
- **Intelligent trial and error** - A behavior map computed before deployment guides rapid adaptation after damage. Tests use a physical hexapod and a simulated arm; recovery reuses prior search rather than discovering all behaviors after injury. [Cully et al. 2015](<https://doi.org/10.1038/nature14422> "Robots that can adapt like animals; Nature").
- **Robot metabolism** - Motorized magnetic links form larger 3D bodies and replace a depleted part with a supplied module. Operators command each physical demonstration, including the use of preset motion scripts. [Wyder et al. 2025](<https://pmc.ncbi.nlm.nih.gov/articles/PMC12266095/> "Robot metabolism: Toward machines that can grow by consuming other machines; Science Advances"); [code](<https://github.com/RobotMetabolism>).

## Open questions

- Which behavioral capacities survive changes in the body or environment beyond those used in design and training?
- How much recovery comes from body dynamics, online inference or an externally computed repertoire?

## Related topics

- [Hyperorganism](https://hyperorganism.github.io/)
- [Soft-body computation](https://hyperorganism.github.io/unconventional-computing/#physical-and-biological-computations) - A body can supply dynamics for a trained readout; the readout and drive remain part of the apparatus.
- [Biohybrid systems](https://hyperorganism.github.io/biohybrid-systems/) - Living actuators and neural interfaces add integration questions.
- [Strandbeest](https://hyperorganism.github.io/systems-aesthetics/#bodies-and-living-materials) - Mechanical behavior also has an artistic lineage.
- [Basal Cognition](https://hyperorganism.github.io/basal-cognition/)
