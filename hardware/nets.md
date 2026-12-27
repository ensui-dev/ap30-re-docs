# Connections

Every connection we know or suspect. Generated from [nets.tsv](data/nets.tsv), which also has the detailed notes. `U1` is
the main chip and its pins are ball numbers; the other references are on [Parts](parts.md).

A name such as `AMP_EN` describes the role. It is not from the manufacturer.


## Confirmed

Proven by the firmware or a measurement. The pin *number* at the far end can still be unknown.

| Name | Ends | Evidence |
|---|---|---|
| DAC_SCL | U1.C1, U4.SCL | [measured] [AP30] |
| DAC_SDA | U1.C2, U4.SDA | [measured] [AP30] |
| RTC_SCL | U1.D5, U3.6 | [AP30] |
| RTC_SDA | U1.E5, U3.5 | [AP30] |
| ENC_A | U1.B5, SW1.A | [AP30] |
| ENC_B | U1.C5, SW1.B | [AP30] |
| KEY_ADC | U1.H5, RN1.ADC | [AP30] [EVK] |
| BT_EN | U1.C3, U17.EN | [AP30] |
| BT_UART_TX | U1.D2, U17.UART_RX | [AP30] |
| BT_UART_RX | U1.D3, U17.UART_TX | [AP30] |
| LCD_RST | U1.A4, J1.RST | [AP30] |
| LCD_D0 | U1.A11, J1.LCD_D0 | [AP30] [EVK] |
| LCD_D1 | U1.A10, J1.LCD_D1 | [AP30] [EVK] |
| LCD_D2 | U1.B11, J1.LCD_D2 | [AP30] [EVK] |
| LCD_D3 | U1.C11, J1.LCD_D3 | [AP30] [EVK] |
| LCD_D4 | U1.A9, J1.LCD_D4 | [AP30] [EVK] |
| LCD_D5 | U1.B10, J1.LCD_D5 | [AP30] [EVK] |
| LCD_D6 | U1.C9, J1.LCD_D6 | [AP30] [EVK] |
| LCD_D7 | U1.A8, J1.LCD_D7 | [AP30] [EVK] |
| LCD_CS | U1.B8, J1.CS | [AP30] [EVK] |
| LCD_WR | U1.B9, J1.WR | [AP30] [EVK] |
| LCD_RS | U1.C8, J1.RS | [AP30] [EVK] |
| SD_CLK | U1.F4, J5.CLK | [AP30] [EVK] |
| SD_CMD | U1.E4, J5.CMD | [AP30] [EVK] |
| SD_D0 | U1.G3, J5.D0 | [AP30] [EVK] |
| SD_D1 | U1.F2, J5.D1 | [AP30] [EVK] |
| SD_D2 | U1.F3, J5.D2 | [AP30] [EVK] |
| SD_D3 | U1.G2, J5.D3 | [AP30] [EVK] |
| SD_DET | U1.B6, J5.CD | [AP30] |
| MIC | MK1.1, U5.MIC_IN? | [measured] |
| GND | TP2.1, TP3.1, TP5.1, J6.BAT- | [AP30 photo] |

## Inferred

At least one end is a guess. In KiCad these names start with `INF_` and are drawn dashed.

