# Ask, Verify, Teach: Deep RL
Pair number:
Partner 1: Elia Fel P. Bado, 2022-0427, Gemini
Partner 2: (name, student ID, AI tool)

## Warm-up
**Elia:** <br>
W1. In supervised learning someone gives you the right answer. What does a reinforcement learning agent get instead?
Answer: Instead of being told the right answer, a reinforcement learning agent gets a reward (a score or penalty) from the environment after each action, which it uses to learn through trial and error.

W2. An agent can get +2 now or +10 nine steps later. Guess the discount factor γ at which it stops waiting for the +10: γ ≈ ____
Answer: The agent stops waiting for the +10 when the discount factor $ γ is about 0.836.  

W3. In a 3×3 grid where every move has a 10% chance to slip, would you rather walk next to a cliff or take a longer path through the middle? Why?
Answer: I would rather take the longer path through the middle because a single unlucky slip next to the cliff could cause a huge penalty and end the episode.

**Kristelle:**
W1 … W2 … W3 …



## Station A (Elia)
**Explore:** <br>
A1. Slide 5: press Keep learning (speed fast). At which episode did the robot first reach the trophy? After how many episodes did it reach the trophy in 10 of the last 10? How many steps does its final route take?
Answer: It reached the trophy only 1 time at episode 10 in 42 steps.

A2. Slide 6: step through the whole loop until the episode ends. Copy the trajectory (S₀, A₀, R₁, S₁, …) and the total reward.
Answer: S₀, A₀, R₁, S₁, A₁, R₂, S₂, A₂, R₃, S₃, A₃, R₄, S₄, A₄, R₅, S₅. Total reward is 16.

A3. Slide 8: find the γ where the agent switches from Feast later to Snack now. Record G(snack) and G(feast) at γ = 0.8 and γ = 0.9.
Answer: Switch point γ = 0.836 (where 2 = 10 * γ^9). At γ = 0.8, G(snack) = 2, G(feast) = 1.34 (prefers snack now). At γ = 0.9, G(snack) = 2.00, G(feast) = 3.87 (prefers Feast later).

**Verify:**
- Prompt 1 (Markov property & γ analogy): ✅ — Matches Slide 7's definition of the Markov property, and the money-now-vs-later analogy matches Slide 8 (low γ = short-sighted "Snack now", high γ = far-sighted "Feast later").
- Prompt 2 (G₀ calculation): ✅ — Term-by-term math checks out: 0 + 0.9 + 4.05 + 0 + 6.561 = 11.511, matching the return formula on Slide 7.
- Prompt 3 (Why Rₜ₊₁ instead of Rₜ): ✅ — Matches the trajectory order on Slide 6 (S₀, A₀, R₁, S₁...), showing the reward arrives after the action at the next time step.
- Slide 5 check: ✅ — The robot's trial-and-error learning on Slide 5 matches what RL describes: it fails early on, then gradually finds the 16-step optimal path through rewards.

**Summary (3 bullets):**
- Reinforcement Learning is a loop where an agent takes actions in an environment and learns by trial and error using only rewards as feedback.
- An MDP assumes the Markov property, meaning the next state depends only on the current state and action, not on past history.
- The agent tries to maximize total future reward (Return Gₜ), where the discount factor γ controls whether it is short-sighted (prefers immediate rewards) or far-sighted (waits for bigger future rewards).

**Quiz question for Kristelle (answer at the bottom of this file):**
1. According to the Markov Property (Slide 7), what are the only two things that determine the future state of a system?
2. If an agent's discount factor γ is close to 0 (Slide 7), is the agent "short-sighted" or "far-sighted," and what kind of reward does it focus on?
3. On Slide 8, if γ  = 0.8, does the agent choose Snack now (+2) or Feast later (+10 in 9 steps)? At roughly what γ value does it switch its preference?



## Station B (Kristelle)
**Explore:** <br>

**Verify:**

