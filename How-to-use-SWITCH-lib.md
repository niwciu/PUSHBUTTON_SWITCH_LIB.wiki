### Switch Module

1. Include the necessary files in your project:
   - `switch.h`
   - `switch.c`
   - `switch_GPIO_interface.h`

2. Depending on your project's needs, you can reconfigure the time slots for debouncing, first repetition, continuous repetition, long push, and short push.
3. Initialize the switch using `init_switch` function. Example:

    ```c
    SWITCH_TypDef mySwitch;
    init_switch(&mySwitch, switch_ON_callback, switch_OFF_callback, switch_GPIO_interface_get);
    ```

4. Periodically check the switch state using `check_switch`:

    ```c
    check_switch(&mySwitch);
    ```

5. Implement your callback functions for switch events.

## Notes

- Make sure to include the necessary dependencies for GPIO and timer interfaces as per your hardware platform.
- Adjust debounce and repetition settings based on your application requirements.

