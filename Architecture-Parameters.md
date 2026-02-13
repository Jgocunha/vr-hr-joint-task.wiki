# Architecture Parameters

The system is based on a Dynamic Neural Field (DNF) architecture composed of four coupled neural fields. Each field represents a different stage of perception, intention inference, and action selection. Together, they allow the robot to anticipate human behaviour and select complementary actions during collaboration.

<img  alt="dnf-architecture" src="https://github.com/user-attachments/assets/c0f0b2dc-961e-4616-b831-c886e07fd12a" />

## How the Architecture Works

The **Action Observation Field (AOL)** encodes the human hand trajectory in the workspace. A Gaussian input represents the current hand position, allowing the system to continuously monitor movement.

The **Object Representation Field (ORL)** represents the spatial positions of all available objects. Each object produces a stable activation peak, providing contextual information about possible targets.

The **Action Simulation Field (ASL)** integrates information from the AOL and ORL. When the human hand moves toward an object, activity emerges in the ASL corresponding to the inferred intention. This layer acts as an internal prediction of the human’s next action.

The **Action Execution Field (AEL)** selects the robot’s target action. Excitatory input from the ORL biases the robot toward available objects, while inhibitory input from the ASL suppresses the object that the human is predicted to select. This interaction results in complementary behaviour, reducing competition for the same object.

All fields evolve continuously through local excitation, inhibition, and noise, producing smooth and adaptive action selection rather than discrete rule-based decisions.

## Field Parameters

| Field                                 | Parameters                                                                                                                                                                                                                             |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Action Observation Field (AOL)**    | τ = 100, resting = -5, sigmoid (x_shift = 0, steepness = 4), Gauss kernel self (A = 1, σ = 1.5), noise = 0.001                                                                                                                         |
| **Action Simulation Field (ASL)**     | τ = 100, resting = -5, sigmoid (0, 4), Lateral interactions (A_exc = 1, σ_exc = 2, A_inh = 0.5, σ_inh = 1.5, S_self = -0.1), Gauss kernel from AOL (A = 2.4, σ = 0.755), noise = 0.001                                                 |
| **Object Representation Field (ORL)** | τ = 100, resting = -5, sigmoid (0, 4), Gauss kernel self (A = 1, σ = 2), Gauss kernel to ASL (A = 1.9, σ = 0.7), noise = 0.001                                                                                                         |
| **Action Execution Field (AEL)**      | τ = 100, resting = -5, sigmoid (0, 4), Lateral interactions (A_exc = 4.75, σ_exc = 8.143, A_inh = 3.375, σ_inh = 5.677, S_self = -2.5), Gauss kernel from ASL (A = 1, σ = -1.5), Gauss kernel from ORL (A = 2, σ = 1.5), noise = 0.001 |