**Summary (3 bullets):**

**Quiz question for Kristelle (answer at the bottom of this file):**


## Station C (Elia)
**Explore:** <br>
C1. Slide 16: put the agent on s₈ and try Right 100 times. How many went as intended? Then put it on s₃ and try Right 100 times. What is the average reward, and why is it negative?
Answer: From s_8 (Right, 100 times), 91 went as intended (and 9 slipped). From s_3 (Right, 100 times), the average reward is -0.90. It's negative because s_3 is on the right edge of the grid, so moving Right bumps into the wall and gives a -1 penalty (which happened 90 times), while slipping into s_2 or s_6 only gives 0 reward.

C2. Slide 18: step to the end. Record the four action values for s₈ (Right, Up, Left, Down).
Answer: Right: 9.00, Up: 0.50, Left: 0.50, and Down: -0.57.

C3. Slide 19: Run to convergence with γ = 0.9, slip 10%. Record V(s₁), V(s₅), V(s₈). Then tick s₆ is a cliff, run again, and record V(s₃) and the arrow in s₃.
Answer: Without cliff, (γ = 0.9, 10% slip): V(s_1) = 6.96, V(s_5) = 8.68, V(s_8) = 9.78. With s_6 as a cliff, V(s_3) = 4.67, and the arrow in s_3 points Left (<--)

**Verify:**
- Prompt 1 (Q-values for s₈): ✅ — All four values match Slide 18 (C2): Right = 9.00, Up = 0.50, Left = 0.50, Down = -0.57.
- Prompt 2 (Cliff at s₆): ✅ — Matches Slide 19 (C3): ticking the cliff flips the optimal arrow in s₃ from Down to Left (with V(s₃) = 4.67) to avoid the 90% chance of hitting the -10 penalty.
- Prompt 3 (Why s₉ future value is 0.0): ✅ — Matches Slide 18's calculation (0.9 × (10 + 0.9 × 0.0) = 9.0), since s₉ is a terminal goal state with no steps after it.

**Summary (3 bullets):**
- In a stochastic environment like Grid World, actions don't always succeed (90% intended, 10% slip), so the agent must plan using expected values rather than assuming every move works.
- The Bellman equation calculates a state's value by weighing every possible outcome's probability against its immediate reward plus discounted future value.
- Value iteration repeats Bellman updates across the grid until the values converge, revealing the optimal policy (π*) that balances shorter paths against big risks like cliffs.

**Quiz question for Kristelle (answer at the bottom of this file):**
1. In Slide 16's Grid World, why does moving Right from s₃ give a negative average reward (-0.90)?
2. On Slide 18, if all V values start at 0, why do Up and Left from s₈ still have a positive Q-value of 0.50?
3. On Slide 19, when s₆ becomes a cliff (-10), which direction does the optimal arrow in s₃ point, and why?


## Station D (Kristelle)
**Explore:** <br>

**Verify:**

**Summary (3 bullets):**

**Quiz question for Kristelle (answer at the bottom of this file):**


## Teach-backs
For each station: the claim the listener checked, slide, ✅/❌, listener's initials; the quiz answer and whether it was right.

## Catch the AI
| Your Prompt | What the AI Said | Why it's Wrong (slide + numbers) |
| --- | --- | --- |


## Exit ticket (each partner alone, no AI)
**Elia:** <br>
E1. Name the four things in the agent–environment loop, and say which one is the agent’s only learning signal.

E2. With γ = 0.9, is +10 three steps from now worth more or less than +8 right now? Show the multiplication.

E3. In one sentence: why did the agent on slide 19 avoid walking past the cliff even though the path is shorter?

E4. Why can’t we store a Q-table for an Atari game played from pixels, and what replaces it?
Partner 2: E1 … E2 … E3 … E4 …

## Quiz answers

**Station A:**
1.
2.
3. 

**Station B:**
**Station C:**
**Station D:**

