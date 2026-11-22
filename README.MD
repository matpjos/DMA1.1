Simple project to learn DMA.

enable USART2-Rx DMA in circular mode in STM32CubeMX; 

HAL_UART_Receive_DMA(&huart2, rxBuffer, 10);
Receive 10 elements. 

in the HAL_UART_RxCpltCallback section 
toggle PA5