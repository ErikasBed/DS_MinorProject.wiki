Inverse kinematic model is a representation of the steering control through the lenses of kinematic domain, taking into account the angles of each carts in the train chain, and the desired steering angle. This model is build in the Simulink environment. There are 4 (3) inputs: the desired angle that chain of carts should turn to δ<sub>c</sub>, Yaw angle of the tractor Ɵ<sub>0</sub>, Yaw angle of the 2nd unit Ɵ<sub>1</sub> and Yaw angle of the 3rd unit Ɵ<sub>2</sub>, in case there is a single tractor and two carts. All of these inputs are set using potentiometer. There are 5 more so stated inputs, however, they are more like a constant values, as for this project some simplifications were made, so it does not take into an account the change in the velocity of the tractor, 2nd and 3rd units, V<sub>0</sub>,V<sub>1</sub> and V<sub>3</sub> respectively. Moreover, the distance between rear axle & hitch L<sub>0b</sub>, wheelbase of tractor L<sub>0f</sub> and wheelbase of the trailing units L<sub>1f</sub> are all considered to be constants.

Picture below represents the more detailed representation of previously mentioned inputs.

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/3fe0ba42-a5fb-40e0-a4fe-71c6b77bf7bc)


To begin with kinematic models, the articulation angles between the tractor and 2nd unit 𝛾<sub>1</sub> and between 2nd unit and 3rd unit 𝛾<sub>2</sub> has to be calculated using these equations:

𝛾<sub>1</sub>=𝜃<sub>0</sub>−𝜃<sub>1</sub>

𝛾<sub>2</sub>=𝜃<sub>1</sub>−𝜃<sub>2</sub>

Picture below shows how 𝛾<sub>1</sub> (Gamma1) and 𝛾<sub>2</sub> (Gamma2) are executed in Simulink environment:

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/1e06089f-a32c-40fd-a215-3f56609ea887)

Furthermore, to successfully incorporate the kinematic model with two articulation points into control architecture, six more equations has to be achieved:

Second trailer Yew rate:

θ(dot)<sub>2</sub>= abs(v<sub>2</sub>)*tan(δ<sub>c</sub>)/ L<sub>1f</sub>

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/196ee200-9370-430a-b48f-46150486fbc3)


First trailer Yew rate:

θ(dot)<sub>1</sub>= sign(v<sub>2</sub>) * sign(L<sub>0b</sub>) * (-(v<sub>2</sub>/L<sub>0b</sub>) * sin(γ<sub>2</sub>)+(L<sub>1f</sub> /L<sub>0b</sub>) * (θ(dot)<sub>2</sub>) * cos(γ<sub>2</sub>))

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/e1ada750-7cbc-4608-932f-93a19d10c597)


First trailer local velocity:

v<sub>1</sub> = v<sub>2</sub> * cos(γ<sub>2</sub>) + L<sub>1f</sub> * (θ(dot)<sub>2</sub>) * sin(γ<sub>2</sub>)  

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/7bd54606-5ced-4a95-930d-4f9400aa1f7b)


Tractor local velocity:

v<sub>0</sub> = v<sub>1</sub> * cos(γ<sub>1</sub>) + L<sub>1f</sub> * (θ(dot)<sub>1</sub>) * sin(γ<sub>1</sub>)  

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/a7883c7b-3139-4cba-85a4-1ab271fbf21b)


Tractor yaw rate:

θ(dot)<sub>0</sub>= sign(v<sub>1</sub>) * sign(L<sub>0b</sub>) * (-(v<sub>1</sub>/L<sub>0b</sub>) * sin(γ<sub>1</sub>)+(L<sub>1f</sub> /<sub>L0b</sub>) * (θ(dot)<sub>1</sub>) * cos(γ<sub>1</sub>))  

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/7df080e4-ffda-433b-8fdd-909e6e369451)


Steer angle at steer axle:

δ<sub>I2K</sub> = tan-(L<sub>0f</sub> * θ(dot)<sub>0</sub>/v<sub>0</sub>) 

![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/5252d5b3-3fba-45ee-ba04-77abc781986a)


In overall, the inverse kinematic model in the Simulink environment looks like this:


![image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/62919c98-b8c6-44e2-98d0-87aeaad6e8c0)
