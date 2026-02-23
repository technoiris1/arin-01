ARIN-01
<br>
This is my attempt at making a 3D printed RC plane.
<br>
-manan

## entry 1
Alright so i love aircrafts and i have been consuming content related to them a lot lately. So i thought of making a rc plane which i can fly and do cool stuff with. So yeah.
Right now im thinking to design a custom body and 3d print it. Use a brushless motor at the front, similar to cessna 170. So a single propeller design.
Then 4 sg90- one for the rudder, one for elevator and 2 for ailerons.
Then I have a 2200 mAh 35c 3s lipo battery so I'm gonna use it.
now for the communication- I saw everywhere that usually transmitters and receiver sets are used but they are kinda expensive and not available everywhere and my goal behind making open source hardware is to make it in a way that anyone can start making them- so we will rawdog it. We'll use pi pico's with nrf modules rn(ik they're not the best but im self funding this project and i have a couple of extra lying around so yeah :sob:) So yeah, gonna make a communication system with 2 pi picos and nrf modules which will control the servo motors and the brushless motor.

So now the todo looks like- design a proper body and print it. get parts which i dont have like brushless motor, esc and servos, then make the electronics system.

over'n'out

## entry 2
alrighty so i have started working kinda, my exams end in 3 days and i'll lockin completely after that. I want this thing to be airborne by march 15th.
So for the controller/transmitter- we're using a pi pico and nrf module based platform with 2 dual axis joysticks. I'll most probably used a prototype board and then 3d print a case for it once we settle with it. rest everything is sorted- we're using a brushless motor, an esc, 4 sg90's and a 3s lipo battery. There will be another pi pico in the plane with another nrf module which will handle the communication aspect.
