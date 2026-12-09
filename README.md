# Quantum Stability Theory: An Intuitive Engineering Path

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.10+](https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg)](https://www.python.org/)
[![QuTiP](https://img.shields.io/badge/QuTiP-5.0%2B-orange.svg)](https://qutip.org/)
[![CVXPY](https://img.shields.io/badge/CVXPY-1.4%2B-red.svg)](https://www.cvxpy.org/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory)

A self-contained, beginner-friendly curriculum of **50 interactive Google Colab notebooks** accompanying the book *Quantum Stability Theory: An Intuitive Engineering Guide*. Covers Lyapunov functions, LaSalle's invariance principle, Lindblad & Kraus Markov operators, supermartingales, Belavkin filtering, Morse theory, Koopman & Frobenius--Perron operators, and hardware capstones (cat qubits, GKP grids, SLH coherent feedback, and optomechanical cooling).

---

## Curriculum Overview (50 Notebooks Across 10 Chapters)

| Chapter | Title | Notebooks | Core Focus |
|:---:|---|:---:|---|
| **01** | [Chapter 1: What Is Stability? From Rolling Balls to Qubits](#01_what_is_stability) | **5** | Equilibria, Lyapunov vs. asymptotic stability, 2x2 matrices, Bloch sphere, trace distance, and tensor products. |
| **02** | [Chapter 2: Open Quantum Systems: Lindblad Equations & Kraus Maps](#02_open_quantum_systems) | **5** | Discrete quantum Markov chains, amplitude damping, continuous Lindblad equations, optical Bloch steady states, and the dt bridge. |
| **03** | [Chapter 3: Quantum Lyapunov Functions: The Energy Bowl Method](#03_quantum_lyapunov_theory) | **5** | Classical bowls, Heisenberg adjoint shortcut L^dag(P), Kraus adjoints, quantum relative entropy, and CVXPY LMI/SDP solvers. |
| **04** | [Chapter 4: LaSalle's Invariance Principle & Dark States](#04_lasalle_and_dark_states) | **5** | Flat spots, zero-dissipation sets, Coherent Population Trapping (CPT), Decoherence-Free Subspaces (DFS), and sideband reservoir engineering. |
| **05** | [Chapter 5: Quantum Markov Operators, Mixing Times & Contraction](#05_markov_operators_and_mixing) | **5** | 4x4 Bloch and superoperator matrices, spectral gaps, trace distance contraction, non-normal transient spikes, pseudospectra, and hypercontractivity. |
| **06** | [Chapter 6: Random Walks, Coin Tosses & Supermartingales](#06_martingales_and_supermartingales) | **5** | Fair games, supermartingales, Optional Stopping, Brownian motion, Ito's rule dW^2=dt, Euler-Maruyama SDEs, and Poisson jumps. |
| **07** | [Chapter 7: Stochastic Quantum Trajectories & Feedback Stabilization](#07_quantum_trajectories_and_feedback) | **5** | Belavkin SME, measurement purification, FPGA feedback loops, Stochastic LaSalle, Wiseman-Milburn direct feedback, and Quantum Kalman filters. |
| **08** | [Chapter 8: Morse Theory & The Quantum Energy Landscape](#08_morse_theory_and_landscapes) | **5** | Peaks/valleys/saddles, Hessians, Bloch sphere landscapes, Brockett double-bracket flows, Hairy Ball topological traps, and bistability. |
| **09** | [Chapter 9: Quantum Koopman & Frobenius--Perron Operators](#09_koopman_and_frobenius_perron) | **5** | Lifting non-linear systems, Fokker-Planck PDEs, Kerr cavities, Dynamic Mode Decomposition (DMD), and Extended DMD (EDMD). |
| **10** | [Chapter 10: Engineering Capstone: Stabilizing Quantum Memories & Hardware](#10_engineering_capstone) | **5** | Wigner phase space, autonomous cat-qubit stabilization, GKP Kraus grids, SLH coherent feedback, optomechanical cooling, and 3-qubit stabilizer resets. |
| **Total** | **Complete Quantum Stability Curriculum** | **50** | **100% Theory-to-Simulation Coverage** |

---

## Complete Notebook Index & Colab Links

<a id="01_what_is_stability"></a>
### Chapter 1: What Is Stability? From Rolling Balls to Qubits
*Equilibria, Lyapunov vs. asymptotic stability, 2x2 matrices, Bloch sphere, trace distance, and tensor products.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB01** | [Classical Stability & Phase Portraits](01_what_is_stability/NB01_Classical_Stability_and_Phase_Portraits.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/01_what_is_stability/NB01_Classical_Stability_and_Phase_Portraits.ipynb) |
| **NB02** | [$2\times 2$ Matrices, Complex Numbers & Qubits](01_what_is_stability/NB02_Matrices_Complex_Numbers_and_Qubits.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/01_what_is_stability/NB02_Matrices_Complex_Numbers_and_Qubits.ipynb) |
| **NB03** | [Density Matrices, Purity & The 3D Bloch Sphere](01_what_is_stability/NB03_Density_Matrices_Purity_and_Bloch_Sphere.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/01_what_is_stability/NB03_Density_Matrices_Purity_and_Bloch_Sphere.ipynb) |
| **NB04** | [Distance Rulers: Trace Distance, Hilbert--Schmidt & Fidelity](01_what_is_stability/NB04_Distance_Rulers_Trace_Distance_and_Fidelity.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/01_what_is_stability/NB04_Distance_Rulers_Trace_Distance_and_Fidelity.ipynb) |
| **NB05** | [Gluing Qubits Together: Tensor Products ($\otimes$) & Bell States](01_what_is_stability/NB05_Tensor_Products_and_Bell_States.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/01_what_is_stability/NB05_Tensor_Products_and_Bell_States.ipynb) |

---

<a id="02_open_quantum_systems"></a>
### Chapter 2: Open Quantum Systems: Lindblad Equations & Kraus Maps
*Discrete quantum Markov chains, amplitude damping, continuous Lindblad equations, optical Bloch steady states, and the dt bridge.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB06** | [Discrete Quantum Markov Chains: Kraus Maps](02_open_quantum_systems/NB06_Discrete_Quantum_Markov_Chains_Kraus_Maps.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/02_open_quantum_systems/NB06_Discrete_Quantum_Markov_Chains_Kraus_Maps.ipynb) |
| **NB07** | [Amplitude Damping & One-Way Energy Cooling](02_open_quantum_systems/NB07_Amplitude_Damping_and_Energy_Cooling.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/02_open_quantum_systems/NB07_Amplitude_Damping_and_Energy_Cooling.ipynb) |
| **NB08** | [Continuous-Time Lindblad Master Equations](02_open_quantum_systems/NB08_Continuous_Time_Lindblad_Master_Equations.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/02_open_quantum_systems/NB08_Continuous_Time_Lindblad_Master_Equations.ipynb) |
| **NB09** | [Driven-Dissipative Steady States & Optical Bloch Equations](02_open_quantum_systems/NB09_Driven_Dissipative_Steady_States_and_Optical_Bloch.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/02_open_quantum_systems/NB09_Driven_Dissipative_Steady_States_and_Optical_Bloch.ipynb) |
| **NB10** | [The $dt$ Bridge: Turning Kraus Maps Into Lindblad Equations](02_open_quantum_systems/NB10_The_dt_Bridge_and_Multi_Level_Decay.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/02_open_quantum_systems/NB10_The_dt_Bridge_and_Multi_Level_Decay.ipynb) |

---

<a id="03_quantum_lyapunov_theory"></a>
### Chapter 3: Quantum Lyapunov Functions: The Energy Bowl Method
*Classical bowls, Heisenberg adjoint shortcut L^dag(P), Kraus adjoints, quantum relative entropy, and CVXPY LMI/SDP solvers.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB11** | [Classical Lyapunov Bowls & Cross-Term Cancellations](03_quantum_lyapunov_theory/NB11_Classical_Lyapunov_Bowls.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/03_quantum_lyapunov_theory/NB11_Classical_Lyapunov_Bowls.ipynb) |
| **NB12** | [Quantum Lyapunov Bowls & The Adjoint Shortcut ($\mathcal{L}^\dagger(P)$)](03_quantum_lyapunov_theory/NB12_Quantum_Lyapunov_and_Adjoint_Shortcut.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/03_quantum_lyapunov_theory/NB12_Quantum_Lyapunov_and_Adjoint_Shortcut.ipynb) |
| **NB13** | [Discrete-Time Lyapunov for Kraus Maps & Hilbert--Schmidt Bowls](03_quantum_lyapunov_theory/NB13_Discrete_Lyapunov_and_Hilbert_Schmidt_Bowls.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/03_quantum_lyapunov_theory/NB13_Discrete_Lyapunov_and_Hilbert_Schmidt_Bowls.ipynb) |
| **NB14** | [Quantum Relative Entropy as a Universal Bowl](03_quantum_lyapunov_theory/NB14_Quantum_Relative_Entropy_as_Universal_Bowl.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/03_quantum_lyapunov_theory/NB14_Quantum_Relative_Entropy_as_Universal_Bowl.ipynb) |
| **NB15** | [Automating Lyapunov Proofs with LMIs & CVXPY](03_quantum_lyapunov_theory/NB15_Automating_Lyapunov_Proofs_with_LMIs.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/03_quantum_lyapunov_theory/NB15_Automating_Lyapunov_Proofs_with_LMIs.ipynb) |

---

<a id="04_lasalle_and_dark_states"></a>
### Chapter 4: LaSalle's Invariance Principle & Dark States
*Flat spots, zero-dissipation sets, Coherent Population Trapping (CPT), Decoherence-Free Subspaces (DFS), and sideband reservoir engineering.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB16** | [Classical LaSalle: When Friction Stops on Flat Spots](04_lasalle_and_dark_states/NB16_Classical_LaSalle_Flat_Spots.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/04_lasalle_and_dark_states/NB16_Classical_LaSalle_Flat_Spots.ipynb) |
| **NB17** | [Quantum LaSalle & The Zero-Dissipation Set](04_lasalle_and_dark_states/NB17_Quantum_LaSalle_and_Zero_Dissipation_Set.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/04_lasalle_and_dark_states/NB17_Quantum_LaSalle_and_Zero_Dissipation_Set.ipynb) |
| **NB18** | [Dark States & Coherent Population Trapping (3-Level $\Lambda$-System)](04_lasalle_and_dark_states/NB18_Dark_States_and_Coherent_Population_Trapping.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/04_lasalle_and_dark_states/NB18_Dark_States_and_Coherent_Population_Trapping.ipynb) |
| **NB19** | [Decoherence-Free Subspaces (DFS) & Protected Bell States](04_lasalle_and_dark_states/NB19_Decoherence_Free_Subspaces_and_Protected_Bell_States.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/04_lasalle_and_dark_states/NB19_Decoherence_Free_Subspaces_and_Protected_Bell_States.ipynb) |
| **NB20** | [Realistic Reservoir Engineering: Sideband Cooling to Bell States](04_lasalle_and_dark_states/NB20_Realistic_Reservoir_Engineering_Sideband_Cooling.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/04_lasalle_and_dark_states/NB20_Realistic_Reservoir_Engineering_Sideband_Cooling.ipynb) |

---

<a id="05_markov_operators_and_mixing"></a>
### Chapter 5: Quantum Markov Operators, Mixing Times & Contraction
*4x4 Bloch and superoperator matrices, spectral gaps, trace distance contraction, non-normal transient spikes, pseudospectra, and hypercontractivity.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB21** | [Turning Channels into $4\times 4$ Bloch & Superoperator Matrices](05_markov_operators_and_mixing/NB21_Superoperator_and_Bloch_Matrices.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/05_markov_operators_and_mixing/NB21_Superoperator_and_Bloch_Matrices.ipynb) |
| **NB22** | [Eigenvalues, Spectral Gaps & Mixing Time Estimation](05_markov_operators_and_mixing/NB22_Eigenvalues_Spectral_Gaps_and_Mixing_Times.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/05_markov_operators_and_mixing/NB22_Eigenvalues_Spectral_Gaps_and_Mixing_Times.ipynb) |
| **NB23** | [Trace Distance Contraction & The Dobrushin Coefficient](05_markov_operators_and_mixing/NB23_Trace_Distance_Contraction_and_Dobrushin.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/05_markov_operators_and_mixing/NB23_Trace_Distance_Contraction_and_Dobrushin.ipynb) |
| **NB24** | [Non-Normal Matrices, Transient Spikes & Pseudospectra](05_markov_operators_and_mixing/NB24_Non_Normal_Transient_Spikes_and_Pseudospectra.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/05_markov_operators_and_mixing/NB24_Non_Normal_Transient_Spikes_and_Pseudospectra.ipynb) |
| **NB25** | [Hypercontractivity & $N$-Qubit Mixing Scaling](05_markov_operators_and_mixing/NB25_Hypercontractivity_and_Multi_Qubit_Mixing.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/05_markov_operators_and_mixing/NB25_Hypercontractivity_and_Multi_Qubit_Mixing.ipynb) |

---

<a id="06_martingales_and_supermartingales"></a>
### Chapter 6: Random Walks, Coin Tosses & Supermartingales
*Fair games, supermartingales, Optional Stopping, Brownian motion, Ito's rule dW^2=dt, Euler-Maruyama SDEs, and Poisson jumps.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB26** | [Coin Tosses, Martingales & Supermartingales](06_martingales_and_supermartingales/NB26_Coin_Tosses_Martingales_and_Supermartingales.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/06_martingales_and_supermartingales/NB26_Coin_Tosses_Martingales_and_Supermartingales.ipynb) |
| **NB27** | [Brownian Motion & It\^o's Rule $(dW_t)^2 = dt$](06_martingales_and_supermartingales/NB27_Brownian_Motion_and_Itos_Rule.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/06_martingales_and_supermartingales/NB27_Brownian_Motion_and_Itos_Rule.ipynb) |
| **NB28** | [Stochastic Differential Equations (Euler--Maruyama Solver)](06_martingales_and_supermartingales/NB28_Stochastic_Differential_Equations_Euler_Maruyama.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/06_martingales_and_supermartingales/NB28_Stochastic_Differential_Equations_Euler_Maruyama.ipynb) |
| **NB29** | [Kushner's Theorem & The Collapse Bowl $V(p) = p(1-p)$](06_martingales_and_supermartingales/NB29_Kushners_Theorem_and_Collapse_Bowl.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/06_martingales_and_supermartingales/NB29_Kushners_Theorem_and_Collapse_Bowl.ipynb) |
| **NB30** | [Poisson Jump Processes & Compensated Martingales](06_martingales_and_supermartingales/NB30_Poisson_Jump_Processes_and_Martingales.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/06_martingales_and_supermartingales/NB30_Poisson_Jump_Processes_and_Martingales.ipynb) |

---

<a id="07_quantum_trajectories_and_feedback"></a>
### Chapter 7: Stochastic Quantum Trajectories & Feedback Stabilization
*Belavkin SME, measurement purification, FPGA feedback loops, Stochastic LaSalle, Wiseman-Milburn direct feedback, and Quantum Kalman filters.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB31** | [The Belavkin Stochastic Master Equation (SME)](07_quantum_trajectories_and_feedback/NB31_Belavkin_Stochastic_Master_Equation.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/07_quantum_trajectories_and_feedback/NB31_Belavkin_Stochastic_Master_Equation.ipynb) |
| **NB32** | [State Collapse, Inefficiency ($\eta < 1$) & Purification](07_quantum_trajectories_and_feedback/NB32_State_Collapse_Inefficiency_and_Purification.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/07_quantum_trajectories_and_feedback/NB32_State_Collapse_Inefficiency_and_Purification.ipynb) |
| **NB33** | [Real-Time FPGA Feedback & Stochastic LaSalle](07_quantum_trajectories_and_feedback/NB33_Real_Time_FPGA_Feedback_and_Stochastic_LaSalle.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/07_quantum_trajectories_and_feedback/NB33_Real_Time_FPGA_Feedback_and_Stochastic_LaSalle.ipynb) |
| **NB34** | [Wiseman--Milburn Direct Feedback & Locking Rabi Oscillations](07_quantum_trajectories_and_feedback/NB34_Wiseman_Milburn_Direct_Feedback_and_Rabi.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/07_quantum_trajectories_and_feedback/NB34_Wiseman_Milburn_Direct_Feedback_and_Rabi.ipynb) |
| **NB35** | [Quantum Kalman Filtering, Riccati Equations & Fock Feedback](07_quantum_trajectories_and_feedback/NB35_Quantum_Kalman_Filtering_and_Riccati.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/07_quantum_trajectories_and_feedback/NB35_Quantum_Kalman_Filtering_and_Riccati.ipynb) |

---

<a id="08_morse_theory_and_landscapes"></a>
### Chapter 8: Morse Theory & The Quantum Energy Landscape
*Peaks/valleys/saddles, Hessians, Bloch sphere landscapes, Brockett double-bracket flows, Hairy Ball topological traps, and bistability.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB36** | [Topography 101: Peaks, Valleys, Saddles & Morse Indices](08_morse_theory_and_landscapes/NB36_Topography_101_Peaks_Valleys_and_Saddles.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/08_morse_theory_and_landscapes/NB36_Topography_101_Peaks_Valleys_and_Saddles.ipynb) |
| **NB37** | [Quantum Energy Landscapes on the Bloch Sphere & Qutrits](08_morse_theory_and_landscapes/NB37_Quantum_Energy_Landscapes_Bloch_and_Qutrits.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/08_morse_theory_and_landscapes/NB37_Quantum_Energy_Landscapes_Bloch_and_Qutrits.ipynb) |
| **NB38** | [Brockett's Double-Bracket Gradient Flows](08_morse_theory_and_landscapes/NB38_Brocketts_Double_Bracket_Gradient_Flows.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/08_morse_theory_and_landscapes/NB38_Brocketts_Double_Bracket_Gradient_Flows.ipynb) |
| **NB39** | [Topological Roadblocks: The Hairy Ball Theorem & Dead Spots](08_morse_theory_and_landscapes/NB39_Topological_Roadblocks_Hairy_Ball_Theorem.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/08_morse_theory_and_landscapes/NB39_Topological_Roadblocks_Hairy_Ball_Theorem.ipynb) |
| **NB40** | [Mixed-State Manifolds, Bistability & Gate-Fidelity Landscapes](08_morse_theory_and_landscapes/NB40_Mixed_State_Manifolds_and_Bistability.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/08_morse_theory_and_landscapes/NB40_Mixed_State_Manifolds_and_Bistability.ipynb) |

---

<a id="09_koopman_and_frobenius_perron"></a>
### Chapter 9: Quantum Koopman & Frobenius--Perron Operators
*Lifting non-linear systems, Fokker-Planck PDEs, Kerr cavities, Dynamic Mode Decomposition (DMD), and Extended DMD (EDMD).*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB41** | [The Koopman Trick: Lifting Non-Linear Systems to Linear Matrices](09_koopman_and_frobenius_perron/NB41_Koopman_Trick_Lifting_NonLinear_Systems.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/09_koopman_and_frobenius_perron/NB41_Koopman_Trick_Lifting_NonLinear_Systems.ipynb) |
| **NB42** | [Frobenius--Perron Operators & Continuous Fokker--Planck PDEs](09_koopman_and_frobenius_perron/NB42_Frobenius_Perron_and_Fokker_Planck.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/09_koopman_and_frobenius_perron/NB42_Frobenius_Perron_and_Fokker_Planck.ipynb) |
| **NB43** | [Stochastic Quantum Koopman Generators & Kerr Cavities](09_koopman_and_frobenius_perron/NB43_Stochastic_Koopman_and_Kerr_Cavities.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/09_koopman_and_frobenius_perron/NB43_Stochastic_Koopman_and_Kerr_Cavities.ipynb) |
| **NB44** | [Dynamic Mode Decomposition (DMD) from Noisy Lab Data](09_koopman_and_frobenius_perron/NB44_Dynamic_Mode_Decomposition_from_Lab_Data.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/09_koopman_and_frobenius_perron/NB44_Dynamic_Mode_Decomposition_from_Lab_Data.ipynb) |
| **NB45** | [Extended DMD (EDMD) for Non-Linear Trajectories & Metastability](09_koopman_and_frobenius_perron/NB45_Extended_DMD_and_Metastability.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/09_koopman_and_frobenius_perron/NB45_Extended_DMD_and_Metastability.ipynb) |

---

<a id="10_engineering_capstone"></a>
### Chapter 10: Engineering Capstone: Stabilizing Quantum Memories & Hardware
*Wigner phase space, autonomous cat-qubit stabilization, GKP Kraus grids, SLH coherent feedback, optomechanical cooling, and 3-qubit stabilizer resets.*

| # | Notebook | Colab Badge |
|:---:|---|:---:|
| **NB46** | [Harmonic Oscillators, Phase Space $(q, p)$ & Cat Qubits](10_engineering_capstone/NB46_Harmonic_Oscillators_and_Cat_Qubits.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/10_engineering_capstone/NB46_Harmonic_Oscillators_and_Cat_Qubits.ipynb) |
| **NB47** | [Autonomous Cat-Qubit Stabilization via Two-Photon Dissipation](10_engineering_capstone/NB47_Autonomous_Cat_Qubit_Stabilization.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/10_engineering_capstone/NB47_Autonomous_Cat_Qubit_Stabilization.ipynb) |
| **NB48** | [GKP Grid States & Ancilla-Coupled Kraus Stabilization](10_engineering_capstone/NB48_GKP_Grid_States_and_Kraus_Stabilization.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/10_engineering_capstone/NB48_GKP_Grid_States_and_Kraus_Stabilization.ipynb) |
| **NB49** | [Coherent Quantum Feedback (SLH) & Optomechanical Cooling](10_engineering_capstone/NB49_Coherent_Feedback_SLH_and_Optomechanics.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/10_engineering_capstone/NB49_Coherent_Feedback_SLH_and_Optomechanics.ipynb) |
| **NB50** | [Robust Quantum Control ($H_\infty$), Small-Gain & 3-Qubit Stabilizer Reset](10_engineering_capstone/NB50_Robust_Control_and_Stabilizer_Reset.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rfandan/Quantum-stability-theory/blob/main/10_engineering_capstone/NB50_Robust_Control_and_Stabilizer_Reset.ipynb) |

---
