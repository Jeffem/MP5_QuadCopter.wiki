Welcome to the MP5_QuadCopter wiki.

MP5_QuadCopter is a branch derived from MatrixMilot/MatrixPilot dedicated to
control a multicopter aircraft with an UDB5 autopilot.

Before committed this important modification, some steps will be done to arrive progressively to the objective.

Some general purpose changes are proposed:  
1.  Waiting for PLL to lock, as recommanded by Microchip (cf DS70188E-page 17-16)
1.  Define constant timings, like PID_HZ, to replace "hard" numbers, like 40, in the code
1.  Check that divisors are different of zero before calling a division
1.  Reserve

Now, go to quadcopter improvements:
1.  MPU at 1 kHz
1.  MPL3115 barometer
1.  Lidar Lite integration
1.  Specific motors control
1.  Inner loops to improve attitude control
1.  Throttle control
1.  Height/altitude fusion
1.  Ground speed control
1.  horizontal position control
