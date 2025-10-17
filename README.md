# 🚖 CSCN8020 - Assignment 2  

Welcome to my repository for **Assignment 2 of CSCN8020**.  

This project implements and analyzes the **Q-Learning algorithm** on the `Taxi-v3` environment from **OpenAI Gymnasium**, training an agent to efficiently pick up and drop off passengers while optimizing the reward function.  

---

## 📓 Repository Content  

- **Main Notebook**  
  `Assignment 2 -Taxi Q-Learning.ipynb`  
  This notebook contains the full training process, hyperparameter experiments, and performance analysis.  
  Each section includes the metrics, plots, and conclusions for different learning rates (α) and exploration factors (ε).

- **Python Scripts**
  - `assignment2_utils.py` → Helper functions for environment description and simulation.  
  - `q_learning_agent.py` → Implementation of the Q-Learning agent.  
  - `q_learning_main.py` → Main runner script that initializes, trains, and tests the agent.  

- **Results**
  Multiple experiments were performed by varying α (learning rate) and ε (exploration rate).  
  The following key results summarize performance across different configurations:

  | Run | α | ε | Episodes | Avg. Return | Time (s) | Convergence | Notes |
  |:--:|:--:|:--:|:--:|--:|--:|:--:|:--|
  | 1 | 0.1 | 0.1 | 10,000 | −10.10 | 6.06 | ✅ Stable | Balanced exploration, good convergence |
  | 2 | 0.01 | 0.1 | 10,000 | −95.20 | 15.84 | ⚠️ Slow | Too small α → minimal updates, long training |
  | 3 | 0.001 | 0.1 | 10,000 | −483.30 | 64.94 | ❌ Failed | Learning didn’t progress, α too low |
  | 4 | 0.2 | 0.1 | 10,000 | **−5.07** | **4.36** | ✅ Fast | Best overall balance, fastest convergence |
  | 5 | 0.1 | 0.2 | 10,000 | −19.53 | 5.92 | ⚠️ Moderate | More exploration → slower, less stable |
  | 6 | 0.1 | 0.3 | 10,000 | −31.65 | 6.99 | ❌ Poor | Too much exploration → noisy and unstable |
  | 7 | 0.4 | 0.1 | 20,000 | **−0.085** | 7.62 | ✅ Excellent | Higher α improved convergence and stability |

---

## 🚀 Quick Start  

To run the project locally:  

```bash
# Create virtual environment
python -m venv venv  

# Activate (Windows PowerShell)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process  
.env\Scriptsctivate  

# Install dependencies
pip install -r requirements.txt
```

Then, run the training script:  

```bash
python q_learning_main.py
```

or open the Jupyter Notebook:

```bash
jupyter notebook "Assignment 2 -Taxi Q-Learning.ipynb"
```

---

## 📈 Key Findings  

After running multiple experiments, the following conclusions were reached:  

> **Best configuration:** α = 0.1, ε = 0.1, γ = 0.9  
> Provides the best trade-off between convergence speed, learning stability, and exploration efficiency.

- Increasing **α** improved convergence speed and reduced total training time.  
- Too low α values (0.001–0.01) prevented proper learning.  
- Higher **ε** (0.2–0.3) increased exploration but led to instability.  
- At α = 0.4, performance peaked (−0.085), but α = 0.1 remained the most balanced and reliable configuration.  

---

## 🧠 Technical Notes  

- **Environment:** `Taxi-v3` from Gymnasium (`gymnasium[toy_text]`)  
- **Hyperparameters:**  
  - Learning Rate (α): 0.001 – 0.4  
  - Exploration Rate (ε): 0.1 – 0.3  
  - Discount Factor (γ): 0.9  
- **Metrics Reported:**  
  - Average cumulative reward  
  - Total steps per episode  
  - Execution time  

---

## 🏁 Summary  

> After several executions, I decided to keep the original hyperparameters:  
> **γ = 0.9**, **α = 0.1**, **ε = 0.1**  
>  
> These values provided a **good balance between exploration and exploitation**, enabling the agent to learn efficiently and stabilize within 10,000 episodes.
