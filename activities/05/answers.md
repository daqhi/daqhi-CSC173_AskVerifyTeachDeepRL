Warm-up:
W1. In supervised learning someone gives you the right answer. What does a reinforcement learning agent get instead?

W2. An agent can get +2 now or +10 nine steps later. Guess the discount factor γ at which it stops waiting for the +10: γ ≈ ____

W3. In a 3×3 grid where every move has a 10% chance to slip, would you rather walk next to a cliff or take a longer path through the middle? Why?


Station A. The RL problem (slides 3–8)
Explore (no AI)

A1. Slide 5: press Keep learning (speed fast). At which episode did the robot first reach the trophy? After how many episodes did it reach the trophy in 10 of the last 10? How many steps does its final route take?
Answer: It reached the trophy only 1 time at episode 10 in 42 steps.

A2. Slide 6: step through the whole loop until the episode ends. Copy the trajectory (S₀, A₀, R₁, S₁, …) and the total reward.
Answer: S₀, A₀, R₁, S₁, A₁, R₂, S₂, A₂, R₃, S₃, A₃, R₄, S₄, A₄, R₅, S₅. Total reward is 16.

A3. Slide 8: find the γ where the agent switches from Feast later to Snack now. Record G(snack) and G(feast) at γ = 0.8 and γ = 0.9.
Answer: Switch point γ = 0.836 (where 2 = 10 * γ^9). At γ = 0.8, G(snack) = 2, G(feast) = 1.34 (prefers snack now). At γ = 0.9, G(snack) = 2.00, G(feast) = 3.87 (prefers Feast later).


Station B. Agent components (slides 10–13)
Station C. Grid World by hand (slides 15–20)
Station D. Going deep (slides 22–27)
