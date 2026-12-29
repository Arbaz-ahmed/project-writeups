# University project write-ups

Short write-ups of seven university projects: what I did, what I found and where the results are weak. They are PDFs and figures only. The code isn't public because these are coursework, so it's **available on request**.

I'm Arbaz, an MEng Mechanical Engineering with Aeronautics student at the University of Glasgow, looking for summer 2027 internships in engineering or finance. My public code projects are listed on my [profile](https://github.com/Arbaz-ahmed).

## Stroke prediction (Python, scikit-learn)

A plain logistic regression scored 95.2% accuracy on 1,022 held-out patients and caught 1 stroke out of 50. Always guessing "no stroke" scores 95.1%, so accuracy told me almost nothing. Class weighting plus a tuned threshold caught 24 of 50, with many false alarms. The write-up covers why I scored on F1, the leakage checks and how loose the numbers are with only 50 positive cases.

[Read the summary](stroke/stroke-prediction-summary.pdf)

![Threshold trade-off](stroke/threshold_tradeoff.png)

## Neural network regression on kin8nm (PyTorch)

A small PyTorch network predicting a simulated robot arm's distance to target from eight joint angles. Test RMSE was 0.0728 against 0.2038 for linear regression, about 64% lower. I compared ten designs, then repeated the best three across three seeds. Depth helped, width and dropout didn't, and the write-up says plainly that the last gain is small and partly confounded by longer training.

[Read the summary](kin8nm/kin8nm-summary.pdf)

![Error against model size](kin8nm/error-vs-size.png)

## Bearing bracket FEA (Abaqus)

A finite element study of a 3D aluminium bearing bracket: mesh convergence, 2D against 3D, bolted against fixed supports, and three weight-saving ideas. The summary lists what I did not do, including measuring the weight saving and re-running convergence on the bolted model.

[Read the summary](bracket-fea/bearing-bracket-fea-summary.pdf)

![Von Mises contour, bolted model](bracket-fea/2_bolted_wm.png)

## Servo motor position control (MATLAB, Simulink)

A control lab on a Quanser Qube-Servo 2 motor. We modelled the motor, designed a lead compensator and tested it in simulation and on the real hardware. The higher gain tracked well but asked for about 22 V, so we added saturation to stay inside the 10 V limit. Our calculated delay margin matched the simulation: stable at 0.020 s of delay, unstable at 0.025 s. The model ignores friction, which probably explains the gap at low gain.

[Read the summary](servo-control/servo-motor-control-summary.pdf)

![Real motor with the voltage held to 10 V](servo-control/real-motor-saturation.png)

## ILS lateral guidance loop (MATLAB, Simulink)

A seven-state model of the sideways guidance part of an Instrument Landing System, built twice: in MATLAB with my own Runge-Kutta solver and as a Simulink block diagram. The starting coupler gain made the aircraft oscillate with growing amplitude. Stepping the gain down to 5 brought it onto the centreline in about 20 s. A small integral term and a forward-moving range barely changed the result. The summary also says where my own report overstated things: the plot shows a dip of about 10 m past the centreline, and the two range cases don't start at the same distance.

[Read the summary](ils-guidance/ils-lateral-guidance-summary.pdf)

![Gain 5 response](ils-guidance/gain5-response.png)

## Potential flow around an aerofoil (Python)

Streamlines past a cylinder with and without circulation, then the Joukowsky transform to a symmetric and a cambered aerofoil with the Kutta condition. Lift slopes came out 8 to 9% above the thin aerofoil value of 2 pi per radian. The summary gives a likely reason (thickness) and says I haven't verified it.

[Read the summary](potential-flow/potential-flow-aerofoil-summary.pdf)

![Lift curves](potential-flow/lift-curves.png)

## Turbojet noise lab (MATLAB)

Microphone calibration against a 94 dB tone, then noise recordings at four throttle settings. The overall level rose by about 8.5 dB from 30% to 70% throttle, and the spectrum shows a blade passing tone at 11.55 kHz over broadband exhaust noise. It was not an acoustic lab and there was one run per setting, and the summary lists what that means for the numbers.

[Read the summary](turbojet-noise/turbojet-noise-summary.pdf)

![Spectrum and level against throttle](turbojet-noise/spectrum-and-level.png)

## Notes

Everything here is student coursework on public or simulated data. None of it is a clinical, safety or production tool. Each summary ends with its limits.
