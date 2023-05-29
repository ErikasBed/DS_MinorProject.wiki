Inverse kinematic model is a representation of the steering control through the lenses of kinematic domain, taking into account the angles of each carts in the train chain, and the desired steering angle. This model is build in the Simulink environment. There are 4 (3) inputs: the desired angle that chain of carts should turn to δc, Yaw angle of the tractor Ɵ0, Yaw angle of the 2nd unit Ɵ1 and Yaw angle of the 3rd unit Ɵ2, in case there is a single tractor and two carts. All of these inputs are set using potentiometer. There are 5 more so stated inputs, however, they are more like a constant values, as for this project some simplifications were made, so it does not take into an account the change in the velocity of the tractor, 2nd and 3rd units, V0,V1 and V3 respectively. Moreover, the distance between rear axle & hitch L0b, wheelbase of tractor L0f and wheelbase of the trailing units L1f are all considered to be constants.

𝛾_1=𝜃_0−𝜃_1
𝛾_2=𝜃_1−𝜃_2

