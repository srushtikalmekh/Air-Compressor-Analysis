# Air-Compressor-Analysis
Develop a mathematical model of a single-stage reciprocating air compressor and analyze how operating pressure, inlet temperature and compressor speed affect its performance.
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# ==========================================
# AIR COMPRESSOR PERFORMANCE ANALYSIS
# Single-stage reciprocating compressor
# ==========================================

# 1. INPUT PARAMETERS

D = 0.080             # Cylinder bore (m)
L = 0.060             # Stroke length (m)
RPM = 1500            # Compressor speed

P1 = 101325            # Inlet pressure (Pa, absolute)
P2 = 800000            # Delivery pressure (Pa, absolute)
T1 = 293.15            # Inlet temperature (K)

C = 0.05               # Clearance ratio
n = 1.3                # Polytropic index
eta_is = 0.75          # Isentropic efficiency

cp = 1005              # Specific heat (J/kg K)
k = 1.4                # Specific heat ratio
R = 287                # Gas constant (J/kg K)

# 2. BASIC CALCULATIONS

pressure_ratio = P2 / P1

swept_volume = (np.pi / 4) * D**2 * L

N = RPM / 60            # Revolutions per second

air_density = P1 / (R * T1)

# 3. VOLUMETRIC EFFICIENCY

eta_v = 1 + C - C * (pressure_ratio ** (1/n))

# 4. MASS FLOW RATE

mass_flow = eta_v * swept_volume * N * air_density

# 5. DELIVERY TEMPERATURE

T2s = T1 * pressure_ratio**((k-1)/k)

T2 = T1 + (T2s - T1)/eta_is

# 6. POWER CONSUMPTION

isentropic_power = (
    mass_flow * cp * T1 *
    (pressure_ratio**((k-1)/k) - 1)
)

actual_power = isentropic_power / eta_is

# 7. DISPLAY RESULTS

print("AIR COMPRESSOR PERFORMANCE RESULTS")
print("-----------------------------------")

print(f"Pressure ratio: {pressure_ratio:.2f}")
print(f"Swept volume: {swept_volume:.6f} m3")
print(f"Air density: {air_density:.3f} kg/m3")
print(f"Volumetric efficiency: {eta_v*100:.2f}%")
print(f"Mass flow rate: {mass_flow:.5f} kg/s")
print(f"Isentropic delivery temperature: {T2s:.2f} K")
print(f"Actual delivery temperature: {T2:.2f} K")
print(f"Isentropic power: {isentropic_power:.2f} W")
print(f"Actual power consumption: {actual_power:.2f} W")
print(f"Actual power consumption: {actual_power/1000:.3f} kW")

# ==========================================
# PERFORMANCE GRAPHS
# ==========================================

# GRAPH 1: Pressure vs Volumetric Efficiency

pressures = np.linspace(2, 10, 50)  # bar absolute
pressure_ratios = pressures * 1e5 / P1

vol_eff = (
    1 + C - C * pressure_ratios**(1/n)
) * 100

plt.figure(figsize=(8,5))
plt.plot(pressures, vol_eff)
plt.xlabel("Delivery Pressure (bar absolute)")
plt.ylabel("Volumetric Efficiency (%)")
plt.title("Effect of Delivery Pressure on Volumetric Efficiency")
plt.grid()
plt.show()


# GRAPH 2: Pressure vs Power Consumption

power_values = []

for p in pressures:
    rp = p * 1e5 / P1

    ev = 1 + C - C * rp**(1/n)

    mdot = ev * swept_volume * N * air_density

    power = (
        mdot * cp * T1 *
        (rp**((k-1)/k) - 1)
    ) / eta_is

    power_values.append(power / 1000)

plt.figure(figsize=(8,5))
plt.plot(pressures, power_values)
plt.xlabel("Delivery Pressure (bar absolute)")
plt.ylabel("Power Consumption (kW)")
plt.title("Effect of Delivery Pressure on Compressor Power")
plt.grid()
plt.show()


# GRAPH 3: Speed vs Mass Flow Rate

speeds = np.linspace(500, 2500, 50)

flow_values = []

for speed in speeds:
    flow = (
        eta_v * swept_volume *
        (speed/60) * air_density
    )

    flow_values.append(flow)

plt.figure(figsize=(8,5))
plt.plot(speeds, flow_values)
plt.xlabel("Compressor Speed (RPM)")
plt.ylabel("Mass Flow Rate (kg/s)")
plt.title("Effect of Compressor Speed on Mass Flow")
plt.grid()
plt.show()


# GRAPH 4: Inlet Temperature vs Power

temperatures = np.linspace(273, 323, 50)

temperature_power = []

for temp in temperatures:
    rho = P1 / (R * temp)

    mdot = eta_v * swept_volume * N * rho

    power = (
        mdot * cp * temp *
        (pressure_ratio**((k-1)/k) - 1)
    ) / eta_is

    temperature_power.append(power / 1000)

plt.figure(figsize=(8,5))
plt.plot(temperatures, temperature_power)
plt.xlabel("Inlet Temperature (K)")
plt.ylabel("Power Consumption (kW)")
plt.title("Effect of Inlet Temperature on Power")
plt.grid()
plt.show()
