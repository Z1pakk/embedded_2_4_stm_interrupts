# 2.4 Hardware Interrupts and Debounce

Pressing KEY (PA0) toggles the LED (PC13) and increments `count_clicks`.

**Board:** BlackPill STM32F411CEU6 · **Button:** PA0 → GND · **LED:** PC13, active-low

## CubeMX

- **PA0:** `GPIO_EXTI0`, falling edge, pull-up
- **PC13:** `GPIO_Output`, initial level High (LED off)
- **NVIC:** EXTI line0 interrupt enabled
- **SYS:** Debug = Serial Wire

![Pinout](images/cubemx_settings.png)
![PA0](images/PA0_settings.png)
![NVIC](images/nvic_settings.png)

## How it works

1. **Callback:** checks the pin, masks EXTI0 (`EXTI->IMR`), sets a `volatile` flag.
2. **Loop:** on flag → toggle LED, `count_clicks++`.
3. **Debounce:** after the button stays released for 50 ms, clear pending, unmask EXTI0.

`#define DEBOUNCE_ON 0/1` in `main.c` turns debounce off/on.

## Test: 20 presses (Live Expressions)

| Mode | Counted |
|------|---------|
| Without debounce | **23** |
| With debounce | **20** |

![Without debounce](images/clicks_without_debounce.png)
![With debounce](images/clicks_with_debounce.png)

## Why falling edge

Pull-up keeps PA0 **High**. Pressing the button connects it to GND, so the pin goes **High → Low**, a falling edge. This fires at the moment of press. A rising edge would fire only on release.

## Files

- `project/2_4_stm_interrupts.ioc`: CubeMX config
- `project/Core/Src/main.c`: code
- `project/STM32CubeIDE/`: import in CubeIDE (File → Import → Existing Projects)
