

# SD Card Detection and Error Handling

## Overview

The SD card detection functionality in VexUF ensures that the system correctly handles the presence and absence of an SD card during runtime. This feature is essential for reliable data storage and retrieval. The functionality is managed through a combination of GPIO pin state checks and FATFS operations, with error handling mechanisms in place to address SD card issues.

### SD Card Detection Logic

The SD card detection is handled primarily in the `SDCard_checkCard()` function, which is called in the main loop of the application. This function checks the state of the SD card detection pin to determine whether the SD card has been inserted or removed and updates the system status accordingly.

#### `SDCard_checkCard()` Function

```c
void SDCard_checkCard(void) {
    GPIO_PinState sdio_det = HAL_GPIO_ReadPin(SDIO_DET_GPIO_Port, SDIO_DET_Pin);

    if (vexuf_status.sd_card_present && sdio_det == GPIO_PIN_RESET) {
        // The card is marked to be present and is still present.
        return;
    } else if (vexuf_status.sd_card_present && sdio_det == GPIO_PIN_SET) {
        // The card is marked present, but it's no longer present
        vexuf_status.sd_card_present = false;
        f_mount(NULL, (TCHAR const*)"", 1); // Unmount the filesystem
    } else if (!vexuf_status.sd_card_present && sdio_det == GPIO_PIN_RESET) {
        // The card is marked not to be present, but now it is.
        // Attempt to mount the SD card
        if (SDCard_MountFS() == FR_OK) {
            vexuf_status.sd_card_present = true;
            vexuf_status.sd_card_error = false;
            return;
        }
    }
    vexuf_status.sd_card_error = true;
}
```

#### Function Details:
- **Card Present and Inserted**: If the system already knows the card is present and the detection pin still indicates that the card is inserted, the function returns without any action.
- **Card Present but Removed**: If the system believes the card is present, but the detection pin indicates removal, the function unmounts the filesystem and updates the system status to reflect that the card is no longer present.
- **Card Not Present but Inserted**: If the system thinks the card is not present, but the detection pin indicates insertion, the function attempts to mount the filesystem. If successful, the status is updated to reflect that the card is present and error-free.
Card Error: If any of the checks fail, the function sets the vexuf_status.sd_card_error flag to indicate a problem with the SD card.

### Error Handling
When the system detects an SD card error, and the device is configured to handle such errors (`outputConfig.error_on_no_sd` is `true`), the `SDCard_HandleError()` function is invoked.

#### `SDCard_HandleError()` Function
```C
void SDCard_HandleError(void) {
    if (!outputConfig.error_on_no_sd) return;

    FR_Status = FR_NOT_READY;

    OUTPUT_buzzOnError();
    TIMERS_Stop();
    PWM_deinit();

    while (FR_Status != FR_OK) {
        Indicators_setStatus(IndError, IndOFF);
        Indicators_setStatus(IndSdio, IndON);
        HAL_Delay(300);
        Indicators_setStatus(IndError, IndON);
        Indicators_setStatus(IndSdio, IndOFF);
        HAL_Delay(300);
        if (vexuf_status.sd_card_present && HAL_GPIO_ReadPin(SDIO_DET_GPIO_Port, SDIO_DET_Pin) == GPIO_PIN_SET) {
            vexuf_status.sd_card_present = 0;
        }
        if (!vexuf_status.sd_card_present && HAL_GPIO_ReadPin(SDIO_DET_GPIO_Port, SDIO_DET_Pin) == GPIO_PIN_RESET) {
            FR_Status = FR_OK;
        }
    }
    Indicators_setStatus(IndError, IndOFF);
    Indicators_setStatus(IndSdio, IndOFF);
    vexuf_status.sd_card_present = 1;
    vexuf_status.sd_card_error = 0;
    TIMERS_Start();
    PWM_init();
}
```

#### Function Details:
- **Initial Check**: The function first checks if the device is configured to handle SD card errors. If not, it exits early.
- **Error Indication**: If an error is detected, the function sets the FR_Status to FR_NOT_READY, triggers a buzzer to indicate the error, and stops all timers and PWM operations.
- **LED Indicators**: The function enters a loop where it blinks LEDs to signal the SD card issue. It continues checking the SD card state until the card is removed and reinserted correctly.
- **Recovery**: Once the card is reinserted and detected, the function turns off the error indicators, resets the SD card status flags, and restarts the timers and PWM operations, allowing the main loop to resume normal operation.

### Integration in the Main Loop

In the main loop of the application, it typically calls `SDCard_checkCard()` to update the SD card status, followed by a conditional call to `SDCard_HandleError()` if an error is detected.

```C
while (1) {
    // Other application logic...

    SDCard_checkCard();

    if (vexuf_status.sd_card_error && outputConfig.error_on_no_sd) {
        SDCard_HandleError();
    }

    // Continue with the main application routine...
}
```

### Sequence Diagram:

![SDIO](https://github.com/user-attachments/assets/b5ffab16-e7f3-4ee5-b3c4-bff43043ed6c)


### Conclusion
This SD card detection and error handling mechanism ensures that VexUF can robustly manage SD card operations during runtime. By correctly identifying card insertion and removal events and providing a clear error handling strategy, the system remains reliable and responsive to user actions.