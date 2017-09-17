Welcome to the MP5_QuadCopter wiki.

MP5_QuadCopter is a branch derived from MatrixMilot/MatrixPilot dedicated to
control a multicopter aircraft with an UDB5 autopilot.

Before committed this important modification, some steps will be done to arrive progressively to the objective.

Some general purposes are proposed 
## 1- Waiting for PLL to lock, as recommanded by Microchip (cf DS70188E-page 17-16)
## 2- Define constant timings, like PID_HZ, to replace "hard" numbers, like 40, in the code
## 3- Check that divisors are different of zero before calling a division
## 4- 