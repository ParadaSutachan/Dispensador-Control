# Variable-Rate Granular Fertilizer Dispenser: Cascade PI vs. LQR Control

Embedded control system and comparative evaluation between a **Master-Slave (Cascade) PI** controller and a **Discrete LQR** controller with a state observer for variable-rate fertilizer application (Electronic Engineering Undergraduate Thesis — Universidad de Ibagué).

## Overview
Control system developed in Python and MATLAB/Simulink for a dual-hopper granular fertilizer dispenser equipped with motors/encoders, a load cell + HX711, and a NEO-6M GPS module. It estimates mass flow dynamically and adjusts application rates based on field zones (`.shp` polygons) and operator speed.

## Key Highlights
* **System Identification:** Discrete-time models ($ T_s = 0.2\text{ s} $) identified in MATLAB across fertilizers (Urea, DAP, KCl), paired with a mass-flow soft sensor[cite: 20, 29, 30, 31, 39].
* **Control Comparison:** Evaluated **Cascade PI** (faster transient response, higher overshoot) against **Discrete LQR + Observer** (smoother response with no overshoot, better suited to variable walking speeds).
* **Tech Stack:** Python, MATLAB / Simulink, QGIS.

## Authors
Luis Alberto Parada Sutachan, Santiago Aguilar Posada — Universidad de Ibagué (2024).
