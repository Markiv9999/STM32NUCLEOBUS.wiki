

The I2C class exists as a wrapper for the initialization of the STM32 I2C buses and a wrapper for the HAL_I2C_Master_Transmit and HAL_I2C_Master_Receive functions.

The functions are as follows

I2C::I2C(int I2CInstanceNo, int mode) Constructor of the class initializing all variables. Pass the I2C bus instance no and speed mode to it. Select I2C instance no from {1,2,3} and mode from {1=normal(100kbps), 2=fastmode(400kbps), 3=fastmodeplus(1Mbps)}. In any other case compiler should be throwing an error because I2C will be uninitialized
