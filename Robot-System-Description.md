* Drivebase -- drive robot including closed-loop control (probably position and speed)
  * Actuators: 2 Spark Max/Neos on each side; 1 pneumatic (for shifter)
  * Sensors: external encoders (1 per side, connected to lead Spark Max/Neo)
* Collector -- get power cells into the robot
  * Ground pick-up -- grab power cells from the ground
    * Actuators: 1 Talon SRX/SIM (to spin); 1 pneumatic (to deploy and retract)
    * Sensors: none (no closed-loop control needed, so no encoders even)
  * Singulator -- help line up power cells to prepare them for shooter (indexer part)
    * Actuators: 2 Talon SRX/SIM (to spin, working together for additional power)
    * Sensors: likely none (no closed-loop control needed, so no encoders even); possibly a bunch of banner sensors if we find that it's not sufficient to do power cell counting just in the indexer
* Shooter -- shoot power cells
  * Indexer -- feed power cells one-by-one from collector 
    * Actuators: 1 Spark Max/Neo
    * Sensors: built-in encoder or possibly mag encoder instead; 1-2 banner sensors to track number of power cells in robot
  * Shooter -- shoot power cells from indexer out of robot
    * Actuators: 1-2 Spark Max/Neos (to spin, working together for additional power)
    * Sensors: built-in encoder to do closed-loop speed control (probably only one for "lead" and if second, have follow)
* Climber -- hoist robot up on switch
  * Actuators: 1 pneumatic
  * Sensors: none
* Sucker system -- enable better pushing or staying in place while shooting
  * Actuators: 2 Talon SRX/SIMs (working together for sufficient power, not operating independently)
  * Sensors: none
* Vision -- provide automated detection of info and possibly improve driver view
  * Actuators: Talon SRX hooked up to two light sources (one green, one white) such that "forward" illuminates one and "reverse" illuminates the other
  * Sensors: camera for vision target detection for outer port; camera for control panel; maybe camera for driver vision
* Spinner -- move control panel (lower priority, may not be implemented for first event)
  * Actuators: Talon SRX/SIM
  * Sensors: encoder