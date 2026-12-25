## Project Progress till now
- Carpentry submission done
- ML test code written

## What we are doing currently?
- Trying to generate or test with more accurate data.
- Reading research papers to test different ML models for accuracy.

## What's left?
- Hardware integration

---------------------------------------------------------------------------

## Paper 1

SOC and SOH estimates the performance and state of the battery (How much charge is left actually).
Data driven approach. ML algorithm that extracts features from discharge curves to estimate these parameters.

The SOC of a battery shows the currently available charge, which changes over the utility of load current drawn from the battery. 

The direct measurement methods include
open-circuit voltage method (OCV) [13], Coulomb counting method (CCM) [14] and electrochemical
impedance spectroscopy (EIS) [15]. The OCV provides accurate SOC but requires relaxation time
intervals between two cyclic measurements and is prone to more errors when OCV-SOC has a flat
curve. The CCM measures the rate of discharging current and integrates the current and time to
find SOC [16]. However, this method depends on the accuracy of the current sensor and due to the
open-loop nature of CCM, it accumulates error [17]. The last method of the data-driven approach is
model-based and it is an online method that takes waveforms as inputs for models that output SOC.
Two prominent model-based methods have been widely used; the electrical equivalent model and the
electrochemical models. The biggest shortfall of the model-based methods is that they can only be
applied on fresh cells for model parameters and are invalid for aged cells.

So for SOC mostly adaptive method such as Kalman Filter applied.

The SOH quantifies the condition of the battery as compared to the ideal battery. The internal
resistance of the battery can be used as a proxy for SOH as it changes over time. However, it is
difficult to calculate the internal resistance in real-time.

If SOH and SOC are estimated accurately, they can prevent overcharging and overheating of the battery, and hence extend its life

However, they can not be measured directly by electrical equipment. They are estimated from battery
variables, such as its load current and terminal voltage. Many techniques have been developed to
estimate SOC and SOH and each has its own advantages and shortfalls