| Name | Ends | Evidence |
|---|---|---|
| BL_PWM | U1.A3, J1.BL | [AP30] [?] |
| I2S1_MCLK | U1.G1, U4.XTI/MCLK | [measured] [AP30] |
| I2S1_LRCK | U1.J3, U4.LRCK1 | [measured] [AP30] |
| I2S1_SCLK | U1.H1, U4.SCLK1 | [measured] [AP30] |
| I2S1_SDO | U1.J2, U4.SDIN1 | [measured] [AP30] |
| DAC_RST | U1.B4, U4.RESET | [measured] |
| AMP_EN | U1.J1, U6.EN | [measured] |
| MUTE | U1.A5, U6.MUTE? | [measured] |
| HP_DET_3V5 | U1.B7, J3.DET | [measured] |
| DAC_OUT_A | U4.AOUTA, U6.INL | [WEB] |
| DAC_OUT_B | U4.AOUTB, U6.INR | [WEB] |
| HP_L | U6.OUTL, J3.TIP_L, J4.L+ | [measured] |
| HP_R | U6.OUTR, J3.RING_R, J4.R+ | [measured] |
| EMMC_CLK | U1.G11, U2.CLK, TP1.1 | [AP30] [?] |
| XIN24M | U1.D1, Y1.1 | [AP30 photo] |
| XOUT24M | U1.E2, Y1.3 | [AP30 photo] |
| VBAT_SENSE | U1.H6, J6.BAT+, Q1.3 | [AP30 photo] [AP30] [EVK] |
| VBUS | U1.K4, J2.VBUS, TP6.1 | [AP30] [?] |
| USB_DP | J2.DP, U8.D+ | [AP30] [?] |
| USB_DM | J2.DM, U8.D- | [AP30] [?] |
| USB_DP_SOC | U1.L2, U8.HSD2+ | [AP30] [?] |
| USB_DM_SOC | U1.L1, U8.HSD2- | [AP30] [?] |
| USB_DP_RTK | U5.USB_DP, U8.HSD1+ | [measured] [?] |
| USB_DM_RTK | U5.USB_DM, U8.HSD1- | [measured] [?] |
| RTK_XI | U5.XI, Y3.1 | [AP30 photo] |
| RTK_XO | U5.XO, Y3.3 | [AP30 photo] |
| BT_XI | U17.XI, Y4.1 | [AP30 photo] |
| BT_XO | U17.XO, Y4.3 | [AP30 photo] |
| BT_RF | U17.RF, ANT1.1 | [AP30 photo] |
| RTC_X1 | U3.1, Y5.1 | [AP30 photo] |
| RTC_X2 | U3.2, Y5.2 | [AP30 photo] |
| PWR_KEY | U1.A2, SW1.PUSH? | [AP30] (pressing the wheel drives the line, measured; the path on the board is not traced) |
| USB_SEL | U1.A7, U8.S | [AP30] |
| TP_SDA_U19 | TP10.1, U19.8 | [AP30 photo] |
| KEY_T1 | RN1.T1, SW2.A | [AP30 photo] [AP30] |
| KEY_T2 | RN1.T2, SW3.A, R4.2 | [AP30 photo] [AP30] |
| KEY_T3 | RN1.T3, SW4.A, D18.1, R6.1, R5.1 | [AP30 photo] [AP30] |
| KEY_T4 | RN1.T4, SW5.A | [AP30 photo] [AP30] |
| KEY_T5 | RN1.T5, SW6.A | [AP30 photo] [AP30] |
| KEY_T6 | RN1.T6, SW7.A | [AP30 photo] [AP30] |
| KEY_T7 | RN1.T7, SW8.A | [AP30 photo] [AP30] |
| KEY_T8 | RN1.T8, SW9.A | [AP30 photo] [AP30] |

## One known end

We know the pin or pad, but not where it leads.

| Name | Ends | Evidence |
|---|---|---|
| SRC_SEL | U1.C6 | [measured] |
| POWERHOLD | U1.A1 | [AP30] [EVK] |
| HP_DET2 | U1.A6 | [measured] [AP30] |
| GPIO2_14 | U1.B3 | [measured] [AP30] |
| CHG_FULL | U1.B1 | [AP30] |
| SOC_RESET | U1.B2 | [DS] |
| TP_TX | TP4.1 | [AP30 photo] |
| TP_P | TP7.1 | [AP30 photo] |
| TP_M | TP8.1 | [AP30 photo] |
| TP_SCL | TP9.1 | [AP30 photo] |
| TP_VDD | TP11.1 | [AP30 photo] |
| TP12_PAD | TP12.1 | [AP30 photo] |
| TP13_PAD | TP13.1 | [AP30 photo] |

## Worth knowing

* **Two chips share the USB port.** The main chip and the USB-audio chip are both behind a switch, which GPIO0_14 most
  likely controls [AP30] [?].
* **GPIO0_12 mutes the headphones** when it goes high during playback [measured]. A USB switch could not do that, so this
  line selects an audio path. An earlier version of the table had it on the USB switch.
* **The microphone belongs to the USB-audio chip.** In USB DAC mode it records; the main chip's own microphone inputs
  stay silent [measured, 2026-12-06].
* **Both headphone jacks play at the same time** [measured, 2026-11-30]. Whether the larger one is balanced is not known.
