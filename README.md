# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |vishva s | **Reg. No.:** |26007418 |
|---|---|---|---|
| **Date:** |4/12/2026 | **Batch / Section:** |26ODJ102 |

---
## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, *Vrms = Vm/2* and *Vdc = Vm/π*, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, *Vrms = Vm/√2* and *Vdc = 2Vm/π*.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1421" height="824" alt="Screenshot 2026-11-21 102555" src="https://github.com/user-attachments/assets/58cc8f88-2aff-43ef-bf3f-fd4aefcc25eb" />


*Figure 1:* Half wave rectifier without filter

### Half wave rectifier with filter

<img width="956" height="852" alt="Screenshot 2026-11-21 105957" src="https://github.com/user-attachments/assets/f103dc16-7c47-47b8-aaa0-5359989b2104" />


*Figure 2:* Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="840" height="602" alt="Screenshot 2026-11-21 110915" src="https://github.com/user-attachments/assets/ad4c9965-5d09-4d73-9664-c281cee0037d" />


*Figure 3:* Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="887" height="861" alt="Screenshot 2026-11-21 111320" src="https://github.com/user-attachments/assets/2eeb656f-abe9-4e1e-a013-9b45ea35189e" />


*Figure 4:* Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="760" height="427" alt="Screenshot 2026-11-21 103721" src="https://github.com/user-attachments/assets/b422bbeb-8454-4150-a994-6714a51bc396" />


*Figure 5:* Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="848" height="540" alt="Screenshot 2026-11-21 105408" src="https://github.com/user-attachments/assets/bcc44605-97cc-4356-94e7-107f4a9b1356" />


*Figure 6:* Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="758" height="399" alt="Screenshot 2026-11-21 110855" src="https://github.com/user-attachments/assets/e8a6d310-2492-41b4-bc6e-14017990b161" />


*Figure 7:* Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="758" height="399" alt="Screenshot 2026-11-21 111245" src="https://github.com/user-attachments/assets/86fde48b-7b75-42f1-8457-b0b7bfd9d68e" />

*Figure 8:* Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: *Vdc = Vm / π*
- Average (DC) current: *Idc = Im / π*
- RMS voltage: *Vrms = Vm / 2*
- RMS current: *Irms = Im / 2*
- Ripple factor: *γ = √[(Vrms / Vdc)² − 1] = 1.21*
- Rectification efficiency: *η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %*
- Form factor: *FF = Vrms / Vdc = 1.57*
- Peak factor: *PF = Vm / Vrms = 2*
- Peak inverse voltage: *PIV = Vm*

### B. Full wave bridge rectifier

- Average (DC) voltage: *Vdc = 2Vm / π*
- Average (DC) current: *Idc = 2Im / π*
- RMS voltage: *Vrms = Vm / √2*
- RMS current: *Irms = Im / √2*
- Ripple factor: *γ = √[(Vrms / Vdc)² − 1] = 0.482*
- Rectification efficiency: *η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %*
- Form factor: *FF = Vrms / Vdc = 1.11*
- Peak factor: *PF = Vm / Vrms = √2 = 1.414*
- Peak inverse voltage: *PIV = Vm*

### C. With capacitor filter

- Half wave: *γ = 1 / (2√3 f C RL)*
- Full wave bridge: *γ = 1 / (4√3 f C RL)*

### D. Regulation

- *% Regulation = (VNL − VFL) / VFL × 100*

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load
