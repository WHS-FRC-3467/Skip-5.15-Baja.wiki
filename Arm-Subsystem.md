Placeholder for Arm subsystem

## **To zero the CANcoder for the arm**
1. Hold the arm box tube rails to be directly parallel with the ground
2. In Phoenix Tuner, go to the arm encoder (CAN ID: 18) and press the zero button (incl pic here)
3. Go to the config tab, hit refresh and copy the mag offset (pic)
4. Multiply by -1 and paste this number into the `kSubSysConstants.kEncoderConfig.MagnetSensor.MagnetOffset = X.XXXXX;`
5. Verify the Arm is at 0 rot when horizontal, and .25 rot when vertical via the position readout on Phoenix Tuner or AScope

## **To tune Arm MotionMagicTorqueCurrentFOC gains**
1. Set all gains to 0
2. Hold the arm completely horizontally, using a torque current request slowly increase current until the Arm can maintain its position at horizontal without any support. 
3. XXX

## **If the arm encoder reads a weird position**
While working on the robot at one point, the reported position of the encoder read very differently after deploying new code. Upon further inspection through Phoenix Tuner, running the self-test revealed that the reported Position =/= Absolute Position. I'm not certain why these numbers are different or how to properly sync them but here is how it got fixed. 
1. Update the CANcoder with the latest software in Phoenix Tuner. 
2. Refresh the self-test and check if the position and absolute position are the same.
3. Re-deploy code to the robot and verify that the Arm current position is within the normal range (0.0 - 0.4 rot)