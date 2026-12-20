# GridRider

**How much does a delivery agent need to know?**

Two couriers pick up a parcel at the same bakery. In one city the customer lives one block east. In the other, one block west. A courier who sees only its position and whether it carries a parcel faces the same decision in both cities. The best move changes.

That is *state aliasing*. GridRider explores what it costs in a 3 × 3 delivery world using tabular Q-learning.

## Watch the two policies

![GridRider — Compact vs. full state delivery policies](demo/gridrider-replay.gif)

[Interactive replay](demo/GridRider.html) · [Research article (PDF)](docs/article-RL.pdf) · [Experiment notebook](notebooks/gridrider.ipynb)

Download the HTML file and open it in a browser. Press **Play**, then pause at step 7. Switch cities and replay the pickup. Watch which way the compact agent turns when it leaves the bakery.

| Example | Compact state | Full state |
| --- | --- | --- |
| City A · east | 14 steps · +18 | 2 steps · +30 |
| City B · west | 8 steps · +24 | 2 steps · +30 |

The pixel-art replay shows two recorded examples from seed 0. It runs offline and does not train a model. Both examples use the original layout, where the starting square and obstacle coincide.

## What changed across 10 seeds?

Both agents completed 100% of deliveries during training. The difference appeared in the return earned along the way. Giving the agent both addresses increased mean return by **4.74 points** and expanded its table from 18 to about 806 visited state keys.

| Observation | Mean return ± SD | Mean visited keys |
| --- | ---: | ---: |
| Compact · row, column, phase | 22.85 ± 0.36 | 18 |
| Full · same inputs plus both addresses | 27.59 ± 0.12 | 806 |

Each run used 3,000 episodes. Returns are undiscounted and averaged over the final 100 episodes of each run, then summarized across 10 seeds. Delivery success covers all training episodes. The mean optimal undiscounted return across the 56 possible layouts was **28.21**.

### Why more training alone cannot resolve the ambiguity

At pickup, the compact observation is always `(2, 1, delivery)` in these examples. A deterministic policy using only that observation must choose the same move in both cities. The full observation distinguishes the two destinations, so the policy can turn either way.

### Limits of the comparison

The replay illustrates two routes, while the table summarizes training runs. Neither measures performance on a real delivery network. Moving the obstacle off the starting square reduces the layout count from 56 to 42. The notebook examines that change separately using planning. Comparing both learned policies on the revised layout remains an open experiment.

## Reproduce the results

The English notebook passed **20 of 20 numerical checks** against the values recorded in the accompanying study on Windows AMD64 with Python 3.13.18, NumPy 2.5.5 and Matplotlib 3.11.2.

1. Create a Python 3.13 environment and activate it.
2. Install the experiment dependencies and notebook tools.

   ```sh
   python -m pip install -r requirements.txt jupyterlab ipykernel
   python -m jupyterlab
   ```

3. Open `notebooks/gridrider.ipynb` with that environment's kernel. Restart the kernel and run all cells.
4. Compare the learning results in section 9, inspect the routes in section 14b and check the verification table in section 15. Section 16 covers the alternate obstacle layout.

## Origins and contributions

GridRider grew out of a team project at the Winter School hosted by Universidad Peruana de Ciencias Aplicadas (UPC) in Peru. Valdinei Freire of Universidade de São Paulo (USP) taught the reinforcement learning course. USP issued the course certificate.

**The Delivery Guys** · María Jesús Huaccha Olivos, Renato, Angeline, Luis Aguilar and Andrés Gibu

We participated in the course together. Our team built the initial delivery environment, explored policy evaluation, value iteration and Q-learning, tested hyperparameters and experimented with including pickup and delivery coordinates in the state.

After the course presentation, I revisited the implementation in response to instructor feedback. I investigated state aliasing, compared the two representations across multiple seeds and wrote the research article independently. I later prepared the English notebook and developed the interactive replay with AI assistance.

— María Jesús Huaccha Olivos
