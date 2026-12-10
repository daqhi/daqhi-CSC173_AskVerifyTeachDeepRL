# AI logs
## Elia (tool: Gemini)
| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| 2 | A | Compute G₀ for R₁=0, R₂=+1, R₃=+5, R₄=0, R₅=+10 with γ=0.9 | Calculated each discounted term and summed them to get G₀ = 11.511. | ✅ |
| 3 | A | Why is the reward for action Aₜ written as Rₜ₊₁ and not Rₜ? | Because the reward is received after the action is taken, arriving alongside the next state Sₜ₊₁. | ✅ |
| 4 | C | Compute Q(s₈, a) for Right, Up, Left, Down with 10% slip shared equally and V=0 | Calculated expected values term by term: Right = 9.00, Up = 0.50, Left = 0.50, Down = -0.57. | ✅ |
| 5 | C | Explain why the best action in s₃ changes from Down to Left when s₆ is a -10 cliff | Down has a 90% chance of hitting the -10 cliff, so Left to s₂ gives a higher expected return. | ✅ |
| 6 | C | Why does Slide 18 say V(s₉) = 10 but use 0.0 for s₉'s future value? | Because s₉ is a terminal state: you get +10 on entry, then the episode ends with 0 future reward. | ✅ |


## Partner 2 (tool: …)
| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
