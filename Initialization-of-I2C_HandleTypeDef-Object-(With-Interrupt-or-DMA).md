In order to use an I2C channel, we need to initialize the object referring to it in STM32CubeIDE.

This object is typically declared as `I2C_HandleTypeDef hi2c1`.

The STM32CubeIDE typically provides an initialization function `MX_I2C1_Init()`, initializing the modes of the class.


The function `HAL_I2C_Init` inside the if statement is present in `stm32l4xx_hal_i2c.c` inside the driver folder and sets the callback functions, timing and a few other details for I2C. Following this it calls `HAL_I2C_MspInit`, which is where the GPIO, Interrupt/DMA configurations are set up. 


`HAL_I2C_MSPInit` is a legacy weak function which can be overwritten by just declaring it in the code. If multiple instances of this are present at different places in code, which can happen if the cube IDE declares it in inside `stm32l4xx_hal_msp.c` and we have one declared in our I2C class, then the compiler shows an error.

Therefore, the default initialization pipeline is 


`MX_I2C1_Init[in main] --->  HAL_I2C_Init [in stm32l4xx_hal_i2c.c] ---> HAL_I2C_MSPInit [in stm32l4xx_hal_msp.c/cpp]`

When shifting the variables inside I2C class, this initialization turns into 


`i2c.Init() [called in main, defined in class, is the same as MX_I2C1_Init] --->  HAL_I2C_Init [in stm32l4xx_hal_i2c.c] ---> HAL_I2C_MSPInit [in class definition]`


Error_Handler is an empty function left to be defined by ourselves
