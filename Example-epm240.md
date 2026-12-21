> [Examples Index](Examples) · [Hardware and Embedded Built-ins](Hardware-and-Embedded-Built-ins)

# Altera / Intel MAX II EPM240 CPLD Board

The **EPM240T100C5** is a **CPLD** (Complex Programmable Logic Device, 240 logic elements, 50 MHz onboard oscillator, 10-pin JTAG header, 5V power input), not a general-purpose microcontroller. It does not execute CPU assembly directly.

This subfolder provides a synthesizable Verilog starter design ([epm240.v](#source-epm240v)) that implements:
- Combinational Boolean gates (`logic_and` / `logic_or`) corresponding to `jbocc`'s `je` and `ja` operators
- A 50 MHz clock divider driving an LED blink output (~1 Hz)

## Synthesis & Programming

1. Open Intel Quartus Prime Lite (or Quartus II 13.0sp1 for legacy MAX II devices).
2. Create a project targeting **`EPM240T100C5`**.
3. Add [epm240.v](#source-epm240v) as the top-level entity `epm240_top`.
4. Assign pins to match your board's 50 MHz oscillator, inputs, and LED headers.
5. Compile and flash via the onboard 10-pin JTAG header using USB-Blaster.

See the [examples index](Examples) and the [language reference](Language-Specification).

## Source (`epm240.v`)

```verilog
// Altera / Intel MAX II EPM240T100C5 CPLD starter module (50 MHz oscillator)
module epm240_top (
    input  wire clk_50m,
    input  wire in_a,
    input  wire in_b,
    output wire logic_and,
    output wire logic_or,
    output reg  led
);
    // Combinational logic matching jbocc Boolean predicates (je / ja)
    assign logic_and = in_a & in_b;
    assign logic_or  = in_a | in_b;

    // 50 MHz -> ~1 Hz LED blink divider
    reg [24:0] cnt = 25'd0;
    always @(posedge clk_50m) begin
        if (cnt == 25'd24_999_999) begin
            cnt <= 25'd0;
            led <= ~led;
        end else begin
            cnt <= cnt + 25'd1;
        end
    end
endmodule
```
