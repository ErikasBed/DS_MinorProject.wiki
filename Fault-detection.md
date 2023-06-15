There are 3 forms of fault detection implementented.

# Motor control fault
If the master (first truck node) control sends out a PWM signal with a duty cycle higher than 65% but no movement is registered for a set amount of time a wire break is assumed. Motor control is passed on to the second truck node.

# Potentiometer fault
If an abrupt change in potentiometer is registerd (>650/cycle) an wire break is registered and the calculation algorithm switches to the redundant potentiometer.

# Master CAN fail
If the second truck node misses a synchronization message of the master (first truck node) a CAN fail is assumed and the second truck node will take on the master role.