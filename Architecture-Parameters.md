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
 
| Field | Parameters |
|-------|-----------|
| **Action Observation Field (AOL)** | τ = 100, resting = -5, sigmoid (x_shift = 0, steepness = 4), Gauss kernel self (σ = 1, A = 1.5, A_glob = 0.05), noise = 0.05 |
| **Action Simulation Field (ASL)** | τ = 100, resting = -5, sigmoid (0, 4), Gauss kernel self (σ = 1, A = 1.5, A_glob = 0.05), Gauss kernel from AOL (σ = 3.0, A = 0.755), noise = 0.05 |
| **Object Representation Field (ORL)** | τ = 100, resting = -5, sigmoid (0, 4), Mexican-hat kernel self (σ_exc = 1, A_exc = 2, σ_inh = 0.5, A_inh = 1.5), Gauss kernel to ASL (σ = 1.9, A = 0.7), Gauss kernel to AEL (σ = 3, A = 1.5), noise = 0.05 |
| **Action Execution Field (AEL)** | τ = 100, resting = -5, sigmoid (0, 4), Gauss kernel self (σ = 2.5, A = 2.8, A_glob = 1.1), Gauss kernel from ASL (σ = 4, A = -2.5), noise = 0.05 |
 